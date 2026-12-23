# Burrow

A small container tool in Go, written to learn what Docker does inside.

![What Burrow puts around an ordinary process](docs/images/layers.svg)

A container is an ordinary Linux process wearing a costume. Burrow sews that costume piece by piece, in about 1,300 lines.

## What it does

- Downloads real images from Docker Hub, without Docker.
- Gives the process its own name, process list, files and network.
- Limits memory and processor time.
- Blocks dangerous system calls and removes special rights.
- Shows running containers in a live view: `burrow inspect`.

## Try it

You need Linux, or WSL2 on Windows, and Go 1.25.

```bash
git clone https://github.com/rajmodi262/burrow.git
cd burrow
make build
sudo ./burrow run --image alpine --mem 64m --net /bin/sh
```

Inside, `hostname` prints `burrow`. Type `exit` to leave.

## How a container starts

```mermaid
flowchart LR
  I["Docker Hub image"] --> O["Layered file system"]
  O --> N["New namespaces"] --> G["Memory and CPU limits"] --> W["Network"] --> S["Block risky system calls"] --> P["Your command"]
```

## Limits

- **For learning only.** Do not run untrusted code or untrusted images in it: unpacking follows links inside an image, so a bad image could write outside its folder.
- Only one container with `--net` at a time.
- It does not check image signatures or digests.
- It cannot open ports to the outside.
- The automatic tests cover reading and formatting. The isolation itself was checked by hand.

Diagrams, all commands and demos: [full guide](docs/FULL_GUIDE.md). It was inspired by runc, crun and the talks of Liz Rice. Licence: [MIT](LICENSE)
