# Hako

Send a file to another of your machines, and get the result back tied to the file it answers. Hako says "delivered" only when the other side has confirmed that it saved the file.

Hako works in three ways:

- **Between machines over SSH,** with the `hako` command, and with `hakod` to sync by itself.
- **Between paired devices on a private network, without SSH,** with the optional, experimental [`hakop2p`](hakop2p/README.md) package. They can find each other on a local network by themselves. `hakod --lan` syncs with them by itself too.
- **Between two folders on one machine,** which is an easy way to try it.

It is written in [Blood](https://github.com/anomalyco/blood) 0.0.25, which is pre-alpha, so use it with files you can afford to lose.

## Build

You need Blood 0.0.25 and Clang 16 or later. Hako runs on x86-64 Linux and on Apple silicon with macOS 15 or later. Build on each machine: a program built for one system does not run on the other.

```sh
blood build hako.main -o build/hako
```

The examples below assume `build/hako` is on your `PATH` as `hako`.

## Try it on one machine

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

## Use it over SSH

The machine you send from, the desk, needs only the system's `ssh`. The other machine, the box, needs a running SSH server and its own `hako`.

1. **Check SSH first.** Run `ssh box true` in a terminal and accept the host key if you recognise it. Then `ssh -o BatchMode=yes box true` must work without a question, because Hako never answers one.
2. **Put `hako` on the box** and run `hako init --name box` there.
3. **Enrol it from the desk,** after `hako init --name desk`:

```sh
hako peer add box --ssh box --allow send,return
```

`--ssh` takes `[USER@]HOST` or an alias from `~/.ssh/config`. Put a port or key file in that configuration.

The box runs `hako stdio`, so `hako` must be on the `PATH` of a non-interactive SSH session. If it isn't, or to try Hako without installing it, keep the program and its data in one folder and name that folder:

```sh
ssh box mkdir -p /home/you/hako-trial
scp hako-built-for-the-box box:/home/you/hako-trial/hako
ssh box env HAKO_HOME=/home/you/hako-trial/home /home/you/hako-trial/hako init --name box
hako peer add box --ssh box --remote-dir /home/you/hako-trial --allow send,return
```

On the box, use the same `HAKO_HOME` for `inbox` and `back`. The folder must be an absolute path of letters, digits, `.`, `_`, `-` and `/`. To remove the trial, run `hako peer remove box` on the desk and delete the folder.

## Sync by itself

`hakod` sends what is unsettled and collects replies until you stop it, so nobody has to run `hako sync`. Run it on the desk, the side that connects. The box needs nothing new.

```sh
blood build hakod.main -o build/hakod
build/hakod
```

- **It stays in the terminal.** Stop it with Ctrl-C or `SIGTERM`. It does not install itself or start at login. Without `--lan` it does not listen for connections either, and only contacts devices you have enrolled.
- **It syncs every 30 seconds,** or every `--every SECONDS`. While syncs keep failing, the wait doubles up to 10 minutes, or `--longest SECONDS`. One device that is off does not slow down the others while another one answers.
- **One runs for each Hako folder.** A second one exits `1`. You can still use `hako` meanwhile.
- **Stopping is quick and safe.** A transfer under way is cut short, and the next sync settles it. If something else holds it up, such as a disk that hangs, it exits within 10 seconds anyway.
- **It logs a lasting problem once,** not on every try. It never mentions expired items: `hako` lists them, and `hako sync` still tells you once.
- **It connects to local folders and over SSH only.** A device that another program enrolled over a connection of its own stays enrolled, and `hakod` logs once that it leaves the device to that program.
- **It uses the `hako` program beside it** for a folder on this machine, or the one named by `--hako PATH`.
- **A log that nobody reads holds nothing up.** `hakod` goes on syncing and still stops when asked. It keeps the latest 1000 lines for a slow reader, and says how many older ones it left out. After that it logs again what is still wrong with your enrolled devices.

### With paired devices too

`hakod --lan` also syncs with the devices you have [paired](hakop2p/README.md) on your local network, so one program looks after all of them. Put `hako-paired` in the same folder as `hakod`, set up and pair the devices with it, and then run:

```sh
hakod --lan
```

- **It changes no setup.** It never makes a key, pairs a device or upgrades a folder. Until you have done that with `hako-paired`, the log says what is missing, and your enrolled devices are synced as usual.
- **Devices find each other,** so there are no addresses to give. For that, everyone on the network can see this device's public key and address while `--lan` is on. Read [what that means](hakop2p/README.md#without-addresses) first, and leave `--lan` out where you do not want it.
- **It picks the network by itself,** and has no `--listen` to change that. If this device is on several networks and you need to decide where its key and address are announced, run `hakod` without `--lan`, and beside it `hako-paired run --lan --listen ADDRESS`. An address looks [like these](hakop2p/README.md#leave-it-running).
- **On Linux it needs a system that lets programs hold connections to one network,** which `--lan` [does there](hakop2p/README.md#without-addresses). Without extra rights that is usually Linux 5.7 or later, but it depends on your distribution. Where it is not allowed, a `lan: ` line in the log says why, and no paired device is contacted. Your enrolled devices are synced as usual. Do not run Hako with more rights for this. You can run `hakod` without `--lan` instead, and beside it `hako-paired run --listen ADDRESS --peer NAME=ADDRESS`, with a `--peer` for each device. **That does not hold connections to one network:** they go where the system's routes send them, which can be a VPN.
- **`hako-paired` runs as a program of its own,** because it links a native library. `hakod` starts it, puts what it says in the log after `lan: `, and starts it again if it ends, waiting longer each time up to `--longest`. A start that keeps failing in the same way is logged once, and tried again after 5 seconds at the earliest. Trouble there does not hold up your enrolled devices. It is still your program with your rights, so this is no protection against a harmful one.
- **They stop together.** `hako-paired` gets 8 seconds to stop before it is killed. If `hakod` itself is killed or crashes, `hako-paired` notices and stops too.
- **Only one program can use this device's key.** If `hako-paired` is already running for this folder, `hakod` logs that and tries again later.
- **It runs only the `hako-paired` beside it,** wherever you start `hakod` from, and never looks on your `PATH`. `--hako-paired` names another one by its absolute path. If there is none, `hakod --lan` exits `1`.
- **`--every` and `--longest` count for both.**

With `--presence` it also logs when each enrolled device was last reached:

```text
presence: box recently reached, 0 s ago
presence: box last reached 91 s ago
```

- **Reached means it answered as the device you enrolled.** Neither enrolling a device nor what became of a file counts. If a different device answers in its place, it stops being recent at once.
- **It logs changes only.** A device is recent for three times `--every`, so 90 seconds unless you change that. A busy sync can delay a line until it ends. If waits or syncs take longer than that time, a device that always answers can go back and forth.
- **"Last reached" does not mean off.** `hakod` makes no extra contact for this. A device that you only send to is contacted only when something is waiting for it, so it soon stops being recent.
- **A device that has not answered since the start has no line,** and neither does one that you remove. Nothing is saved, so a restart begins again.
- **The age counts from just before connecting,** so it can be a little too long. After the machine slept or its clock was changed, a device is not recent until it answers again.
- **It covers enrolled devices only.** With `--lan`, the `lan: ` lines say when contact with a paired device works or fails, without an age.
- **It covers contact from this side only.** These lines are only for the log. For the state of your devices now, use `hako devices`. If a sync fails as a whole, the devices it reached are not counted, but a different device in the place of one still is.

## Trust

- **SSH proves which machine answered.** Hako refuses host keys that you haven't accepted, or that have changed. It also checks that the Hako folder has the ID you enrolled, before sending any file or file name.
- **The box gets no way back in.** Only the desk connects. Hako turns off agent, X11 and port forwarding for its connection, whatever your SSH configuration says, and doesn't reuse a shared one.
- **The box can only answer.** The desk accepts a reply only to an item it sent to that same box.
- **The desk's access is not limited by Hako.** An SSH login is usually a full shell, so `--allow` is no protection for the box.
- **A device ID is a label, not a password.** Anyone who can write to a Hako folder can forge its contents. The hash catches damage, not tampering.

## Commands

| Command | What it does |
|---|---|
| `hako init --name NAME` | Sets up the Hako folder: `$HAKO_HOME`, or `~/.local/share/hako` |
| `hako peer add NAME --ssh HOST --allow send,return` | Shows the other side's ID, asks you to confirm, then remembers it. Use `--local PATH` for a folder on this machine |
| `hako peer remove NAME` | Stops all contact. Spell the name as you enrolled it |
| `hako devices` | Lists this device and every one you enrolled or paired, with its ID, what is allowed and whether it answers. Contacts nobody. With `--watch` it goes on and tells what changes |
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

### What `hako devices` shows

```text
desk  ID 0b0e…  this device
box  ID 7d41…
  enrolled over SSH at box; presence unknown
  this device may send files and collect replies
phone  ID c2a9…
  paired by its minip2p key 12D3…; presence unknown
  paired with this device's key 12D3…; not checked whether that is still its key
  if it is, this device may send files and collect replies
  if it is, it may only send files here
  said when paired on 2026-12-28, not proved: Android, phone, handles files, replies
```

IDs and keys are shown whole; they are cut short here.

- **It shows what `hakod` found out.** The command contacts nobody itself. `hakod` notes in the Hako folder whether your enrolled devices answer, for as long as it runs. `hako-paired run`, which `hakod --lan` starts, does the same for paired ones. Only a contact that began while the program for it ran counts as more than a date.
- **"Connected now" means that something moved** in an open conversation within the last 45 seconds. A long transfer stays so while its content moves. While nothing moves, as when a slow device saves a large file or has gone without a word, it soon ends. While a file is sent, "moved" only means that the connection took more of it, so this can be a little late to end. Hako notes movement only every 20 seconds, so after a pause of about half a minute in a transfer this can be missing for some seconds, until something moves again.
- **"Last reached 12 s ago" is no connection.** The device answered then, and may be gone since. It is shown for three times the `--every` of the program that keeps contact with it.
- **"Offline" means that the last try failed** and that the device has not answered for that long. It may be on all the same.
- **"Presence unknown" does not mean off.** Nobody looks, as when neither `hakod` nor `hako-paired run` keeps contact with the device, or there is no fresh sign of it yet. That is also so right after that program was started, and after this machine slept or its clock jumped. A sleep or jump of less than 5 seconds goes unnoticed.
- **After startup, sleep or a clock jump, only a fresh answer counts.** It must be to a question sent after that event. For an incoming call, the first greeting or request after the event is not enough, because it may have waited here. The next request counts if it follows this device's answer. During a long transfer this can take until after the file is through.
- **If an enrolment only lets you send to a device, Hako contacts it automatically only when a file waits for it.** This also applies if the device is paired too. It can still call, and the rule for incoming calls applies. Without such an enrolment, `hako-paired run` contacts a paired device [on its usual schedule](hakop2p/README.md#what-run-does) if it is one that it looks for.
- **"Last seen" is a date** that also stays when `hakod` or `hako-paired` ends, until you remove the device.
- **Only proof counts.** For a paired device that is its key and ID. Over SSH that is the accepted host key and the enrolled ID. For a folder on this machine it is only the ID.
- **It gives nobody any rights,** and stays on this machine. Other devices are not told whom you know or who answers.
- **`--watch` tells a device again when something about it changes,** and not each time it answers. It looks once a second and writes nothing to the disk. If records cannot be read for a while, or their whole folder is gone, it says so, repeats nothing that they said, and does not call those devices removed. If a device is both enrolled and paired and only one of the two records cannot be read, the other one is still shown. "Removed" means that Hako looked again and the device has no record any more, and that no unreadable one with its name could be its own. If its records are gone but there is such an unreadable one, the device stays with its name and ID alone: "whether it is still enrolled or paired is not known". If a record that decides what this device may do cannot be read, it says "not known" for that, and not "may not". That can be the enrolment, which may forbid something, or the pairing, if the enrolment has no usable place. `hako devices` without `--watch` shows what the records that it can read allow, and names those that it cannot.
- **A missing `peers/` folder forbids nothing.** Hako takes that for a folder in which no device is enrolled. So while it is moved away, a program may send files to a paired device, or collect its replies, although the enrolment forbids that. It refuses again once the folder is back. Stop `hakod` and `hako-paired` before you move or restore it.
- **`--watch` ends when its reader closes the output or ends,** not when that only stops reading. For a pipe or a socket on this machine that is within about a second. On macOS a named pipe may show it only when something is told. Over TCP, a program that closed its end looks the same as one that only stopped sending, so there it ends only after it told something that nobody took, or once the other side resets the connection.
- **If its reader stops but keeps the output open, `--watch` waits,** as other commands do, once the pipe is full. Until you read on, it does not look again, and tells neither news nor warnings. Then you first get what was held up, with the warnings of that look, although it may be over by now. After that comes the latest state, not every one in between. So read all the time, or close the output.
- **Its warnings go to standard error, and nobody has to read them.** Each comes right after the news of the look that found it, once, and again if the trouble comes back. If they are not read, `--watch` goes on without them, and tells later what still holds. Many of them can take several looks. A warning that was begun is finished first, even if the trouble is over by then. One that was not begun is dropped if a later look finds the trouble gone.
- **Give it a standard error of its own if you can.** If another program writes to the same one, that can take the room that was there, and then `--watch` waits after all. The words of both can also mix within a line. And if the watch ends with an error, as when its own output fails, it tells that as any command does, and waits if nobody reads it.
- **Names are the ones you gave.** What a device calls itself is not shown. One that is both enrolled and paired is listed once if name and ID are the same.
- **What a device said about itself is only that.** If the program that paired it kept that, its system, its type and what it can handle are shown with the date. Nobody proved any of it, it can be out of date, and it allows nothing. Words that this version does not know are shown as unknown. It goes when the pairing ends. `hako-paired accept` keeps it from the code of the other device, and another program can with `pair_as_seen_claimed`. A device that was only paired with `hako-paired pair`, as a script does, or before `accept` kept this, has no such line.
- **A pairing counts only for a program that uses the key of this device that it was made with.** `hako` does not read that key, so it says that this was not checked. Compare it with the key that `hako-paired setup` printed. After a new key, a program that is still running with the old one goes on letting the device in, so stop or restart it.
- **A device that only another program can reach is not an error.** If a program enrolled it over a connection of its own, `hako devices` says that `hako` and `hakod` cannot reach it there. `hako sync` still passes over it and exits `1`.
- **Devices that share a name, an ID or a key are listed apart,** each with the conflict, and the command exits `1`. It does the same for a pairing whose two keys are the same or not from the same transport. Names that differ only in case are a conflict too, but Hako still goes by the exact spelling. Hako refuses to make such a conflict, but a restored or edited folder can have one. `hako peer remove NAME` removes both the enrolment and the pairing with that name.
- **A record that cannot be used is named,** the others are still listed, and the command exits `1`. That includes an enrolment with SSH settings that `hako sync` refuses. If all enrolments or all pairings cannot be listed, it says so and still shows the rest. Only files called `NAME.json` count as records, where `NAME` is a valid device name. Others are ignored, as by every command.
- **Only devices you added are listed.** A desk that sends to this box over SSH is not, unless you enrolled or paired it here too.

## What to expect

- **Retries are safe.** An item can be sent many times and is stored once. If contact is lost mid-transfer, run `hako sync` again.
- **An item is for a device, not a name.** If you enrol another device under the same name, it never gets what you saved for the first one. Those items are "not enrolled" and `hako sync` exits `3`, until you enrol the first device again, under any name. If a different device answers and you have not enrolled it, nothing is sent and the exit code is `1`.
- **Uncertainty is shown.** If a transfer fails after a file was offered, its state is "may have arrived" until the next sync settles it.
- **One damaged item does not stop the others.** `hako` and `hako sync` name it and exit `1`. `hako peer add` still stops if the damaged item is for the device being enrolled.
- **The desk is not told about a reply the box cannot read.** If the box's record or receipt for a reply is damaged, the box leaves that reply out and `hako sync` can still exit `0`. Run `hako` on the box to see it.
- **Received files are inert.** They are never opened or run, and are saved without execute permission.
- **One regular file per item, up to 100 MiB.** Hako does not send folders.
- **Nothing happens in the background** unless you leave `hakod` running. Otherwise items move only when you run `send` or `sync`.
- **Undelivered items expire after 7 days.** Your copy is kept. `hako sync` says so once, after everything else it prints, and exits `1` that time. For a device that is not enrolled, it says so once the device is back. If Hako cannot save that it told you, `hako sync` still delivers and collects first, then prints the storage error and exits `1`. A later sync tells you.
- **Hako keeps saved items after delivery or expiry.** Each side keeps its own copy. A sync clears unfinished transfers from `tmp/` in the Hako folder it runs on, once they are more than a day old.
- **Slow links need patience.** Over SSH, Hako waits up to 5 minutes for the box to confirm a file after sending its last byte.
- **Both machines must be awake together** at some point. An unreachable box means "waiting".
- **On a disk that ignores case, as most Macs have, a long history slows down collecting.** For each reply, the box lists its folder of sent items twice and the desk once, to be sure of the exact name. In a test on Linux that imitated such a disk, one listing took 1 ms with 1000 items and 4.4 ms with 4000.
- **On a Mac, received files may not be marked as downloaded,** so macOS might not warn you before you open one.

## Development

All source, including the tests, is Blood.

```sh
blood check
blood lint
blood build hako.main -o build/hako
blood build hakod.main -o build/hakod
blood build hakod.testkit.main -o build/hakod-testkit
blood test --timeout 240
```

The longer timeout matters on macOS, where flushing to disk is slower and Blood's 30-second default is too short for some tests.

Build before testing: some tests run these three programs, or the ones named by `$HAKO_BIN`, `$HAKOD_BIN` and `$HAKOD_TESTKIT_BIN`. They also use `cat`, `mkfifo`, `pkill`, `sh`, `sleep` and `tail`, and need about 1 GB in `$TMPDIR`. A simulated disk covers write errors, a full disk and power cuts. The tests check the `ssh` command and run its remote half in a local shell, but they do not connect over SSH.

The rules, the folder and the conversation are a library, `hako`, in `core/`. The command is a separate package, `hako.cli`, at the root. It adds the arguments, the text and the exit codes. The library never prints: it tells typed events, and `Stdio` is not among its permissions.

| File in `core/src/` | Holds |
|---|---|
| `item.blood` | The item record and its checks |
| `store.blood` | The folder layout, saving, and item state |
| `wire.blood` | The messages between the two sides |
| `connection.blood` | What the answering side reads from and writes to |
| `transport.blood` | What the connecting side opens, reads from and writes to, and the version that starts a program |
| `box.blood` | The side that answers |
| `link.blood` | The command that starts the other side: directly, or through `ssh` |
| `desk.blood` | The side that connects, enrols, sends and collects |
| `report.blood` | The events the desk tells while it works |
| `outcome.blood` | What a call returns about each peer, item and reply |
| `pairing.blood` | Which devices may ask this one for something, by proved key |
| `devices.blood` | The list of all devices, enrolled and paired, with what is allowed and what is known about their presence |
| `keeper.blood` | Whether a program keeps contact now, and which run of it |
| `seen.blood` | Notes about who answered, taken during each contact |
| `presence.blood` | What those notes say about now |
| `watch.blood` | What changed since a program last asked |
| `claims.blood` | What a paired device said about itself, kept beside its pairing |
| `host.blood` | What a program with its own transport calls to pair and to let paired devices in |

| File in `src/` | Holds |
|---|---|
| `stdio.blood` | The box's connection over standard input and output, for `hako stdio` |
| `print.blood` | The line printed for each event |
| `finish.blood` | News of expired items, told once, and the exit code |
| `devices.blood` | What `hako devices` prints |
| `main.blood` | Commands and their output |

`hakod` is a third package, in `hakod/`. It uses only the library, never the command's code.

| File in `hakod/src/` | Holds |
|---|---|
| `round.blood` | What to log about a sync, and how long to wait for the next one |
| `presence.blood` | When each device last answered, and when to log that |
| `log.blood` | Writing the log without holding anything up |
| `lan.blood` | Starting `hako-paired`, passing on what it says, and stopping it |
| `talk.blood` | Leaving out a failed start that only repeats the one before |
| `main.blood` | The options, the lock, the loop and stopping |

`hakod/testkit/` is a program for those tests and the ones of `hakop2p/example` only. It ends a program whose test died, and stands in for a `hako` that hangs and for `hako-paired`.

`hakop2p/` is a project of its own, because it links a native library. Its [README](hakop2p/README.md) says how to use and test it.

Tests that run a built program are in `src/` and `hakod/src/`; the library's own are in `core/src/`.

Blood checks a package's permissions fully only when another project fetches it. `outside/` is such a project, so the commands above leave it out. It sends a file, collects a reply and replaces a device through the library alone, and prints nothing. It also does the first two over a connection of its own, without starting a process, with an enrolled device and with a paired one. Its tests also let a paired device in. To run it on the current commit, from this folder after a build:

```sh
hako=$PWD
git tag outside-check
cp -R outside /tmp/hako-outside && cd /tmp/hako-outside
blood pkg add "file://$hako" --tag outside-check --path core --name hako --caps Clock,Fs,Process,Random
blood check
blood build outside.main -o build/outside
HAKO_BIN=$hako/build/hako blood test
git -C "$hako" tag -d outside-check
```

Add the library by commit, because its names can change from one commit to the next. These are the calls a program starts with:

| Call | What it does |
|---|---|
| `init_home`, `open_home` | Sets up a Hako folder, or reads whose it is |
| `probe` | Contacts a device and says who answered. Saves nothing, but tells the device this one's ID and name |
| `enrol` | Remembers a probed device. Call it only after the user has agreed to the ID |
| `save` | Saves a copy of a file for an enrolled device. Sends nothing |
| `save_reply` | Saves a reply to a received item, for the other side to collect |
| `deliver` | Delivers one saved item to its device, and does nothing else |
| `sync_all` | Delivers what is unsettled and collects replies |
| `probe_over`, `deliver_over`, `sync_all_over` | The same three over a connection of your own |
| `serve` | Answers a desk over a connection of your own |
| `list_entries`, `item_state` | Reads the items and their last known state |
| `list_devices` | Lists this device and the enrolled and paired ones, with permissions and conflicts. Contacts nobody |
| `list_states` | As `list_devices`, with whether each device answers, as the programs that keep contact found out |
| `PresenceWatch.new`, `poll` | A subscription: what changed in that since you last asked |
| `open_keeper`, `close_keeper` | Says that your program keeps contact, so that what it finds out counts for others |
| `note_enrolled`, `note_paired` | Adds to that list what your program knows about reaching a device. Saves nothing |

`probe`, `deliver` and `sync_all` need the path of a `hako` program, and tell events to a `Report`; `Report.Silent` ignores them.

To reach a device without starting a program, provide a `Transport` and use the `_over` calls. They need no `Process`. The device's side provides a `Connection` and calls `serve`. Enrol the device with `Place.Other`, which records your own name for the transport and an address that only it reads. The protocol, the folder and the time limits stay the same. Three things are yours to get right:

- **Prove who is on the other end, in both directions.** `serve` trusts the ID a desk gives, and the desk can only compare the box's ID with the enrolled one. Over SSH, the SSH login and host key prove the rest. Hako adds no encryption or sign-in to a connection of yours.
- **Give up in time.** `open` limits its own wait, and reading and writing are told how long to wait. `Connection` is not told, so end it when the desk is gone.
- **Sync such devices yourself.** The `hako` command, `hakod` and `sync_all` pass over them as records they cannot use, and `hako sync` exits `1`. In the same way, your transport's `check` decides which records it takes.

`outside/src/memory.blood` is a small example, with both sides in one program.

`deliver` and `sync_all` return a `SyncReport`: one outcome for each peer, item and reply that the call handled. A call that does not fail may still have delivered nothing, so read `sent`. For example, an item whose device is no longer enrolled is listed as `Waiting` or `Unknown`, with `NotEnrolled` as the reason. A report says what that call learned and `item_state` says what is known now, so the two can differ.

Every report lists the expired items it met, again each time, so your program keeps its own record of what its user has seen. The command keeps its record in `notices/` in the Hako folder. The library never reads or writes that, so your program cannot use up the command's notices.

`list_devices` gives every device the presence `Unknown`. A program that contacts devices can note `Reached` or `Offline`, separately for an enrolment, by its ID and place, and for a pairing, by both proved keys. Both are about contacts that your program made since it started: `Reached` says how long ago the device answered, not that a connection is open, and `Offline` that the last try this way failed, maybe minutes ago. A device that was not tried is `Unknown`. A pairing that does not count takes no presence, and noting one never makes a pairing `Current`.

`list_states` fills that in by itself, and says more: a `Liveness` for each way to a device, and when it was last seen. The library notes who answered in every contact that proves it, in `seen/` in the Hako folder. Three things decide whether that says something about now:

- **A program has to keep contact.** Call `open_keeper` with your transport's identity and your usual and longest wait, and hold it for as long as your program contacts its devices. Without one there is only the date. It never fails, and `keeper_trouble` says why others see nothing. Open it before you contact anyone: a contact that began earlier gives only a date, also if it goes on. Of a device that calls this one, only what it asks after this side has answered its greeting counts, because the greeting may have waited in a queue. If the machine sleeps or its clock jumps during a call, the first request after that is not enough either. The next one counts if it follows this side's answer. This relies on a caller that waits for that answer, as Hako does.
- **You ask, and nobody calls you.** `PresenceWatch.poll` never waits. Call it about once a second, on any thread or in any program. It tells the latest state, not every one in between. A record that cannot be read, or a folder of them that cannot be listed or was there and is gone, is not a removal: the device stays with nothing known, and without what its record allowed. If all its records are gone, and one with its name cannot be read, that may be its own or not: then the device is told with neither an enrolment nor a pairing, and `Removed` or told in full once that is known. While a record that decides what this device may do there cannot be read, `rights_unknown` is true, and `may_send` and `may_collect` are false. That means "not known" and not "forbidden". Only the watch has this: `list_devices` and `list_states` show what the readable records allow, so look at their `unusable` and `unlisted`. None of them is a snapshot of a single moment. A record that is saved or replaced while they read can be missing until the next call.
- **It is no permission.** Use `standing` and the calls themselves for that, never a `Liveness`. What a transport of your own proves about a device that is only enrolled is not known here, so such a contact is not noted, also if the record says `ssh` or `local`. For those only `Transport.Processes` with `Start.Program` counts, because it says with `take_dialed` that it went where the record says. Hako trusts that answer, so a layer of yours that goes elsewhere must not pass it on as if it went there.

A list can be incomplete, so look at its `unusable` and `unlisted` too.

Pass your transport's own identity to `list_devices` if you have it. A pairing with an earlier key, which `list_paired` leaves out, is then listed with the standing `OldKey`. Without it a pairing is `Unchecked`, so do not show it as trusted, or `Refused` if no key could make it count. For an enrolment, `reach` says whether Hako itself can use the place, only a `Transport` with that name, or neither. `Custom` is not a promise: your transport's `check` still decides.

### Letting paired devices in

A program with its own way of connecting can let other devices in, and contact them, without SSH. **Hako has no such connection itself.** It opens no port and proves no key, and no `hako` command pairs devices or sends to one that is only paired. [`hakop2p/`](hakop2p/README.md) is a separate, experimental package that does this over MiniP2P, between a Mac and a Linux device or between Linux devices on a private network.

| Call | What it does |
|---|---|
| `make_card`, `read_card` | A device's public card: its ID, its name, and the key its transport proves |
| `upgrade_for_pairing` | Lets a folder hold pairings. There is no way back, so ask your user first |
| `count_held` | Counts what is still here for an ID. Show it before pairing, because the ID on a card is only a claim. Fails if an item cannot be read |
| `pair` | Remembers the device on a card and what it may do: put items here, collect its replies, or nothing, which is the default |
| `held_items` | As `count_held`, but answers the items themselves |
| `pair_new` | As `pair`, for a program that asked its user first. Only if the device is not paired yet and exactly the items that the user saw are held for it |
| `look_before_pairing` | Answers all that a user should see before pairing a device: this folder's ID, how the device is enrolled already, and the held items |
| `pair_as_seen` | As `pair_new`, only if all of that is still as the user saw it. The one to use after asking |
| `pair_as_seen_claimed` | As `pair_as_seen`, and keeps what the device said about itself. `list_devices` answers that as `claims`, without a proof. If it answers false, the device is paired all the same, and what it said may not be kept |
| `pair_reviewed` | As `pair`, for a command that a script may repeat. Only if exactly the items that were agreed to are held for the device. Replaces a pairing as `pair` does |
| `change_allowed` | Changes what a paired device may do, only if the pairing is still the one that the user saw. Never pairs. To let it collect, it also needs the IDs of the held replies that the user saw |
| `end_pairing` | Ends one pairing, only if it is still with the same ID and keys. Keeps an enrolment and all items |
| `serve_peer` | Answers one paired device over your `Connection`. You pass in both keys, as your transport proved them |
| `list_paired` | The devices paired with the key you name as this device's own |
| `save_paired` | As `save`, for a paired device, which you name by its key. Nothing but that key gets the file |
| `sync_paired_over` | Contacts one paired device over your `Transport`: delivers what is unsettled and collects replies |
| `sender_name`, `recipient_name` | The name your user gave the device that sent an item, or that it is for |

- **Your transport must prove both ends.** Hako compares the keys you pass in and cannot tell whether they were proved. An ID or name that the caller sends never lets it in.
- **Say who answered.** `sync_paired_over` sends nothing, not even a greeting, until your transport's `proved` answers exactly the paired key. The address you pass is only a hint, and the device's name and ID come from the pairing.
- **Pairing decides what the other device may ask for here.** What you send to it needs no permission in the pairing, because you save each file for it yourself. If you also enrolled the device, its record stays as it is, and a contact does not send or collect what that record does not allow, even if you change it on the way.
- **What you save with `save_paired` is for one key.** Only `sync_paired_over` sends it, to exactly the key you named and from exactly the key this device had. `deliver` refuses it and `sync_all` passes over it, even if a device with the same name and ID is enrolled over SSH. It is kept apart, in `pinned/` in the Hako folder, where an older `hako` does not look. If either key changes, it waits for the old pair of keys until it expires, so save it again for the new ones.
- **An answer to a paired device is for its key too.** `save_reply` and `hako back` see which key an item came from, and `serve` hands the answer to nobody. If the record of that key is lost, the file stays readable but cannot be answered. An older `hako` shows such an item as damaged. Items that arrived before this version are not covered: answers to them go to whoever has the device's ID, as before. If the device changes its key, send the answer as a new file with `save_paired`.
- **Use `serve_peer`, never `serve`, where others can connect.** `serve` believes the ID it is told, so it is only for desks that could get in anyway, as over SSH. Pairing does not change it.
- **Do not use `pair` for an answer that may be old.** It replaces what a paired device may do, and pairs a device that was removed meanwhile. `pair_new` and `change_allowed` compare what your user saw with the folder while nothing else can change it. If it differs, they change nothing and fail with `Conflict`, or `change_allowed` with `NotEnrolled` once the device was removed. Then look and ask again. `outside/src/manage_tests.blood` shows both.
- **`pair_new` does not look at enrolments, `pair_as_seen` does.** If a device is enrolled under the same name and ID, the pairing counts for that device. So a user who was not shown the enrolment, or was shown one that is gone, has to be asked again. `pair_as_seen` fails with `Conflict` then, also if only a setting of the enrolment changed. Other devices may change meanwhile.
- **`pair_as_seen` compares whole records, `pair_new` and `pair_reviewed` only the IDs of held items.** So it also notices if an item has another name or size than your user saw, which only happens if someone restores or edits the folder by hand. The record has the hash of the file, but the file itself is not read again. Which keys an item is kept for is not compared, and edits by hand after the check are not noticed.
- **Only your transport knows this device's key.** `pair_as_seen` compares the ID of the folder but not the key. If the key can be replaced while you ask, read it again right before and right after pairing. If it differs before, do not pair. If it differs afterwards, do not report success. The pairing is there, and it is not harmless, because a program that is still running with the old key lets the device in for what the pairing allows. But do not undo it by yourself: another program may have changed what it allows since. Tell your user, look again with `list_devices`, and end it only if it is still the pairing they mean and they want that. Then ask anew. Never pair again without a new answer.
- **`end_pairing` compares the name, the ID and both keys, and nothing else.** So it also ends a pairing whose permissions were changed since your user looked, or one that was removed and made again with the same keys, and does not say so. No call ends a pairing only if its permissions are unchanged. Use it when your user wants a pairing to end, never to undo a call of your own.
- **`pair_reviewed` checks the items, not the pairing.** It releases nothing but the items whose IDs you pass in, but like `pair` it can undo a change of what a device may do, and pair one that was removed. So use it for a command that says what to allow each time, and not for an answer that may be old. Get the IDs from `held_items`, and pass on the ones that were agreed to. A number is not enough, because one item can take the place of another.
- **They compare what is there, not what happened.** If a device was paired and removed again while your user was thinking, `pair_new` still pairs it. If it was removed and paired again just as before, `change_allowed` still changes it.
- **What a device says about itself is kept apart from its pairing,** in `NAME.claims` in the Hako folder. Nothing that decides what a device may do reads it, and trouble with it never fails anything else. It counts only for the saved pairing that it came with, and goes with that. If that pairing is replaced while Hako reads it, the next look shows what belongs to the new one. The same device paired again starts without it, also if an older program did that or the old words could not be deleted. `change_allowed`, `pair` and `pair_reviewed` take it along when they only change what the device may do. It is not shown while another record contradicts the pairing. But an enrolment or another pairing that cannot be read can hide that, and so can a folder of records that cannot be listed or is missing. Then it is shown all the same, if the pairing itself can be read, so look at `unusable` and `unlisted` too. Both can be empty and a conflict hidden all the same: a record that is changed, replaced or removed while Hako reads the records can be missed, and nothing says so. `PresenceWatch` looks once more for a record that it just missed, and does not show this if that one contradicts the pairing. What that look misses too is still not noticed. The device said all of this itself, so never allow anything because of it. If an older program changed the pairing, or if the Hako folder was copied or restored, there is usually nothing to show any more. Hako tells saved pairings apart by the number of the file and when it was written. A snapshot of a whole disk can keep both, and then it is shown again. And on a disk with coarse times, an older program that ends a pairing and makes the same one again at once could leave it what the device said before. If saving it or taking it along fails, it is usually gone too. But if only the last step of that failed, the flush of its folder, it is still shown until a power cut takes it. So when `pair_as_seen_claimed` answers false, tell your user that it may be missing, and do not pair again for it.
- **`NAME.claims` can outlive its device.** Hako deletes it with the pairing, but only if the file itself says exactly that name. If an older program removed the device, or if the file is damaged or cannot be read, it stays and counts for nothing. Nothing looks for such files, so delete them yourself if what they say should go. The name of the device is in the name of the file, so whoever can list the Hako folder sees it. A folder that Hako makes is for you alone. One that was there before, and empty, keeps the permissions that it had. A link there is never followed. A version that adds a field to the file has to raise its version number, `v`. Hako shows nothing from the file if it does not recognize the version number or a field in it, and deletes the file with the next change of what the device may do. The one exception is an extra field inside `record`, which tells the saved pairing apart: Hako ignores only that field, and it is lost once Hako writes the file again. A word that Hako does not know, such as a new type of device, is shown as unknown, and kept.
- **An item that cannot be read stops new pairings.** Nobody can tell whom it is for, and the device could get it unseen once it is readable again. So `count_held`, `held_items`, `look_before_pairing`, `pair_new`, `pair_as_seen` and `pair_reviewed` fail with `Damaged` and name the item, even if it is really for another device or was unreadable only for a moment. Try again, repair it, or move its folder out of `out/` or `pinned/`. If you put it back later, it is released to whichever device it is for, without another question. An item for that device in `out/` stops them too while `pinned/` has anything under the same ID, which only happens if someone moves or copies folders by hand. `change_allowed` fails like that only when it lets a device collect replies that it could not collect before. `end_pairing`, `remove_peer` and `hako peer remove` do not look at items, so no item keeps you from taking a permission back or ending a pairing.
- **Expired items still count.** A device gets nothing that expired, but this device's clock decides that. If it is set back, the device could get the item after all. So `count_held`, `held_items`, `look_before_pairing`, `pair_new`, `pair_as_seen`, `pair_reviewed` and `change_allowed` go on counting it.
- **`end_pairing` keeps the rest.** A device that is enrolled too can still be reached that way, so use `remove_peer` to forget it altogether. That goes by the name alone: if a restored folder has two different devices enrolled and paired under one name, `remove_peer` removes both, and `end_pairing` only the pairing. A pairing that is damaged can be ended without having seen it. One that the disk fails to read just now stays, because it may be good. So does one longer than 6144 bytes, which Hako never reads. Trying again does not help there: repair it, move it out of `pairs/`, or use `remove_peer`.
- **Allowing more needs records that agree.** When `change_allowed` allows anything new, every enrolment and pairing must be readable, and none may have the same name, ID or key for another device. Taking a permission back, or saving the same once more, needs only that one pairing and the record of the folder itself, `device.json`. If that cannot be used, `change_allowed` fails and changes nothing. `end_pairing` with the pairing that your user saw, and `remove_peer`, do not read it, but the commands `hako peer remove`, `hako-paired change` and `hako-paired unpair` do. So if you want to take one permission back and allow the other, and the call fails, take the one back in a call of its own.
- **Ending one pairing can let another one in.** A key that two pairings have counts for neither, which only a restored or edited folder can have. Once `end_pairing` or `remove_peer` ended one of them, the other one counts, for what it allows. `list_devices` shows both as a conflict, so look before you end one.
- **After a disk error, look again.** The pairing or the change may be there and count already, and a power cut could still undo it. Call `change_allowed` with what is there now, even if it is what you wanted, or `end_pairing`. If `end_pairing` itself failed, call it again with the same pairing that your user saw, and do not look the name up again: by then it can stand for another pairing. Only a call that succeeds is there to stay.
- **Both sides pair.** Each owner confirms the other's ID and key some other way than the card came, and decides alone what the other may do.
- **A pairing belongs to one key at each end.** If this device's own key changes, its pairings stay in the folder, but do not count for a program that uses the new key until both sides pair again. A program that is still running with the old key goes on letting those devices in, for what their pairings allow, until it stops or the pairing is ended or replaced. `pair` replaces such a pairing under the same name and keeps an enrolment, but checks nothing that your user saw. `pair_reviewed` does the same once the held items are the ones agreed to. `pair_new` and `pair_as_seen` refuse it until it is ended. `list_devices` lists it as `OldKey` if you pass in your own identity: give what it has in `paired` to `end_pairing(home, known.name, known.paired)`, which keeps an enrolment. `remove_peer` makes room too, but also forgets how to reach a device enrolled under that name, such as over SSH. Pass in the key your transport really uses, each time: Hako refuses one that differs from the pairing, but cannot tell which is right.
- **`remove_peer` and `hako peer remove` end a pairing.** Once they return, no new receipt or reply from that device is saved, whether it called or `sync_paired_over` contacted it. At most one message already on its way can still go out, even one that confirms a reply saved before, and a file that is being sent stops within 512 KiB. If contact was lost at that very moment, the reason noted with a waiting item can still be in the device's words. Other devices are not affected. If you pair the same device again with the same key, a contact from before can go on, but only as far as your settings allow by then. A `deliver` or `sync_all` that is already running, also over a connection of your own, can still finish with a device that was enrolled.
- **End quiet connections yourself.** `serve_peer` has no time limit, and does not limit how much a paired device may store.
- **A denied device hears so and can try again.** On its side, the report's `collect_refused` says why it got no replies, and `hako sync` exits `1` and `hakod` logs it once. Items it sent still count as delivered.

#### Before you upgrade a folder

Only `upgrade_for_pairing` changes a folder. `pair` refuses until then, and nothing else upgrades one by itself. It changes the version in `device.json` from 1 to 2. The device's ID, items and peers stay.

- **Older programs stop working with the folder, for good.** Every command of a `hako` from before pairing exits `1` and changes nothing. All but `init` say that the folder "was made by a different version of Hako". If it runs on the box, desks can no longer reach that box over SSH, and their items wait until it has a newer `hako`. So update `hako` everywhere the folder is used first.
- **Other machines can stay as they are.** What is said between two machines is unchanged, so an older desk or box still works with an upgraded one.
- **Removing every pairing does not undo it,** and there is no command that does. A new folder gets a new ID, so other devices have to enrol it again.
- **Do not edit the version back.** Pairings then stop counting, but an older `hako` cannot remove them. Upgrading again fails until `remove_peer` has removed each one.
- **A restored backup brings back what it held,** including devices you removed since. Each one has a record in `pairs/` in the Hako folder.
- **A crash leaves the old folder or the upgraded one.** Run the upgrade again if it failed.

A refusal is a `Problem` with a `text` to show and a `code` to act on. Trouble with a file or the disk is a `std.sys.IoError`. `outside/src/main.blood` shows most of this in use.
