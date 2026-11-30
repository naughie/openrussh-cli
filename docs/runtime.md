# Runtime reference

This document describes the CLI's behavior and its boundary with `openrussh-client`. Configuration formats and their resolution are described in [Configuration architecture](architecture.md). The executables are `ssh` and `scp`. Both use `openrussh-client` for SSH transport, authentication, and channels.

## Invocation and argument semantics

```text
ssh [OPTIONS] DESTINATION [COMMAND [ARGUMENT ...]]
```

`DESTINATION` accepts `[user@]host[:port]` and `ssh://[user@]host[:port]`, with an optional trailing `/`. An IPv6 address may be unbracketed when it has no port; use brackets when specifying a port, as in `user@[::1]:2222`. An empty user, empty host, malformed bracketed address, or invalid `u16` port is rejected. `-l` and `-p` override the user and port embedded in the destination.

| Option | Meaning |
| --- | --- |
| `-4`, `-6` | Restrict direct target sockets and local TCP listeners to IPv4 or IPv6. |
| `-o OPTION` | Supply a supported OpenSSH-style invocation option, independent of the selected file format. |
| `-F CONFIG` | Select a configuration file by its filename extension; `none` disables configuration files. |
| `-l USER`, `-p PORT` | Override the destination user and port. |
| `-i IDENTITY` | Supply a user identity file; repeatable, preserving order. |
| `-J JUMP` | Supply a comma-separated jump-host chain. `none`, compared without regard to ASCII case, clears the chain. |
| `-t`, `-tt`, `-T` | Request a remote PTY when local stdin is a terminal, force a remote PTY, or disable the remote PTY. |
| `-n` | Send channel EOF without reading local stdin. |
| `-N` | Run without starting a remote shell or command. |
| `-W HOST:PORT` | Connect local stdin/stdout to a TCP endpoint reached from the SSH server. |
| `-L FORWARD` | Create a local TCP or Unix-domain listener; repeatable, preserving order. |
| `-g` | Bind unspecified local TCP listener addresses on all interfaces. |
| `-e CHAR` | Set the interactive escape prefix; the default is `~`, and `none` disables escapes. |
| `-C` | Prefer compression. |
| `-c CIPHERS` | Set an ordered, comma-separated cipher preference list. |
| `-m MACS` | Set an ordered, comma-separated message authentication code preference list. |
| `-v` | Enable logging with the native `meta.log_level` filter. |
| `-V`, `-h`, `--help` | Print the version or usage. |

Repeated `-l` and `-p` values keep the first occurrence, as do their `-o`
equivalents. `-F`, `-4`/`-6`, `-c`, `-m`, and `-e` keep the last dedicated flag.
`-t` and `-T` follow command-line order: `-T` disables the PTY, while `-t`
requests one and promotes an existing `yes` policy to `force`. `-N` and `-W`
select distinct session modes, conflict with each other and a positional remote
command, and disable the remote PTY. See the [option precedence reference](configuration.md#command-line-options).

Omitting `COMMAND` starts a remote shell. When a command is supplied, the CLI joins `COMMAND` and every following argument with one ASCII space into a remote command string, following OpenSSH CLI semantics. It adds no quoting or escaping. An empty resulting string also starts a shell. Tokens following `COMMAND`, including tokens beginning with `-`, belong to that command string. CLI connection settings take precedence over file settings; details of file selection, host matching, defaults, and list merging belong to the configuration reference.

`ssh` accepts the [documented `-o` settings](configuration.md#command-line-options)
and rejects unsupported keywords. Subsystem requests, remote forwarding (`-R`),
dynamic SOCKS forwarding (`-D`), agent forwarding (`-A`), and X11 forwarding
(`-X`) remain unsupported. Parsing a directive in an OpenSSH configuration file
does not itself add an application feature.

## File transfers

```text
scp [OPTIONS] SOURCE... TARGET
```

`scp` uploads local sources to `[user@]host:path`, or downloads remote sources
from one host to a local target. Bracket IPv6 hosts, as in
`alice@[::1]:report.txt`. A slash before the first colon makes an operand local;
use `./name:part` for a local filename containing a colon. An empty remote path
means `.`. Remote paths and uploaded file names must be UTF-8. Paths are literal:
the client performs no shell, wildcard, or tilde expansion. Relative paths use the SFTP server's working
directory, normally the remote user's home directory.

A single file can replace a destination file or keep its source name inside an
existing destination directory. `-r` copies directory trees, including empty
directories. An absent destination becomes the copied directory; an existing
directory receives a child with the source directory's name. A source ending in
`/.`, or the source `.` or `/`, copies its contents into the destination.
Multiple sources require an existing destination directory. Download sources must use the same
host, user, and port. Local-to-local and remote-to-remote copies are rejected.

Symbolic links are followed. Directory links that return to an ancestor stop
the transfer with an error. Special source files are rejected. New regular
files use the source permission bits subject to the destination's creation
umask; existing file permissions are retained. Directories use the destination's
creation defaults. File times are not preserved. A failed or interrupted copy
can leave partially copied files and directories.

Connection flags `-4`, `-6`, `-o`, `-v`, `-F`, `-p`, `-l`, `-i`, `-J`, `-L`,
`-g`, `-C`, `-c`, and `-m` use the same parsing and configuration rules as `ssh`.
`-P PORT` is also accepted as an alias for `-p PORT`. `-r` enables recursive
copying. No remote PTY is allocated. Command-line `RemoteCommand` and
`SessionType=none` settings conflict with copying and are rejected.

Transfers request the server's `sftp` subsystem on the authenticated SSH
connection, after sending any selected `SendEnv` variables. Server `AcceptEnv`
policy applies as for SSH commands. Transfers do not invoke a remote `scp`
program. Local stdin and stdout are unused. Completion returns `0`;
configuration, connection, transfer, and
termination failures return `255`. Host-key prompts, log filters, local
forwarding cleanup, and connection cleanup follow the SSH lifecycle.
Suspension stops the process and resumes the transfer after continuation;
resize events have no transfer action.

## Logging

Client log diagnostics use `tracing` and go to stderr. Native configuration
selects their filter through top-level `meta.log-level` in TOML or
`meta.log_level` in Lua. Both spellings are accepted in either native format.
The value uses `tracing_subscriber::EnvFilter` syntax, similar to `RUST_LOG`:
combine an optional global level with target or module prefix directives,
as in `"debug,russh=info"`. A bare target enables trace for that prefix.
Target-only filters disable unmatched targets; include a global level for a
fallback. The exact string `"none"` disables logs; use `off` in combined
filters. An empty string defaults to `"error"`. The `RUST_LOG` environment
variable is not read.

| Configured filter | Without `-v` | With `-v` |
| --- | --- | --- |
| Omitted or Lua `nil` | Errors | Errors, warnings, informational messages, and debug messages |
| `"none"` or `"off"` | No log diagnostics | No log diagnostics |
| `"error"` | Errors | Errors |
| `"warn"` | Errors | Errors and warnings |
| `"info"` | Errors | Errors, warnings, and informational messages |
| `"debug"` | Errors | Errors, warnings, informational messages, and debug messages |
| `"trace"` | Errors | All levels, including trace messages |
| `"debug,russh=info"` | Errors | Debug generally; info and above for `russh` |
| `"error,russh=off"` | Errors except from `russh` | Errors except from `russh` |

Without `-v`, an error-only limit is applied in addition to the configured
filter; target-specific disabling still suppresses matching errors. Repeating
`-v` does not increase the level. Invalid directives and non-string values are
configuration errors. An OpenSSH-file `LogLevel` does not select this native
application setting; CLI `-o LogLevel=...` overrides it for all formats.
Logs follow the OpenSSH client style: errors start with `ssh: ` or `scp: `
according to the executable. Debug messages start with `debug1: `, trace
messages start with `debug2: `, and warnings and
informational messages have no level prefix. They contain no timestamps, ANSI
colors, or Rust module targets, and use CRLF line endings so messages remain
readable in a raw terminal.

Log filtering does not change remote stdout/stderr, host-key confirmation on
`/dev/tty`, or interactive escape help. Server authentication banners are
informational log messages and follow the same filter. Once native
configuration and its log directives are parsed successfully, that filter also
governs validation and resolution errors. Failures reading, executing, or
deserializing a configuration, including invalid log directives, use the
default error level. Clap handles help, version, and CLI argument errors
separately.

## Connection, authentication, and commands

The connection adapter retains dependency-owned SSH negotiation, authentication,
and jump handling. For a direct target, `-4`/`-6` filters DNS results before
connecting while preserving the original hostname for host-key verification.
Local TCP listeners use the same family policy. As with OpenSSH's implicit
ProxyJump command, the target's family flag is not propagated to jump connections;
forwarding destination names remain resolved by the forwarding server.

Ordinary shells and commands use the dependency's safe process helpers. When
`SendEnv` selects variables, the application opens a session channel, requests
any configured PTY, sends SSH environment requests, then starts the shell or raw
exec command on that channel. It uses no shell assignments or command rewriting.
Server `AcceptEnv` policy controls whether variables are accepted.

An SSH `exec` request carries one command string, rather than an operating-system argument vector. The remote user's shell interprets that string, including operators, quotes, and expansions. The local shell first processes the invocation's own quoting; quote the remote expression locally to preserve the text that the remote shell should receive:

```sh
ssh my-host 'printf "%s\n" "$HOME"; printf "%s\n" done'
```

Here the local single quotes preserve `$HOME` and the inner double quotes for the remote shell. Local argument boundaries are not preserved after joining: `ssh my-host echo 'one two'` sends `echo one two`, while `ssh my-host 'printf "%s\n" "one two"'` includes the remote quotes needed to keep `one two` together.

User authentication keys, server host keys, key-exchange algorithms, ciphers, and message authentication codes have distinct roles. The handler's host-key check authenticates the server; it does not select or verify the client's user authentication identity. Cipher and MAC preferences modify the dependency's transport configuration. Native configuration can supply independent key-exchange and host-key policies for the destination and every jump host. An explicit host-key policy replaces both plain-key and certificate lists without known-host preference adjustments; when omitted, known-host information may adjust those preferences. Host-key verification still applies in either case. The application preserves the transport's default KEX extension signals when applying configured methods.

## Standard streams and exit status

Input and output are pumped concurrently. Local stdin is sent as channel input. Ordinary channel data goes to stdout and extended stderr data goes to stderr. When a nonblocking output stream fills, the client waits for space and resumes writing the rest of the chunk. Concurrent input and output allow both endpoints to keep sending data as their buffers drain.

Local input EOF sends SSH channel EOF after forwarding an unfinished escape prefix. The output side continues to drain, including a queued remote exit status. A peer closing its input early (`SendError` or `BrokenPipe`) also allows output and status collection to finish. Other local input and SSH errors propagate as failures. `-n` takes the EOF path without opening a local input reader.

| Completion | Local exit status |
| --- | --- |
| Remote command or shell reports `exit-status` | The dependency's Unix status conversion retains the low eight bits. |
| Channel closes without `exit-status` | `0`, following the current dependency's initial status. |
| Local runtime/configuration/connection error | `255`, with `ssh: ...` on stderr unless client logging is disabled. |
| Interactive disconnect escape | `255`. |
| Connection closes during `-N` without local listeners | `255`. |

The current dependency does not translate an SSH `exit-signal` message into the local process being terminated by that signal. Its absence of an `exit-status` therefore follows the no-status behavior above. Clap handles its own help, version, and argument-parsing exits before the runtime path.

When a connected operation ends, including a local-listener setup failure, the application requests an SSH disconnect with reason `ByApplication`. An existing operation error takes precedence over a disconnect error. A disconnect error can turn an otherwise successful operation into a failure while the connection handle remains open.

## PTYs, local terminal state, and escapes

The remote PTY policy comes from the resolved configuration: `Never` disables it, `Always` requests it, `IfTty` checks local stdin, and `ForShell` requests it for a shell session. Session startup makes the PTY request before shell/exec startup. A remote PTY and a local terminal are separate resources: local raw mode is entered only for an interactive session whose stdin is a terminal and whose input is enabled.

The local terminal guard saves termios attributes, enters raw mode with
`TCSADRAIN`, and restores the saved attributes on drop. Terminal size comes from
the borrowed terminal descriptor, with `80 × 24` as the fallback. The input reader
implements Tokio's `AsyncRead`. It duplicates stdin's descriptor
with close-on-exec set while preserving the original descriptor's flags. Polling
uses `AsyncFd<OwnedFd>`; an `EPERM` registration failure transfers that same owned
descriptor to the Tokio file-reader fallback. A guard restores the captured
shared file-status flags when the session ends or is cancelled. The guard stays
active while output drains because stdin and the output streams can share flags.

Escape processing is enabled for sessions requesting a PTY, except `-W`. A prefix is recognized at the start of input and immediately after carriage return or newline. Prefix state survives input-buffer boundaries.

| Default escape | Action |
| --- | --- |
| `~.` | Close the channel and exit with status `255`. |
| `~` followed by Ctrl-Z | Suspend the local client after restoring terminal modes and input flags. |
| `~~` | Send one literal `~`. |
| `~?` | Print escape help to stderr. |

Unrecognized sequences are sent literally. A lone prefix at input EOF is also sent literally. `-e` accepts one ASCII byte, caret notation `^@` through `^_`, or `^?` for DEL. A custom prefix changes the prefix for all four actions. Doubling the prefix always sends one literal prefix, including when the prefix is `.`, `?`, or Ctrl-Z. In those cases the corresponding close/help/suspend action is shadowed; help lists only available actions. `-e none` forwards all input bytes without escape interpretation.

## Signals and suspension

The application registers Unix signal streams for `SIGHUP`, `SIGINT`, `SIGQUIT`, `SIGTERM`, `SIGWINCH`, `SIGTSTP`, and `SIGCONT`. These are local process signals. They are handled by the client lifecycle rather than encoded as SSH signal requests. In a remote PTY session, control characters written through the terminal remain subject to the remote terminal's line discipline.

| State | `SIGHUP`, `SIGINT`, `SIGQUIT` | `SIGTERM` |
| --- | --- | --- |
| Initial connection setup, including host-key confirmation | `255` | `255` |
| Connected shell or command | `255` | `255` |
| `-N` after initial connection setup, including while reconnecting | `255` | `0` |
| Connected `-W` | `255` | `0` |

These statuses are subject to the normal cleanup/error policy. Local forwarding tasks are stopped before the connection is disconnected.

`SIGTSTP` restores terminal attributes and shared input flags where applicable, then stops the local process with `SIGSTOP`. After continuation, the client restores its reading/raw-mode state and sends the current window size for an interactive channel. The suspend escape uses the same restoration sequence. `SIGWINCH` and `SIGCONT` refresh raw mode and send a window-change request for an interactive channel. While connecting, resize and continue events are ignored; suspension still stops and resumes the local process. `-N` has no terminal channel to resize.

## Local and standard-stream forwarding

Supported `-L` forms are:

```text
port:host:hostport
bind_address:port:host:hostport
local_socket_path:remote_socket_path
```

TCP address parsing supports bracketed IPv6 addresses. Brackets delimit host fields only; bracketed ports and empty bracketed hosts are rejected. Ports must fit `u16`, and the target host cannot be empty. Both paths in the Unix-domain form must contain `/`; brackets in those paths are literal filename characters. The forwarding syntax does not impose the absolute-path rule used for native configuration identity paths. TCP-to-Unix and Unix-to-TCP combinations are rejected by the CLI and are unrepresentable in the resolved `LocalForward` type.

An unspecified TCP bind address means loopback, or all interfaces with `-g`. An explicit empty bind address or `*` means all interfaces. An explicit address remains explicit regardless of `-g`. Bindings try IPv4 and IPv6 unless `-4`/`-6` restricts the family; IPv6 sockets use `IPV6_V6ONLY` so each listener has a distinct address family. An explicit hostname is resolved and filtered under the same family policy. A forwarding specification succeeds if at least one of its addresses can be bound, and fails if none can be bound.

The client connects and authenticates to the SSH server before binding the
requested listeners. It binds all listeners before accepting local connections.
If a later specification fails, earlier bindings are dropped.

A Unix-domain listener never removes an existing path to make room. Its
cleanup guard records the created socket's device and inode and removes the
path only if that same filesystem object is still present, preserving
replacements and symlinks. If the initial metadata lookup fails, the listener
closes and the client returns the error. The path may remain because the client
could not establish its ownership.

In a forwarding-only invocation (`-N` or `-o SessionType=none`), TCP and
Unix-domain listeners stay bound if the SSH connection drops. Streams using
that connection end, including a stream whose forwarding channel is still
opening. Once the client detects the disconnect, the next accepted stream
triggers a reconnect using the same connection settings, including
`ProxyJump`. The client makes one reconnect attempt at a time, and concurrent
arrivals can use the recovered connection.

A transient reconnect failure closes the triggering stream. Streams accepted
during a short retry delay also close. After the delay, another stream can
trigger a reconnect. An authentication or host-key verification failure ends
the invocation with status `255`.

One supervisor polls all listeners in rotation and owns the tasks for accepted
connections. TCP forwarding supplies the local peer address as the originator.
The client logs forwarding channel errors, including server channel refusals,
and keeps the listeners running. Listener failure or a task panic ends
forwarding.

Shell, command, `scp`, and `-W` operations use the original SSH connection.
When an invocation ends, it releases listener bindings and cancels and joins
accepted-stream tasks before disconnecting the SSH connection.

`-W HOST:PORT` forwards stdin and stdout through an SSH `direct-tcpip` channel
with originator `127.0.0.1:0`. The client wraps the channel in the dependency's
`Child` and uses the standard-stream pump. This lower-level channel opening
is necessary because the dependency's local forwarding helpers take a network
stream.

## Server host-key policy

Connection setup loads a `KnownHostsFile` resource using the native top-level
`meta.known_hosts` path, or the dependency's default path when omitted. The
default is `~/.ssh/known_hosts`, with `/etc/ssh/ssh_known_hosts` as the no-home
fallback. This one resource supplies trust checks for the destination and every
jump host. A missing file starts with an empty set without creating a file;
other file-read failures propagate with the selected path. Entry parsing
follows the dependency, which ignores malformed entries. OpenSSH
`UserKnownHostsFile` in a configuration file remains ineffective;
`-o UserKnownHostsFile=...` selects the resource for any format.

The handler delegates known-host matching and host-certificate validation to `KnownHosts`. `Found` accepts the key; `NotFound` starts a trust prompt. Key mismatch, revocation, certificate principal mismatch, critical certificate options, and the dependency's `CertNotVerified` result fail without prompting. The dependency checks host-certificate type, principals, revocation, and CA trust. Its current policy falls back to ordinary public-key matching if a certificate from a trusted CA fails signature or validity-period validation; the application preserves that result.

The prompt opens `/dev/tty`, independently of redirected stdin/stdout. It displays the public-key algorithm and SHA-256 fingerprint and accepts `yes` or the complete displayed fingerprint; `no` or terminal EOF rejects it. Other answers repeat the prompt. Without an accessible controlling terminal, confirmation fails.

Acceptance appends an unhashed host-key entry to the same selected file and caches that accepted key for the handler instance. A later different key is not covered by the cached acceptance. Lookup, prompts, and persistence share the dependency's normalized hostname: surrounding address brackets and any bracket-attached port suffix are removed, then the name is lowercased. The separately configured port remains authoritative. The known-host token is the hostname for port `22` and `[hostname]:port` otherwise. Handlers receive the resource's selected save path, so prompting does not fall back to another database. Newly created parent directories use mode `0700` and newly created files use mode `0600`; existing permissions are retained. Appends take a file lock and preserve existing content, inserting a missing final newline. Save errors fail the connection rather than silently discarding the user's acceptance.
