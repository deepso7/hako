# Hako over MiniP2P

`hakop2p` lets paired devices on a private network send each other Hako files without SSH, over [MiniP2P](https://github.com/deepso7/minip2p), where each device proves its key to the other. It is optional: the `hako` library, `hako` and `hakod` are built without it, and only `hakod --lan` starts its example program.

**Experimental.** Build it from source, or add it to your program by commit.

- **Linux on x86-64** with glibc, **or macOS 15 or later on Apple silicon.** Nothing else.
- **Between a Mac and a Linux device, or between Linux devices.** Files and replies travel both ways. A Mac may first need [permission to use the local network](#if-a-mac-cannot-reach-the-other-device).
- **Private IPv4 addresses only:** `10.x`, `172.16.x` to `172.31.x`, `192.168.x` and loopback. It takes connections on one address, never on all of them, and nothing else can be dialed. There is no relay. You tell each device where the other is, or let `run --lan` [find paired devices](#without-addresses) on the local network.
- **A native library runs with your program's privileges.** It comes prebuilt with the binding, which `package.blood` names. The binding's own README asks for Blood 0.0.26, but build this package with 0.0.25, like the rest of Hako.

## Build it

`package.blood` names a commit of Hako and a release of the [MiniP2P binding](https://github.com/deepso7/minip2p-blood), and `package.lock` pins the exact content of both. Besides what Hako itself needs, linking on Linux takes `ld.lld` and the GCC runtime library (`libgcc_s`), and on a Mac Apple's command line tools (`xcode-select --install`). Rust is not needed. In this folder:

```sh
blood pkg fetch
blood check
blood lint
blood build hakop2p.example.main -o build/hako-paired
(cd .. && blood build hakod.testkit.main -o build/hakod-testkit)
blood test
```

The last program stops what a failed test would leave running.

To test a change to `core/` too, work in a copy of this folder, so that no path of your machine gets into the two files. From the main folder, with the change committed:

```sh
hako=$PWD work=$(mktemp -d)
blood build hakod.testkit.main -o build/hakod-testkit
cp -R hakop2p "$work" && cd "$work/hakop2p"
blood pkg add "file://$hako" --rev "$(git -C "$hako" rev-parse HEAD)" --path core --name hako --caps Clock,Fs,Process,Random
export HAKOD_TESTKIT_BIN="$hako/build/hakod-testkit"
```

Then check, build and test as above, without building the testkit again: the copy has no main folder beside it.

## Try it

`example/` is `hako-paired`, a small program that uses the package. It works on the same folder as `hako`, which still makes the folder, lists items, saves replies and removes devices. You start it yourself, except that [`hakod --lan`](../README.md#with-paired-devices-too) runs it for you.

With `hako` from the same commit on both devices:

```sh
# On the desk, which is a laptop.
hako init --name desk
hako-paired setup --upgrade-folder      # older hako programs refuse the folder from then on
hako-paired code --type laptop          # one line, for the box
# On the box, which is a server.
hako init --name box
hako-paired setup --upgrade-folder
hako-paired code --type server          # one line, for the desk
```

The code is one line, such as `hakop2p1:linux:laptop:files+replies:ID:KEY:desk`. On each device, start `accept` and paste the code of the other one when it asks:

```sh
# On the desk, which is a laptop. Paste the code of the box.
hako-paired accept --name box --type laptop --allow send,collect
# On the box, which is a server. Paste the code of the desk.
hako-paired accept --name desk --type server --allow send,collect
```

`--name` is what you call the other device here. `--type` says what this device is, for the other one.

**Before you paste, look at what you copied:** exactly one line of plain text that starts with `hakop2p1:`, from the other device itself, with nothing after it. Never put a code into a command for the shell, which could run what is in it. `accept` throws away further lines that come with a paste, but only as far as it can. Lines of a paste that is long, slow or cut off, or that come after `accept` has ended or was killed, can still reach your shell, which may run them.

`accept` then shows the whole ID and key. **Compare both with what the other device itself shows,** on its own screen or over SSH to it. Capital and small letters differ. If they are the same, type `yes` with the number that `accept` asks for. Anything else pairs nothing. The code holds no secret, but someone who can change it on the way could put in a key of their own, and only comparing shows that. What was typed or pasted before that question is thrown away first, and if that is not possible `accept` does not ask. The number is random, for the case that something still arrives late, and says nothing about the other device. If you paused the terminal with Ctrl-S, `accept` goes on after Ctrl-Q.

- **Both sides accept.** Until then nothing travels. It can be done while `run` is running.
- **Without `--allow` the other device may do nothing here.** You can still send files to it, if it allows that.
- **The name, platform, type and abilities in a code are only claims.** You choose the name to use here, and the rest changes nothing. `accept` keeps the platform, type and abilities with the date, in `NAME.claims` in the Hako folder, and `hako devices` shows them as what the device said, not proved. If that may have failed, `accept` says so. The device is paired all the same, so do not pair again for it. [What can become of that file](../README.md#letting-paired-devices-in) is said there.
- **`accept --type` says what this device is,** in the code that it prints for the other one at the end. Without it that code has the type `other`, so use the one from `code --type` instead.
- **`accept` is only for a device that is not paired here yet,** and changes no pairing. If files or replies for its ID are already here, it lists them, and you agree to exactly those. Files may then be sent to it, and it can collect the replies only with `collect`. What was saved for one key still goes to nobody else. If one cannot be read, it names that one and stops, because nobody can tell whom it is for.
- **If the device is enrolled here already, `accept` shows how it is reached.** The pairing then counts for the same device, and what the enrolment does not allow this device to do is not done over the pairing either.
- **If something changes while it asks, nothing is paired,** also if the device is enrolled, removed or set up differently meanwhile. Start again to see what is there now. `hako devices` shows what is paired and enrolled. In two cases the device may be paired although `accept` failed: after a disk error, and if the key or ID of this device changed while it saved, as told below. It says so, and where to look.

A code is plain text of at most 256 characters, so any program that draws QR codes can show it. Hako does not draw or scan them.

**If the key of this device is replaced at the very moment that `accept` or `pair` saves,** the pairing can be saved for the old key. Both look again afterwards. If the key or ID has changed or cannot be read, they say so and exit `1`. If what the other device says about itself may not have been kept either, `accept` adds that at the end. They know what they saved and not what is there now, because another program may have replaced or ended it since, and so they take nothing back. If it still is there, a program that runs with the old key can go on using it. Before you change anything, look with `hako devices` at both keys of the pairing, this device's and the other one's, and with `hako` at everything that is kept. Stop programs that still run with the old key, and see to it that the right key is there. Only if the pairing is not the one you want, `pair` puts one for the key that is there in its place. That allows only what you give it with `--allow`, and nothing without it. Never let a script do this by itself.

#### In a script

`accept` always asks, and only on a terminal. A script that already has the ID and key from a source it trusts uses a card and `pair` instead, which also changes what a paired device may do:

```sh
hako-paired card > box.card             # on the box
hako-paired pair box.card --name box --id ID --key KEY --allow send,collect
```

`setup` prints the ID and key too. Do not copy them from the card, because `pair` is there to compare the two.

If files or replies for that ID are already here, `pair` says how many and stops, because the device could get them once it is paired. Look at them with `hako`, and add `--held` with that number if it may have them all. `hako` lists everything that is kept here, but by name and not by ID. What was saved for this device under an earlier name can show that name. With the right number, `pair` goes on only if exactly the items that it counted are still the ones here. If one came or went at that moment, it changes nothing and fails.

**`--held` says how many, not which.** If one item was delivered and another saved since you looked, the number is the same and the new one is released too. So look right before you run it, or use `accept`, where you agree to exactly the items that it lists.

**After a disk error, do not just repeat the command,** and never let a script do that. The device may already be paired as you asked, or be as it was before, and a power cut could still change that. Look at the pairing with `hako devices`, and at everything that is kept with `hako`, because other items may be here by now. Go on only if the device may have every one that is for it, with `--held` and their number as it is then.

On the box, and then on the desk:

```sh
hako-paired serve --listen /ip4/192.168.1.20/udp/4001/quic-v1
hako-paired send report.pdf --to box --at /ip4/192.168.1.20/udp/4001/quic-v1 --listen /ip4/192.168.1.10/udp/0/quic-v1
```

`hako back ID FILE` on the box saves a reply, and `hako-paired sync box --at … --listen …` on the desk collects it. `hako devices` lists the pairings with their keys and what each allows, and `hako-paired unpair desk` ends one.

### Change or end a pairing

```sh
hako-paired change box --allow send     # all that it may do here from now on: send, collect, both or nothing
hako-paired unpair box
```

Both work while `run` or `serve` is running, which goes by the change from the next request on. Spell the name as `hako devices` shows it.

- **Taking away never asks,** and works even if this device's key, another device's record or an item is damaged. The record of this folder itself (`device.json`), the folder `pairs` and the record of that pairing have to be readable. If the enrolments in `peers` cannot be listed, it says that the device may still be enrolled, for example over SSH. Use it instead of `pair`, which stops when something is kept for the device.
- **A limit: while `device.json` cannot be used, neither command can take anything away.** Both exit `1` and change nothing, and so does `hako peer remove`. No program lets a paired device in meanwhile, but **what each pairing allowed counts again as soon as that file is good.** So take pairings away in this order:
  1. Stop all that serves this folder, and keep it from starting again by itself: `hako-paired run` and `serve`, `hakod --lan`, which starts `run`, any other program that uses the library on this folder, and whatever restarts one of them, such as a system service. See that all of them have ended.
  2. Find out why the file cannot be used before you touch it, and keep a copy. Hako can also say "damaged" about a newer version's file that it does not understand. So compare the version `v` in it with the Hako you have, and use one that is new enough.
  3. If the file really is damaged, restore it. Hako has no command for that. Only put back a copy that you know is good: of this very `device.json`, from this same folder, with the same ID and the same version `v` as before. Never guess what was in it, put the version back or make a new one. Without such a copy, keep everything stopped.
  4. Once it is good, leave everything stopped and look with `hako devices` at all pairings and enrolments, not only at one. Two pairings with the same key count for neither, so ending one can let the other one in.
  5. Take away each one that you do not want. `hako-paired unpair` ends a pairing, and an enrolment stays. `change --allow nothing` is not enough to stop what goes out: files that are saved for the device may still be sent, and replies from it collected, once something runs again.
  6. Look with `hako devices` once more, and only then let the programs start.
- **Allowing more needs this device's key,** and every pairing and enrolment here has to be readable and must not contradict this one. It names the ones in the way. If replies are kept for the device, `collect` would hand them over at once, so `change` lists them and asks on a terminal, as `accept` does. If anything changes meanwhile, nothing more is allowed.
- **A change is for the pairing that `change` finds first.** If the name gets another pairing before it saves, with another ID or another key at either end, or if that allows something else by then, `change` changes nothing and says so. That holds for taking away too, and then what is there still counts.
- **A change is made whole or not at all.** One that takes one thing away and allows another needs all that allowing needs, and until it succeeds the device keeps what it had. If taking away is urgent, use `--allow nothing` first, once you see that the name still is that device, paired with the same key of this one.
- **If the key or ID of this device is replaced at the very moment that more is allowed,** `change` says so and exits `1`, also if the change was saved. Then it names both devices, what the command saved, and what is different about this device. What is there by then can be another pairing, because another program may have changed it or paired again, so nothing is undone. Compare both IDs and both keys with `hako devices`. If the ID of the other device or either key is not the same, it is another pairing. A new ID of this device alone does not make it one. If it is the pairing that the command changed, `--allow nothing` or `unpair` takes that away, without the key of this device. A program that still runs with the old key goes by the pairing for that key as long as it is there.
- **`nothing` is not the end of a pairing.** The device may not do anything here, but files that you save for it may still be sent, and replies from it collected. `unpair` ends that for the pairing.
- **`unpair` ends only the pairing.** What is saved stays here, and so does an enrolment with `hako peer`, for example over SSH. `hako peer remove` ends both, by the name alone. `change` and `unpair` leave enrolments alone and tell which one has the ID of the paired device, also under another name, and which could not be read. In a restored or edited folder the same name can be enrolled for another device, and then `hako peer remove` would remove that one too. A pairing that is damaged is ended too, but not one that the disk fails to read just now, because it may be good. Nor is one longer than 6144 bytes, which Hako never reads and which has to be repaired. `hako devices` may say no more than "Invalid argument" about that one.
- **Two pairings with the same key count for nobody,** which only a restored or edited folder can have. Ending one of them can let the other one in, so `unpair` names it and how to end it too. It never ends more than you named.
- **A pairing that cannot be read is not gone.** `change` says so and changes nothing, and once the record is readable again, it counts as before. `hako devices` says why it cannot be used. It has ended for certain only once `unpair` succeeds.
- **After a disk error, do not just repeat `change` or `unpair`,** not even `--allow nothing`, and never let a script do that. Both go by the name, and by then it can stand for another device or be allowed something else. A repeated `change` could give back what someone took away since, and `unpair` could end the wrong pairing. The error says which ID and key it was about, if the pairing could be read. Before you decide anew:
  - **Compare that ID and key, and the key of this device that the error names,** all of each, with what `hako devices` shows for the name. The same device can have been paired again for another key of this one, and that is another pairing. It shows them whole, the key without spaces, and what the record allows the device here. That does not have to count now, because it does not check whether this device still has the key that the pairing was made with. Where it says that the pairing does not count, it shows no rights, whatever the record allows.
  - **Look at what is kept,** with `hako`, if the device may collect replies. `hako` shows names and not IDs, and can show an earlier name of the device. `change` lists them only when it newly allows that.
  - **Only a command that succeeds is there to stay.** Until then a power cut could undo what `hako devices` shows.
  - **If the name is not listed as paired any more,** there is nothing to change, so do not pair it again just for that. After a failed `unpair` it has ended as far as can be told now, and a power cut could still bring it back. Do not use `unpair` again to make sure, because it would end whatever has the name by then. What `hako devices` shows after the next restart of this device is there to stay. If the device must not get in, stop all that serves this folder and whatever starts that again by itself, and keep it stopped until you have looked after that restart. `hako-paired` cannot make sure of exactly the earlier pairing. A program that uses the library can, because it calls `end_pairing` again with the very pairing that was meant.
  - **If it still is listed after a failed `unpair`,** with the same ID and both keys, it has not ended. To end it then is a new decision.
  - **If the pairing cannot be used,** nobody can tell whose it is, so repair the record.

### Leave it running

`run` does both sides in one program, so files and replies travel without another command. Each device names the ones it contacts and where they run:

```sh
hako-paired run --listen /ip4/192.168.1.10/udp/4001/quic-v1 --peer box=/ip4/192.168.1.20/udp/4001/quic-v1   # on the desk
hako-paired run --listen /ip4/192.168.1.20/udp/4001/quic-v1 --peer desk=/ip4/192.168.1.10/udp/4001/quic-v1  # on the box
```

It has the key to itself, so `send` and `sync` are refused meanwhile. Use `queue`, which only saves a copy in the folder, also while nothing runs:

```sh
hako-paired queue report.pdf --to box
```

#### Without addresses

```sh
hako-paired run --lan
```

Run this on both devices. Each picks its own address and port, finds every device that it is paired with on the same network, and follows when either address changes. It contacts at most 32 devices, also one that you pair while it runs, and takes `--every` and `--longest` too. It never pairs devices.

- **One wired or Wi-Fi network with a private address is used,** and no VPN, bridge, mobile modem or virtual machine's network. A phone or modem that poses as a wired network counts as one. With several, the one with the default route is used. If that does not settle it, `run` says which addresses there are and waits. Hako does not read the default route itself. It compares which address the system would use for two far-off places, so with unusual routes it can pick another network. Then choose with `--listen`.
- **Only the main address of a network counts,** not further ones that it has. If `run` sees that address on several networks of this device, it says so and waits. It can miss an address with a label of its own on Linux, and a further address of a network on a Mac. So do not use `--lan` where another network of this device may have the same address.
- **It does not know one network from another.** It goes by this device's address, so it does the same at home as in a café. Stop it, or name addresses, where you do not want this device to be seen.
- **Everyone on that network can see this device's key and address,** because devices find each other with mDNS. mDNS goes by the chosen address and not by the hardware, so it also runs on any other network of this device that has the same address, on Linux too. The key is public and only paired devices are served, but others can recognise the device by it. If that matters, name addresses instead.
- **What it finds is only a hint.** Anyone on the network can claim to be anywhere. So `run` dials only addresses on this very network and only for paired keys, and says nothing before that key is proved. On Linux it also looks, right before each dial, whether the system now sends such packets straight out of this network, and does not dial if a VPN or a rule leads them elsewhere. On a Mac it can only look which address of this device would be used, and a VPN can use the same one. Someone there can still keep two devices from finding each other.
- **`--listen ADDRESS` chooses the address,** for example in a container, or with a fixed port that your firewall lets in. The firewall must also let in UDP port 5353. Some networks, such as Wi-Fi for guests, keep devices apart, and then nothing is found.
- **Without a network it waits** with nothing open that others could reach, and goes on by itself when there is one.

**On Linux, `--lan` holds connections to the chosen network,** also when you choose it with `--lan --listen ADDRESS`. That has limits, which are below.

- **The system's routes cannot lead a connection to another network,** neither what this device sends first nor its answers to a device that calls, also when a route changes meanwhile. MiniP2P asks the system before each send, which may include several packets. If a route or rule that it can see leads them to a VPN or forbids them, they are not sent. Contact is then lost, and works again once the rule is gone.
- **A router on the same network can still come in between.** `run` dials only where the system goes straight to the other device. If a route changes after that, or for answers to a device that calls, packets may go through a router on the chosen network, and Hako does not see where that sends them.
- **It cannot see all of the system's rules.** It misses those that go by a packet's mark, so a packet that such a rule would lead to a VPN or forbid may still be sent. What IPsec or `tc` redirects can still leave by another network. A rule that is added at the very moment of sending can miss what is being sent.
- **If the system does not allow it, `run` says so and waits,** with nothing open that others could reach. It never goes on without the hold. Linux before 5.7 allows it only with the right `CAP_NET_RAW`, and before 5.1 not at all, unless your distribution changed that. Do not run Hako with more rights for this. Name addresses instead, without the hold.
- **If the network's interface is removed and comes back,** also with the same name and address, `run` starts anew on it by itself.
- **mDNS is not held.** It goes by the address, as said above.

**On a Mac, `--lan` does not hold connections to one network.** They go where the system's routes send them. The look before each dial is only a look: a route can change afterwards, and answers to a device that calls are not looked at. The system also picks the address that mDNS packets come from, which can be another one of the same network.

**With `--listen` and `--peer` but without `--lan`, nothing is held,** on Linux and on a Mac. Connections use the address that you named and go where the system's routes send them. If nothing may ever leave by another network there, set that up in the system.

**A private address is not a firewall.** Everyone on that network can connect to the port, and so can whoever the network lets in from elsewhere, such as over a VPN or a forwarded port. They are cut off unless they are paired. Use this on networks that you trust, and limit who reaches the port with a firewall if you need to.

#### What `run` does

- **`--peer` says whom to contact, not who may call.** Any device that is paired can call, and do what its pairing allows. To keep one out, end its pairing with `hako-paired unpair`.
- **What is saved goes out at once.** `run` looks at the folder once a second. A reply saved with `hako back` makes it call the desk, which then collects the reply. One saved within 5 seconds of a contact in which nothing was sent or collected may wait for the next one.
- **Otherwise it makes contact every 30 seconds** (`--every`). While that fails it waits twice as long each time, up to 10 minutes (`--longest`). It tries again early when a device calls that could not be reached, when something is saved, or when you pair, enrol or remove a device.
- **Starting both devices at about the same moment can delay the first delivery.** They dial each other then, and MiniP2P keeps only one of the two connections, which can end a contact that just began. What you saved stays saved and goes out with a later contact, normally the next one after `--every`.
- **Content is not sent again and again.** After a transfer was cut off or not confirmed, it leaves that device alone for at least `--every`. Then something saved or a changed pairing makes it try early, but a call does not. Other devices are not affected.
- **A damaged file or reply does not hold up the rest** as long as none of it is sent. A reply that arrives damaged, or that cannot be saved here, comes again with each contact, so those are at least `--every` apart.
- **Strangers get nothing.** A device that is not paired is cut off, and `run` tells of at most one a minute.
- **It stays in the foreground** and installs nothing. Ctrl-C or SIGTERM stops it, as it does `serve`, and the next contact settles what was cut off. If something holds that up, such as another program that keeps the folder locked or a log that nobody reads, it exits after 10 seconds anyway. If it cannot go on by itself it exits `1`, and does not start again.
- **It shows which paired devices answer.** While it runs, `hako devices` says so, and `hako devices --watch` tells what changes. [What the words mean](../README.md#what-hako-devices-shows) is said there. A device that is contacted counts once it has proved its key and answered the greeting as the device you paired. For one that calls, its key and greeting are not enough, because they may have waited in a queue or while this device slept. It counts once it asks something after this device has answered its greeting. If this device sleeps or its clock jumps during a call, the first request after that is not enough either. The next one counts if it follows this device's answer. What is found on the network never counts. `serve`, `send` and `sync` leave only the date when a device was last seen. If `run` cannot tell others that it keeps contact, it says why on standard error and goes on. When another program does that already for the same key, what `run` finds out counts for that one. If standard error is full and nobody reads it, that warning waits, and `run` answers no device that calls until there is room again. Ctrl-C, SIGTERM and the end of its input with `--until-eof` stop it all the same, within about 10 seconds.
- **Not every paired device is looked for.** With `--peer` those are the ones that you name, and with `--lan` at most 32. Any other paired device can call, and is known to answer only after it did. Until then its presence is unknown, which does not mean that it is off.
- **`hakod --lan` can run it for you,** beside the enrolled devices that `hakod` syncs with. Then do not start `run` yourself.
- **Another program can own it.** With `--until-eof` it also stops when its standard input, which has to be a pipe, is closed. The system does that however the program at the other end ends.

Without `run`, `send` and `sync` exit `0` when everything is settled, `3` when a later sync has to go on, and `1` for trouble.

### If a Mac cannot reach the other device

macOS may block the app that starts `hako-paired`, such as a code editor or another third-party launcher, from the local network, even if `ping` works. Look for that app in **System Settings > Privacy & Security > Local Network**. Allow only apps you trust, because the permission is for the app and not just for Hako.

### Test `--lan`

`blood test` never searches a network. `lab/` does, also through `hakod --lan`, with devices that the test makes up in a container without a network, and it does nothing anywhere else. CI runs it on Linux, as [`ci.yml`](../.github/workflows/ci.yml) shows.

## Use it in a program

Blood wants your approval for the two packages behind this one, and for the native code, so first add this to your `package.blood`:

```blood
    ffi: Ffi {}
    grants: [
        Grant { via: ["hakop2p", "hako"], caps: [.Clock, .Fs, .Process, .Random] }
        Grant { via: ["hakop2p", "minip2p"], allow_ffi: true }
    ]
```

```sh
blood pkg add https://github.com/deepso7/hako.git --rev COMMIT --path hakop2p --name hakop2p --allow-ffi --caps Clock,Fs,Net,Process,Random
blood pkg fetch
```

That also gives you `hako` and `minip2p`, at the versions this package names. `.Process` is there only because `hako` asks for it. Nothing here starts a program.

| Call | What it does |
|---|---|
| `make_key` | Makes this device's key in a new file that only its owner can read. Never replaces one |
| `flush_key` | Makes sure that a key from an earlier, interrupted try is on the disk |
| `identity_at` | What a device with that key proves about itself, for `hako.make_card` and `hako.pair` |
| `open_node`, `close_node` | Opens this device's end on one private address, and lets go of it. Tasks can share a node |
| `node_identity`, `node_route` | Who the node is, for `hako.save_paired`, and where others reach it |
| `queue_file` | Saves a file for a paired device, by the name you gave it. Needs no node, so it works beside a program that has one |
| `check_route` | Whether an address can be passed to `sync_with`. Ask before `hako.save_paired`, or a mistyped one leaves a file that is sent later |
| `sync_with` | Contacts one paired device: delivers what is unsettled and collects replies |
| `open_lan_node` | As `open_node`, but picks the address itself, finds devices on that one network, and on Linux holds connections to it |
| `follow_lan` | Moves such a node when this device's network changed. Call it about twice a second |
| `lan_state` | Where such a node is, or why it is nowhere or cannot look for devices |
| `sync_found` | As `sync_with`, wherever the device is found |
| `find_routes` | Where a paired device may be now. A change is a reason to try `sync_found` early |
| `serve_next` | Waits for one paired device to call and answers it with `hako.serve_peer` |

Provide `minip2p.Native` beside `std.sys.Host` in `main`, and for `open_lan_node` and `follow_lan` also `std.os.Libc` and `hakop2p.Links.System`. `example/src/main.blood` shows all of it, and `run.blood` beside it how to keep contact.

- **Only paired devices, by key.** `sync_with` connects to the holder of the paired key or to nobody. A caller whose proved key is not paired is cut off without looking at what it said, also while the node is busy with another device. There is no way to enrol a device here, and `hako.serve` is never used.
- **The key is the device.** Whoever can read the file can pose as it. A key that is missing, damaged or open to others stops the node, and is never replaced. If it is lost, stop every program that still runs with it, make a new one and pair again on both sides. Until such a program stops, it goes on letting in the devices that were paired with the old key, unless their pairings are ended or replaced. Files and replies saved for the old key are not sent to the new one, so save them again.
- **One program for each key.** A node holds a lock on the key file, so a second one on this machine is refused. Do not copy the key to another machine: the lock cannot see that. A device that serves and sends has to do both in one program, from two tasks.
- **Lost contact is safe.** Sync again: a file is stored once, however often it was sent.
- **Each conversation has a stream of its own.** It starts only when the other side answers on it. One that is finished ended well, and one that is cut off is lost contact.
- **Callers are answered one at a time,** and a quiet one is dropped after 30 seconds. Until then it keeps the others waiting.
- **A caller that waits holds little.** Until it is answered, a call may hold no more than its greeting, and only so many may wait: 16 from one device, and 64 from all paired ones. The rest are cut off, and the caller has to sync again. Anyone on the network can still connect and be cut off, over and over, which costs some work, and MiniP2P itself takes in a little before this package sees it. So listen only on a network you trust that far.
- **Keep calling.** A node does its network work only inside these calls. One that is left alone for 30 seconds loses its connections, and the next call connects again.
