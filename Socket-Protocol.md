# Socket Protocol

Backend servers talk to Portal over a binary TCP protocol on `network.communication.address` (default `:19131`, see [[Configuration]]). This is what [[Client Libraries]] implement for you — read this page if you're integrating custom server software that doesn't have a library yet.

## Wire format

- **Frame:** 4-byte little-endian length prefix + payload
- **Packet header:** 2-byte little-endian packet ID
- **Strings:** varuint32 length prefix + UTF-8 bytes
- **UUIDs:** 16 bytes (big-endian)
- **Integers:** little-endian

A server must send `AuthRequest` with the configured `network.communication.secret` before any other packet is accepted.

## Packet types

| ID | Packet | Direction | Description |
|:---|:---|:---|:---|
| `0x00` | AuthRequest | Server → Proxy | Authenticate with secret |
| `0x01` | AuthResponse | Proxy → Server | Authentication result |
| `0x02` | RegisterServer | Server → Proxy | Register server name + address |
| `0x03` | TransferRequest | Server → Proxy | Request player transfer |
| `0x04` | TransferResponse | Proxy → Server | Transfer result |
| `0x05` | PlayerInfoRequest | Server → Proxy | Query player XUID/IP |
| `0x06` | PlayerInfoResponse | Proxy → Server | Player info result |
| `0x07` | ServerListRequest | Server → Proxy | Request all servers |
| `0x08` | ServerListResponse | Proxy → Server | List of servers + counts |
| `0x09` | FindPlayerRequest | Server → Proxy | Find player on network |
| `0x0A` | FindPlayerResponse | Proxy → Server | Player location result |
| `0x0B` | UpdatePlayerLatency | Proxy → Server | Player latency update |
| `0x0C` | SetServerDraining | Server → Proxy | Mark/unmark the server as draining for load balancing |

## Server groups and weight

`RegisterServer` also carries `Group` (string) and `Weight` (uint32, `0` treated as `1`) fields.

- Servers registering with the same group name are treated as a pool by a `GroupedLoadBalancer` (see `routing.default_group` / `routing.fallback_groups` in [[Configuration]]).
- Within a pool, both `SplitLoadBalancer` and `GroupedLoadBalancer` balance new players in proportion to `Weight` — a server with twice the weight of another gets roughly twice the players before being considered equally loaded.
- Leaving `Weight` at its default keeps a plain even split, so weighting is opt-in whether you run one server or a large fleet of mixed-capacity machines.

## Draining and health

A draining server (set via `SetServerDraining`, or the [[Admin Console]]'s `drain` command) is skipped by both load balancers when picking a server for a newly joining player — players already connected to it are unaffected. This is the standard way to take a server out of rotation ahead of a restart.

The same skip logic applies to a server currently failing health checks (see `health_check.*` in [[Configuration]]) — it's automatically pulled out of, and later back into, load balancing without any action from the backend.

## Clustering and FindPlayerRequest

`FindPlayerResponse` also carries a `Proxy` field, populated when `cluster.enabled` is set (see [[Clustering]]) and the player was found on a *different* proxy instance via the shared Redis backend rather than this proxy's local session store.

Clustering only answers "is this player online, and where" across proxies — it does **not** implement proxy-to-proxy transfer routing. A backend server still needs its own way to act on a remote result (e.g. relaying a message rather than attempting to transfer the player directly).
