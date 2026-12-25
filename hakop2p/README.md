# Hako over MiniP2P

`hakop2p` lets a program send Hako files over [MiniP2P](https://github.com/deepso7/minip2p), where each device proves its key to the other. It is optional: the `hako` library, `hako` and `hakod` do not use it.

**Experimental: for trying out on one machine, not for real use.** The pinned [binding](https://github.com/deepso7/minip2p-blood) 0.17.0 sets these limits:

- **Loopback only.** A node listens on `127.0.0.1`, and this package refuses to dial anything else.
- **Keys do not last.** Every node gets a new key, which cannot be saved. Once a node is closed, its pairings and address are of no use, and both sides have to pair and enrol again.
- **Linux on x86-64 only,** with glibc. There is no Mac version. The binding includes a prebuilt native library, which runs with your program's privileges.
- **The protocol is called `/echo/1`** on the wire, because the binding cannot choose another name.

The binding is tested with Blood 0.0.22. This package builds and passes its tests with 0.0.20, like the rest of Hako.

## Use it

There is no release yet, so name a commit. Blood also wants your approval for the two packages behind this one, and for the native code, so first add this to your `package.blood`:

```blood
    ffi: Ffi {}
    grants: [
        Grant { via: ["hakop2p", "hako"], caps: [.Clock, .Fs, .Process, .Random] }
        Grant { via: ["hakop2p", "minip2p"], allow_ffi: true }
    ]
```

```sh
blood pkg add https://github.com/deepso7/hako.git --rev COMMIT --path hakop2p --name hakop2p --allow-ffi --caps Clock,Fs,Net,Process,Random
```

That also gives you `hako` and `minip2p`, at the versions this package was tested with. Provide `minip2p.Native` beside `std.sys.Host` in `main`. `.Process` is there only because `hako` asks for it. Nothing here starts a program.

| Call | What it does |
|---|---|
| `open_node`, `close_node` | Opens this device's end, with a new key, and lets go of it. Tasks can share a node |
| `node_identity` | What the node proves about itself, for `hako.make_card` and `hako.pair` |
| `node_address` | Where another program on this machine reaches the node. A card does not hold it, so hand it over as well |
| `place_of` | Where to enrol a device. Refuses an address whose key is not the one its owner confirmed |
| `Dialed` | The `hako.Transport` to provide for `probe_over`, `deliver_over` and `sync_all_over` |
| `serve_next` | Waits for one paired device to call and answers it with `hako.serve_peer` |

Both folders have to be upgraded and paired first, as the main [README](../README.md#letting-paired-devices-in) describes. Then one side calls `serve_next` in a loop, and the other enrols it and syncs. A node can do both at once, from two tasks. `src/node_tests.blood` shows all of it.

## What it does

- **A caller is who its key says, with the pinned 0.17.0.** The handshake proves both keys. `serve_next` asks MiniP2P which of the keys you name is at the other end, and gives that one to `serve_peer`. Nothing a caller says about itself counts, and `hako.serve` is never used. This rests on how that version finds a connection by its key, so check `caller_of` again before moving to another.
- **A stranger gets no answer,** and what it says is not looked at.
- **Lost contact is safe.** Sync again: a file is stored once, however often it was sent.
- **Removing a device does not stop a sync that this side already started.** `hako.remove_peer` cuts off a device that is calling here, even in the middle of a file. A `deliver_over` or `sync_all_over` that is running can still send to it, and only the next one leaves it out.
- **A quiet caller is dropped** after 30 seconds. Callers are answered one at a time, so it keeps the others waiting that long.
- **Keep calling.** A node does its network work only inside these calls. One that is left alone for 30 seconds loses its connections, and the next call connects again.

## Develop it

It is a project of its own, outside the main workspace, so that building `hako` never fetches the native library.

```sh
cd hakop2p
blood check
blood lint
blood test
```
