# Hako

Send a file to another of your machines, and get the result back tied to the file it answers. Hako says "delivered" only when the other side has confirmed that it saved the file.

**Status: early.** Hako currently works between two folders on the same machine, which stand in for two machines. SSH between real machines comes next. It is written in [Blood](https://github.com/anomalyco/blood) 0.0.20, which is pre-alpha, so use it with files you can afford to lose.

## Build

You need Blood 0.0.20 and Clang 16 or later, on x86-64 Linux. Other platforms are untested.

```sh
blood build hako.main -o build/hako
```

The examples below assume `build/hako` is on your `PATH` as `hako`.

## Try it

Set up two folders, `box` and `desk`, and enrol the box from the desk:

```sh
HAKO_HOME=~/hako-demo/box  hako init --name box
HAKO_HOME=~/hako-demo/desk hako init --name desk
HAKO_HOME=~/hako-demo/desk hako peer add box --local ~/hako-demo/box --allow send,return
```

Then send a file, answer it from the box, and collect the answer:

```text
desk$ hako send crash.log --to box
Saved 3f9a12c4  crash.log  48 KB
Delivered crash.log to box

box$ hako inbox
3f9a12c4  crash.log  48 KB  from desk
  /home/you/hako-demo/box/in/3f9a12c4-…/file/crash.log

box$ hako back 3f9a12c4 fix.patch
Saved b81c07de  fix.patch  2 KB, reply to crash.log
Waiting for desk to collect it

desk$ hako sync
box: received fix.patch, reply to crash.log
  /home/you/hako-demo/desk/in/b81c07de-…/file/fix.patch
```

## Commands

| Command | What it does |
|---|---|
| `hako init --name NAME` | Sets up the Hako folder: `$HAKO_HOME`, or `~/.local/share/hako` |
| `hako peer add NAME --local PATH --allow send,return` | Shows the other folder's ID, asks you to confirm, then remembers it |
| `hako peer remove NAME` | Stops all contact |
| `hako send FILE --to NAME` | Saves a copy, then tries to deliver it |
| `hako sync` | Retries what is unsettled and collects replies |
| `hako` | Lists items and their last known state |
| `hako inbox` | Lists received items with their paths |
| `hako back ID FILE` | Saves a reply. The other side collects it with `hako sync` |

| Exit code | Meaning |
|---|---|
| `0` | Done and confirmed |
| `1` | Something failed, was refused or has expired |
| `2` | Wrong usage; nothing changed |
| `3` | Saved, but some of it is still waiting or unknown |

## What to expect

- **Retries are safe.** An item can be sent many times and is stored once. If contact is lost mid-transfer, run `hako sync` again.
- **Uncertainty is shown.** If a transfer fails after a file was offered, its state is "may have arrived" until the next sync settles it.
- **Received files are inert.** They are never opened or run, and are saved without execute permission.
- **One regular file per item, up to 100 MiB.** No folders yet.
- **Nothing happens in the background.** Items move only when you run `send` or `sync`.
- **Undelivered items expire after 7 days.** Your copy is kept.
- **Nothing is cleaned up yet.** Each side keeps its own copy of every item, so disk use only grows.
- **A device ID is a label, not a password.** Anyone who can write to a Hako folder can forge its contents. The hash catches damage, not tampering.

## Development

All source, including the tests, is Blood.

```sh
blood check
blood lint
blood build hako.main -o build/hako
blood test
```

Build before testing: some tests run `build/hako`, or the program named by `$HAKO_BIN`. They also use `cat`, `tail` and `timeout` as misbehaving peers, and need about 1 GB in `$TMPDIR`. A simulated disk covers write errors, a full disk and power cuts.

| File in `src/` | Holds |
|---|---|
| `item.blood` | The item record and its checks |
| `store.blood` | The folder layout, saving, and item state |
| `wire.blood` | The messages between the two sides |
| `box.blood` | The side that answers, run as `hako stdio` |
| `desk.blood` | The side that connects, sends and collects |
| `main.blood` | Commands and output |
