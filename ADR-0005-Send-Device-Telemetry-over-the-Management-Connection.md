# Send device telemetry over the management connection

- **Status:** proposed
- **Date:** 2026-12-11
- **Decision-makers:** Kerry Hatcher
- **Consulted:** None
- **Informed:** Zorva contributors

## Context and Problem Statement

Enrolled devices will send OpenTelemetry metrics and logs to the Zorva
server (see [RFC-0004](RFC-0004-Device-Telemetry-Metrics-and-Log-Search)).
The data must be encrypted, and the server must know the device that sent
each record. Which network path must the agent use to send the data?

## Decision Drivers

* The server must identify the device for each record. A device must not
  send data with the identity of a different device.
* Telemetry must operate on devices that do not use the mesh.
* A small administrator must not configure a new network path.
* Devices and the internet must not connect to the data store.
* The agent must keep data on disk when the server is not available.

## Considered Options

* Mutual TLS to the Zorva server, with the server as a proxy to the store
* `WireGuard` mesh, with the server as a mesh peer
* OTLP from devices to OpenObserve with no proxy

## Decision Outcome

Chosen option: "Mutual TLS to the Zorva server, with the server as a proxy
to the store", because it is the only option that meets all decision
drivers with no new network configuration.

### Consequences

* Good, because the server verifies the device certificate on each
  request at this time.
* Good, because the server sets the device identity on each record. The
  agent cannot change it.
* Good, because the store stays on a private network, and only the server
  has its credential.
* Good, because telemetry operates on devices with the mesh turned off.
* Bad, because telemetry and sync use the same server port. The server
  must limit the telemetry load, so that sync stays available.
* Bad, because the server decodes and encodes each batch. This uses more
  server CPU than a direct connection.

### Confirmation

* An integration test sends a batch with a device certificate for device
  A and a resource attribute for device B. The stored record must show
  device A.
* An integration test sends a batch without a client certificate. The
  server must reject it.
* A review of the Compose, Quadlet and Helm files confirms that the
  OpenObserve ports are not published.

## Pros and Cons of the Options

### Mutual TLS to the Zorva server, with the server as a proxy to the store

The agent sends OTLP/HTTP to `/api/v1/telemetry/metrics` and
`/api/v1/telemetry/logs` with its device certificate. The server
forwards the data to OpenObserve.

* Good, because it uses the existing device identity and TLS code.
* Good, because the server can apply policy, size limits and rate limits.
* Good, because no device has a store credential.
* Neutral, because the agent must speak OTLP/HTTP, not OTLP/gRPC.
* Bad, because the server is in the data path.

### `WireGuard` mesh, with the server as a mesh peer

The server gets an overlay IP address. The agent sends OTLP to that
address through the tunnel.

* Good, because all device traffic can use one tunnel.
* Bad, because the server container needs a `WireGuard` interface and the
  `NET_ADMIN` capability.
* Bad, because devices with the mesh turned off cannot send telemetry.
* Bad, because the server must map overlay addresses to device identity.
  The mesh key is not the device certificate.
* Bad, because the mesh work in [RFC-0003](RFC-0003-Private-Access-Mesh-MagicDNS-and-TLS)
  does not include a server peer.

### OTLP from devices to OpenObserve with no proxy

* Good, because it is the simplest data path.
* Bad, because each device must have an OpenObserve credential. In the
  open source edition, each credential has full access to all data.
* Bad, because the store must be reachable from all devices.
* Bad, because the device can set any identity on its records.

## More Information

* [RFC-0004: Device telemetry, metrics and log search](RFC-0004-Device-Telemetry-Metrics-and-Log-Search)
* [ADR-0006: Use OpenObserve as the telemetry store](ADR-0006-Use-OpenObserve-as-the-Telemetry-Store)
* [Research: device telemetry and OpenObserve](Research-Device-Telemetry-and-OpenObserve)
* [RFC-0003: Private access mesh](RFC-0003-Private-Access-Mesh-MagicDNS-and-TLS)
* The maintainer selected this option on 2026-12-11.
* Examine this decision again if the server becomes a mesh peer for other
  reasons.
