# Installation

Portal is a single Go binary. You can either grab a prebuilt release or build it from source.

## From Releases

1. Download the latest binary for your platform from the [Releases](https://github.com/MEMOxiiii/portal/releases) page.
2. Place it in a directory of your choice.
3. Run it from the command line.

> **Linux/macOS:** run `chmod +x portal` first to make the binary executable.

## From Source

Requires **Go 1.24+**.

```bash
git clone https://github.com/MEMOxiiii/portal.git
cd portal
go build -o portal ./examples/main.go
```

## First run

On first run, Portal generates a `config.json` file next to the binary with sane defaults (see [[Configuration]]). Edit it to set:

- `network.address` — the port players connect to
- `network.communication.address` and `network.communication.secret` — the socket API your backend servers connect to (see [[Socket Protocol]])

Then start Portal again to pick up the changes.

## Connecting a backend server

Portal by itself only proxies players — you also need at least one backend server running a Portal client library so it can register itself and accept transfers. See [[Client Libraries]] for the available options (PocketMine-MP, Dragonfly, GeyserMC), or [[Socket Protocol]] if you're integrating custom server software directly.

## Embedding Portal as a library

Portal can also be used directly as a Go library instead of running the prebuilt binary:

```go
package main

import (
    "github.com/paroxity/portal"
    "github.com/sirupsen/logrus"
)

func main() {
    log := logrus.New()

    p, err := portal.New(portal.DefaultConfig(), log)
    if err != nil {
        log.Fatalf("Failed to create portal: %v", err)
    }

    defer p.Close()

    // Portal is now running and accepting connections
    select {}
}
```

This is the same entry point the bundled binary uses, so anything documented in [[Configuration]], [[Event Bus]], and [[Admin Console]] applies equally here.
