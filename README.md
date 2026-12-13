# ft_irc

*This project has been created as part of the 42 curriculum by mohel-kh and moelgham.*

## Description

ft_irc is a team project from the 42 curriculum where the goal is to build a working Internet Relay Chat server from scratch. IRC is one of the oldest chat protocols on the Internet, and the idea is simple: clients connect to a server, authenticate, join channels, and exchange messages in real time. Real IRC servers are part of a larger network, but for this project we only need to implement the server side, so a single standalone server is enough.

The challenge is not the IRC logic itself, it is the networking. The server has to handle many clients at the same time without blocking, without forking, and without spawning threads. Everything runs in a single process with a single event loop, and every operation on every socket has to be non-blocking. That means reading incoming data in chunks, buffering partial commands, sending replies asynchronously, and never calling a blocking function by accident.

We worked on this project together. The general division was around the module structure: one of us focused on the socket layer and the event loop, the other focused on the IRC protocol logic and the command handlers. We both reviewed each other's code and both can explain the whole codebase.

The server supports the core IRC commands required by the subject. Clients can authenticate with a password, set a nickname and username, join channels, send private messages, and broadcast to channels. Channel operators have access to the operator commands: KICK, INVITE, TOPIC, and MODE with the five required modes (invite-only, topic protection, channel key, operator privilege, and user limit).

## Instructions

### Compilation

```bash
make
```

This builds the `ircserv` executable. The Makefile supports all, clean, fclean, and re, and compiles with `-Wall -Wextra -Werror` under the C++98 standard.

### Execution

```bash
./ircserv <port> <password>
```

The port is the TCP port the server will listen on, and the password is the one every client must send to be allowed in. For example:

```bash
./ircserv 6667 mypassword
```

### Connecting a client

Any standard IRC client works, but we tested with HexChat and with netcat for quick checks. A minimal session with netcat looks like this:

```bash
nc -C 127.0.0.1 6667
PASS mypassword
NICK test
USER test 0 * :Test User
JOIN #general
PRIVMSG #general :hello everyone
```

After the USER command, the server sends the welcome message with the numeric code 001, and from that point the client can use any supported command.

### Supported commands

The server implements the following commands. Authentication commands (PASS, NICK, USER) are required before anything else works. Messaging commands (PRIVMSG, NOTICE) work after authentication. Channel commands (JOIN, PART, TOPIC) work once a channel exists. Operator commands (KICK, INVITE, MODE) only work for clients who have operator privileges on the channel in question.

- PASS, NICK, USER for authentication.
- JOIN, PART, QUIT for channel and server lifecycle.
- PRIVMSG, NOTICE for messaging.
- TOPIC for viewing and changing the channel topic.
- KICK, INVITE for channel management.
- MODE for the five channel modes required by the subject.
- PING and PONG for keepalive.

### Error handling

The server sends the appropriate IRC numeric replies for every error case. For example, a missing password triggers 461 (ERR_NEEDMOREPARAMS), a wrong password triggers 464 (ERR_PASSWDMISMATCH), a nickname already in use triggers 433 (ERR_NICKNAMEINUSE), and trying to send to a channel you have not joined triggers 404 (ERR_CANNOTSENDTOCHAN). This is why a standard client can connect without complaining: the protocol is followed correctly, and the client understands every reply the server sends.

## How it works

The architecture is simple on purpose, because the constraint of the subject forces it: one process, one thread, one event loop, one poll call.

### The event loop

The server runs a single `poll()` call that watches every file descriptor at once. The listening socket is one of those descriptors, and every connected client is another. When poll returns, the server iterates over the ready descriptors and dispatches them. If the listening socket is ready, we accept a new connection and register its descriptor. If a client socket is ready for reading, we read the available data into the client's input buffer. If a client socket is ready for writing, we flush whatever is in its output buffer.

Every socket is set to non-blocking with `fcntl(fd, F_SETFL, O_NONBLOCK)` as the subject requires. Every read and every write is done with the assumption that it can return partial data or EAGAIN, so the code never assumes a full message is available in one call, and never assumes a full write completes in one call.

### The client input buffer

The most important detail of the whole server is how incoming data is handled. TCP is a stream, not a message protocol, so a single `recv` can return half a command, one full command, or three commands concatenated. The client structure has a string buffer that accumulates everything received, and after each read the server scans the buffer for complete lines (delimited by `\r\n`). Only complete lines are processed as commands, and whatever is left stays in the buffer for the next read.

This is exactly what the subject tests with the `nc -C 127.0.0.1 6667` example, where the user types `com`, then `man`, then `d\n`. Without a buffer, the server would try to parse `com` as a command and fail. With a buffer, the server waits until the line is complete and then processes `command`. That single design decision is what makes the server robust against slow clients, low bandwidth, and fragmented packets.

### The client output buffer

The same logic applies to writes. When the server sends a reply, it does not call `send` directly, because that could block if the socket buffer is full. Instead it appends the reply to the client's output buffer, and the event loop handles flushing. When the socket is writable, the server drains as much of the output buffer as the kernel will accept, then moves on. If the buffer is empty, the server stops watching the socket for writable events, which is important because otherwise poll would spin.

### The command parsing and dispatch

Once a full line is available, the server parses it into a command name and arguments. IRC uses a very simple syntax: the command name, then space-separated parameters, then an optional trailing parameter that starts with a colon and can contain spaces. The parser handles this format and produces a structured command. Then the dispatcher looks up the command name in a table of command handlers and calls the appropriate one.

The command handlers are small and each one is focused on a single IRC command. This makes the code easy to read and easy to extend. Adding a new command is just writing a new handler and registering it in the dispatch table.

### The channel and user model

The state of the server is held in two collections: a map of clients by nickname, and a map of channels by name. Each channel keeps track of its members, its topic, its mode flags, its key, and its user limit. Each client keeps track of its nickname, its username, its registration state, its socket, and its input and output buffers.

When a client sends a message to a channel, the server looks up the channel, iterates over its members, and queues the message to each one except the sender. When a client disconnects, the server removes them from every channel they were in, notifies the other members, and cleans up any channel that is now empty. This is the part of the code that required the most care, because a disconnect in the middle of a message or in the middle of a channel iteration could easily cause a use-after-free if the iteration is not designed carefully.

### Signals

The server catches SIGINT and SIGTERM and shuts down cleanly, closing every socket and freeing every client. This is mostly to make the evaluation easier: a clean shutdown means no leaks, and no leaks means no trouble during the valgrind pass.

## What we learned

The first lesson of this project is that sockets are streams, not messages. That sounds obvious, but it is the source of most of the bugs we hit. The server has to be able to handle the case where a command arrives in three packets, and it has to be able to handle the case where three commands arrive in one packet. The input buffer is what makes this possible, and once that clicked, the rest of the code became much simpler.

The second lesson is that non-blocking I/O is not just a performance trick, it is a completely different programming model. Every operation can partially succeed, every call can return EAGAIN, and the code has to be structured around an event loop rather than around sequential logic. Once we internalized that, the poll loop became the natural way to structure the server, and the rest of the code just plugged into it.

The third lesson is that IRC is a surprisingly complex protocol for how simple it looks on the surface. The basics are easy, but the details matter: numeric reply codes, the exact ordering of the welcome message, the way modes work, the way the TOPIC command works when the topic is protected, and so on. Reading the RFC was essential, and even then we had to test against a real client to catch every behavior that the RFC leaves ambiguous.

## Resources

The IRC RFC 1459, which is the original specification and the reference for the command syntax and the numeric replies. The modern IRC documentation on modern.ircdocs.horse, which is a cleaned-up version of the RFC and which we used more than the original because it is easier to read. The HexChat client, which we used as our reference client for testing. The man pages for socket, bind, listen, accept, recv, send, poll, and fcntl, which we read many times. A few articles about event-driven servers and about the reactor pattern, which helped us think about the structure of the loop. And a lot of conversations with peers at 42 about buffer handling and about the correct way to iterate over clients without invalidating the iterator.

### How AI was used

We used AI as a reference tool, mainly for looking up IRC numeric reply codes. The IRC protocol defines dozens of numeric codes (001 for the welcome message, 331 for "no topic set", 403 for "no such channel", and so on), and looking each one up in the RFC every time was slowing us down. We asked AI to list the codes for specific situations, then verified each one against the RFC before using it in the code. This saved us time without compromising correctness.

We also used AI occasionally to help us understand specific networking behaviors, like what happens when a client closes a socket while the server is writing to it, or what the correct behavior is for poll when a descriptor is closed on one side. In each case we verified the answer with a small test program before relying on it.

We did not use AI to write any of the server code. The event loop, the buffer management, the command dispatch, the channel and user model, and every command handler were written and tested by us. During the evaluation we can walk through any part of the code and explain why each design choice was made, and we can make small modifications on request.

One thing worth saying explicitly: the peer discussions at 42 were more useful than AI for this project. The problems we hit were specific to our code, and another student who had solved the same problem a week earlier could often point us at the exact line where things were going wrong. That is the kind of help no AI can give.
