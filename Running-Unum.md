The Unum agent, or just Unum, is a portable command-line utility and long-running daemon with several modes of operation.

> This document covers running the Unum agent. Download Unum for your platform from [the Releases page][1].

Overview
--------

Unum supports a few different modes of operation, depending on options received from the command line. 
In normal operation, the Unum agent is designed to run as a system service. 

In any mode of operation, most output is sent to the Unum log file (`/var/opt/unum/unum.log` by default). 
Be sure to check the logs for valuable debugging info!

### Normal Operation

When started with `--daemonize` (or `-d`) the agent will fork into the background immediately on start. Otherwise, Unum will fork itself early on to start a monitor thread (unless started with `--unmonitored`) that
will restart the agent if the main agent process dies.

> It's normal for Unum to show up in `ps` or `top` with at least two processes-- one is the monitor thread and the other the main agent thread.

### Debug Mode

Developer builds can additionally enable an interactive test mode by passing `UNUM_DEBUG=1` during build-time 
(see [Building Unum][2]). 

This mode can be used by passing `t` to the `--mode` (or `-m`) option.

```bash
unum -mt
# >>>>> Starting Unum v2018.1210.151021.0 mode: t <<<<<
# The test option has to be: 't[1|2|3...] [arg1] [arg2] ...'
# 1 - test dumping cfg to file
# 2 - test restoring cfg from file
# ... more tests...
```

Specify which test with `t<test number>` as the option value for `--mode`. Run the first test:

```bash
unum -mt1
```

### Miscellaneous modes

Print the agent version with `--version` (or `-v`).

```bash
unum --version
```

Print the framework platform (eg. linux_generic) with `--product-id` (or `-z`).

```bash
unum --product-id
```

Options
-------

| Option | Shorthand | Description
| ------ | --------- | -----------
| `--cfg-file <PATHNAME>` | `-f <PATHNAME>` | Specify the path to the JSON configuration file
| `--skip-net-check` | `-n` | Skip connectivity check at agent startup
| `--daemonize` | `-d` | Run the agent as a background daemon
| `--unmonitored` | `-u` | Do not start agent monitoring thread

---

TODO:

* Finish option reference

[1]: https://github.com/MinimSecure/unum-sdk/releases
[2]: https://github.com/MinimSecure/unum-sdk/blob/master/README-linux_generic.md#building