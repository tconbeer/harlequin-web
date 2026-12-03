---
title: "Adapter: SQLite over SSH"
description: "Open SQLite databases on a remote host over SSH, with nothing installed on the server."
---

The SQLite over SSH adapter was contributed by community member [lexo13](https://github.com/lexo13).

See the [harlequin-sqlite-ssh repository](https://github.com/lexo13/harlequin-sqlite-ssh) for the most up-to-date documentation.

SQLite is a file, not a server, so a database that lives on another machine usually has to be copied before Harlequin can open it. This adapter opens it where it is: it runs `ssh`, starts a small agent with the server's own `python3`, and sends your queries to it. Nothing is installed or written on the server, and no port is opened.

Local databases behave exactly as with Harlequin's [SQLite adapter](/docs/sqlite), which this adapter extends.

## Installation

Install the adapter into the same environment as Harlequin:

```bash
uv tool install harlequin --with harlequin-sqlite-ssh
```

The adapter needs:

- the `ssh` client on your `PATH`;
- on the remote host, an SSH server, `python3` 3.8 or later with its standard `sqlite3` module, and a POSIX shell;
- authentication that needs no prompt (a key without a passphrase, an `ssh-agent`, or an open `ControlMaster` connection), because Harlequin owns the terminal.

## Usage

Select the adapter with `-a sqlite-ssh` and pass a remote location, in URL or scp style:

```bash
harlequin -a sqlite-ssh ssh://deploy@db.example.com/srv/app/app.db
harlequin -a sqlite-ssh db.example.com:/srv/app/app.db
```

The host may be an alias from your `~/.ssh/config`, so host names, keys, `ProxyJump` and `ControlMaster` work as they do with `ssh`. A relative path (`db.example.com:app.db`) is in the remote home directory. A local path opens a local database, exactly as with `-a sqlite`.

Several databases can be opened at once, as long as they are all local or all on the same host: the first one is `main` and the others are attached.

## Options

Every option of the SQLite adapter works the same way, including `--read-only`, `--mode`, `--init-path` and `--extension`. The adapter adds three options:

| CLI option                         | Config key          | Default   | Meaning                                                   |
| ---------------------------------- | ------------------- | --------- | --------------------------------------------------------- |
| `--remote-python`                  | `remote_python`     | `python3` | The Python to run on the remote host                      |
| `--remote-ssh-option` (repeatable) | `remote_ssh_option` | none      | `ssh -o` options, for example `IdentityFile=~/.ssh/id_db` |
| `--remote-timeout`                 | `remote_timeout`    | `60`      | Seconds to wait for the connection                        |

They are named `remote_*` because Harlequin reserves the `ssh_*` keys for its own [SSH tunnels](/docs/ssh), which serve network databases. Options that would let a config file run a command, such as `ProxyCommand`, are refused.

A profile in a config file:

```toml
[profiles.app-prod]
adapter = "sqlite-ssh"
conn_str = ["ssh://deploy@db.example.com/srv/app/app.db"]
read_only = true
```

The adapter is also available to `hsql`:

```bash
hsql -a sqlite-ssh --read-only db.example.com:/srv/app/app.db -c "select count(*) from users"
```
