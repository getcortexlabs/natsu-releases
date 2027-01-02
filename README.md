<p align="center">
  <a href="https://natsu.getcortexlabs.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.webp">
      <img src=".github/assets/banner-light.webp" alt="Natsu. Many servers. One Space." width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <b>Object storage for your own servers, with an S3 API. Written in Rust.</b><br>
  Three servers keep your objects. Add more when you need space, and your application keeps the same endpoint, buckets and credentials.
</p>

<p align="center">
  <a href="https://github.com/getcortexlabs/natsu-releases/releases">Download</a> ·
  <a href="https://natsu.getcortexlabs.com/">Website</a> ·
  <a href="https://natsu.getcortexlabs.com/guide/">Documentation</a> ·
  <a href="https://natsu.getcortexlabs.com/pt-BR/guide/">Documentação</a>
</p>

> [!WARNING]
> Natsu is in beta. Use it with test data only. The disk format may still change, and physical power loss on real storage is not verified yet.

<p align="center">
  <a href="https://natsu.getcortexlabs.com/#try"><img src=".github/assets/demo.gif" alt="Simulation of a cluster with two fast servers and a cheap one far away. What is read often stays on the fast ones. Server 2 is turned off while requests go on, then comes back and gets what it missed. Server 4 joins and makes room for more copies." width="100%"></a>
</p>

<p align="center"><sub><a href="https://natsu.getcortexlabs.com/#try">Try the simulator</a>. Turn servers off, slow one down or add another.</sub></p>

## Try it

On Linux with AMD64 or ARM64, in an empty folder:

```sh
curl -fsSLO https://natsu.getcortexlabs.com/natsu.sh
sh natsu.sh demo
```

This downloads the current beta and checks its SHA-256. Then it starts a temporary server, writes an object, restarts and reads the object back. Nothing stays on your machine except `natsu.sh`.

To keep it, install the executable in `~/.local/bin`. The script never replaces one that is already there.

```sh
sh natsu.sh install
```

Then follow [your first object](https://natsu.getcortexlabs.com/guide/quick-start), [run three nodes](https://natsu.getcortexlabs.com/guide/cluster) or [move a bucket from Garage](https://natsu.getcortexlabs.com/guide/migrate).

## What it does

- **Keeps going without a server.** With one of three nodes off, you can still read, list, upload and delete.
- **Grows while it runs.** [Add a node](https://natsu.getcortexlabs.com/guide/scaling) and objects move to it until the disks are even. Nothing restarts.
- **Keeps data near its use.** What is read often stays [near your clients](https://natsu.getcortexlabs.com/guide/placement), and a far or cheap server keeps a copy of everything.
- **Checks what it reads.** Every 64 KiB block has a checksum. If a copy is damaged, another one is read and the bad one is repaired.
- **Copies without rewriting.** A copy of 1 MiB or more [shares the blocks of its source](https://natsu.getcortexlabs.com/guide/s3#shared-copies). On the three VPS below, a copy of 1 GiB took 1.16 s.
- **Speaks S3.** rclone, restic and the AWS SDKs work. See [the supported operations](https://natsu.getcortexlabs.com/guide/s3) and the [clients that were tested](https://natsu.getcortexlabs.com/guide/clients).

## Compared with Garage

We ran v0.1.0-beta.3 and Garage 2.6.0 on the same three VPS in New York, San Francisco and Amsterdam, each limited to 0.4 vCPU and 192 MiB.

| Median | Natsu | Garage |
| --- | ---: | ---: |
| Upload of 4 KiB | **132 ms** | 694 ms |
| Upload of 8 MiB | **510 ms** | 1,427 ms |
| Read of 4 KiB | **64 ms** | 181 ms |
| Read of 8 MiB | **183 ms** | 314 ms |
| Memory of the three servers, with 8 MiB uploads | **39.5 MiB** | 110 MiB |

Both were behind the same HTTPS proxy, and each figure is the median of three rounds on 1 January 2027. The two confirm a write in different ways. [Read the method and every result](https://natsu.getcortexlabs.com/guide/vps#latest).

## Check a download yourself

Each release has one archive per CPU and a `SHA256SUMS` file. There is no separate signature.

```sh
release=https://github.com/getcortexlabs/natsu-releases/releases/download/v0.1.0-beta.4
curl -fsSLO "$release/natsu-linux-amd64.tar.gz"
curl -fsSLO "$release/SHA256SUMS"
sha256sum --ignore-missing -c SHA256SUMS
```

Use `natsu-linux-arm64.tar.gz` on ARM64. Before you upgrade, read the notes of the release and [copy the whole data directory](https://natsu.getcortexlabs.com/guide/linux#upgrade).

## Not there yet

- A public container image.
- Listeners on the public internet, IAM policies and temporary credentials.
- Growing from one node to three. One node works on its own, and a cluster starts with three.
- A stable disk format. [What will be promised](https://natsu.getcortexlabs.com/guide/storage-upgrades#promise) begins with the first stable version.

## Help

Found a bug? [Open an issue](https://github.com/getcortexlabs/natsu-releases/issues/new/choose). For a security problem, [write to us in private](SECURITY.md).

## License

Natsu is under the [MIT license](LICENSE). The source code is not public yet.

Packages from v0.1.0-beta.4 on carry this license and the notices of the software inside the executable. The character art is not covered and belongs to its owners.

<p align="center"><br>Made by <a href="https://getcortexlabs.com/">Cortex Labs</a></p>
