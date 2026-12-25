# Hako over MiniP2P

`hakop2p` lets paired devices on a private network send each other Hako files without SSH, over [MiniP2P](https://github.com/deepso7/minip2p), where each device proves its key to the other. It is optional: the `hako` library, `hako` and `hakod` do not use it.

**Experimental, and there is no release yet.**

- **Linux on x86-64 only,** with glibc.
- **Private IPv4 addresses only:** `10.x`, `172.16.x` to `172.31.x`, `192.168.x` and loopback. It listens on one address that you name, never on all of them, and nothing else can be dialed. There is no relay and no discovery, so you also tell each device where the other is.
- **A native library runs with your program's privileges.** It is built from the commit of MiniP2P that `package.blood` names.

## Build it

`package.blood` and `package.lock` name the exact commits of Hako and MiniP2P that this was tested with. Blood fetches and checks both, but not the native library, because no release of MiniP2P has it yet. Build that from the same commit with Rust 1.91, in this folder:

```sh
rev=$(sed -n 's/.*minip2p.git", rev: "\([0-9a-f]*\)".*/\1/p' package.blood)
git init build/minip2p
git -C build/minip2p fetch --depth 1 https://github.com/deepso7/minip2p.git "$rev"
git -C build/minip2p checkout FETCH_HEAD
(cd build/minip2p && cargo +1.91.1 build --release --locked -p minip2p-blood-cabi)
export LIBRARY_PATH="$PWD/build/minip2p/target/release"
```

`LIBRARY_PATH` tells the linker where it is, so set it in every shell that builds. Then, still here:

```sh
blood pkg fetch
blood check
blood lint
blood build hakop2p.example.main -o build/hako-paired
blood test
```

To test a change to `core/` too, work in a copy of this folder, so that no path of your machine gets into the two files. From the main folder, with the change committed:

```sh
hako=$PWD work=$(mktemp -d)
cp -R hakop2p "$work" && cd "$work/hakop2p"
blood pkg add "file://$hako" --rev "$(git -C "$hako" rev-parse HEAD)" --path core --name hako --caps Clock,Fs,Process,Random
```

## Try it

`example/` is `hako-paired`, a small program that uses the package. It works on the same folder as `hako`, which still makes the folder, lists items, saves replies and removes devices. Nothing starts it for you.

On both devices, with `hako` from the same commit:

```sh
hako init --name desk                   # "box" on the other one
hako-paired setup --upgrade-folder      # older hako programs refuse the folder from then on
hako-paired card > desk.card
```

`setup` prints the device's ID and key. Exchange the cards any way you like, and the ID and key in a way that shows who is speaking, such as in person. Then each side pairs with what the other owner said:

```sh
hako-paired pair box.card --name box --id ID --key KEY --allow send,collect
```

If files or replies for that ID are already here, `pair` says how many and stops, because the device could get them once it is paired. Look at them with `hako`, and add `--held` with that number if it may have them.

On the box, and then on the desk:

```sh
hako-paired serve --listen /ip4/192.168.1.20/udp/4001/quic-v1
hako-paired send report.pdf --to box --at /ip4/192.168.1.20/udp/4001/quic-v1 --listen /ip4/192.168.1.10/udp/0/quic-v1
```

`hako back ID FILE` on the box saves a reply, and `hako-paired sync box --at … --listen …` on the desk collects it. `hako peer remove desk` ends a pairing.

It exits `0` when everything is settled, `3` when a later sync has to go on, and `1` for trouble.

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

That also gives you `hako` and `minip2p`, at the versions above, and the linker needs `LIBRARY_PATH` as above. `.Process` is there only because `hako` asks for it. Nothing here starts a program.

| Call | What it does |
|---|---|
| `make_key` | Makes this device's key in a new file that only its owner can read. Never replaces one |
| `flush_key` | Makes sure that a key from an earlier, interrupted try is on the disk |
| `identity_at` | What a device with that key proves about itself, for `hako.make_card` and `hako.pair` |
| `open_node`, `close_node` | Opens this device's end on one private address, and lets go of it. Tasks can share a node |
| `node_identity`, `node_route` | Who the node is, for `hako.save_paired`, and where others reach it |
| `check_route` | Whether an address can be passed to `sync_with`. Ask before `hako.save_paired`, or a mistyped one leaves a file that is sent later |
| `sync_with` | Contacts one paired device: delivers what is unsettled and collects replies |
| `serve_next` | Waits for one paired device to call and answers it with `hako.serve_peer` |

Provide `minip2p.Native` beside `std.sys.Host` in `main`. `example/src/main.blood` shows all of it.

- **Only paired devices, by key.** `sync_with` connects to the holder of the paired key or to nobody. A caller whose proved key is not paired is cut off without looking at what it said, also while the node is busy with another device. There is no way to enrol a device here, and `hako.serve` is never used.
- **The key is the device.** Whoever can read the file can pose as it. A key that is missing, damaged or open to others stops the node, and is never replaced. If it is lost, make a new one and pair again on both sides. Files and replies saved for the old key are not sent to the new one, so save them again.
- **One program for each key.** A node holds a lock on the key file, so a second one on this machine is refused. Do not copy the key to another machine: the lock cannot see that. A device that serves and sends has to do both in one program, from two tasks.
- **Lost contact is safe.** Sync again: a file is stored once, however often it was sent.
- **Each conversation has a stream of its own.** It starts only when the other side answers on it. One that is finished ended well, and one that is cut off is lost contact.
- **Callers are answered one at a time,** and a quiet one is dropped after 30 seconds. Until then it keeps the others waiting.
- **A caller that waits holds little.** Until it is answered, a call may hold no more than its greeting, and only so many may wait: 16 from one device, and 64 from all paired ones. The rest are cut off, and the caller has to sync again. Anyone on the network can still connect and be cut off, over and over, which costs some work, and MiniP2P itself takes in a little before this package sees it. So listen only on a network you trust that far.
- **Keep calling.** A node does its network work only inside these calls. One that is left alone for 30 seconds loses its connections, and the next call connects again.
