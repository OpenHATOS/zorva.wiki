# RFC-0003: Private Access Mesh, MagicDNS, and TLS

- **Status:** draft
- **Date:** 2026-12-09
- **Authors:** OpenHATOS maintainers
- **Reviewers:** Pending
- **PRD:** None
- **Target milestones:** [Original MDM mesh milestone](https://github.com/OpenHATOS/mdm/milestone/6)
- **Tracking issues:** [Original mesh issues](https://github.com/OpenHATOS/mdm/issues?q=is%3Aissue+milestone%3A%22F45+Phase+6%3A+Private+Access+Mesh%2C+MagicDNS+%26+TLS%22)
- **Background research:** [Cryptography, PKI, and device identity](Cryptography-PKI-and-Device-Identity)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

Previously [OpenHATOS/mdm RFC-0001](https://github.com/OpenHATOS/mdm/wiki/RFC-0001-Private-Access-Mesh-MagicDNS-TLS).

## 1. Summary

The Zorva agent connects enrolled devices through WireGuard.
The server gives each device a signed mesh map based on access grants and check results.
MagicDNS gives private names to allowed resources.
An optional relay carries WireGuard packets when the devices cannot connect directly.

## 2. Motivation

Small teams need private access to internal services.
A common device identity and check catalog let an administrator use one policy for access and compliance.

## 3. Goals and non-goals

### Goals

- Give private access to an internal service when a grant allows it.
- Support direct and relayed connections on Fedora.
- Give allowed resources private DNS names and internal HTTPS certificates.
- Remove access when a grant ends or its posture conditions fail.

### Non-goals

- Public internet access to private services.
- A requirement for a hosted relay or public certificate authority.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0003-R1 | When a device requests a mesh map, the server SHALL verify its enrolled device certificate. | RFC-0001-R9 |
| RFC-0003-R2 | When the agent receives a mesh map, the agent SHALL verify its signature before it applies the map. | Mission principle 5 |
| RFC-0003-R3 | When a grant no longer applies, the agent SHALL remove the access and DNS records that depend on that grant. | Migration phase 6 |
| RFC-0003-R4 | When the relay receives a packet for delivery, the relay SHALL verify the device relay ticket before it accepts the packet. | Migration phase 6 |
| RFC-0003-R5 | When a mesh service requests an internal certificate, the server SHALL restrict certificate names to authorized mesh names. | Migration phase 6 |

## 5. Guide-level explanation

Enable the mesh on the participating devices.
Register a mesh resource and give the intended devices access to it.
Use the mesh name to reach the service.
Use the internal mesh CA to verify the service certificate.
For setup commands, see the [administrator guide](https://openhatos.github.io/zorva/admin/overview/).

## 6. Reference-level explanation

The server keeps mesh nodes, resources, and grants in PostgreSQL.
The enrolled agent validates signed maps and reconciles WireGuard peers and access rules.
The unified DNS stub answers allowed mesh names after it checks protection block rules.
The relay checks short-lived tickets and forwards encrypted WireGuard packets.
The server issues internal certificates for approved names.
The agent CLI can request a certificate and show its expiry date.
Automatic ACME issuance and renewal remain open.
The agent keeps mesh grant rules and protection rules in `inet zorva`. Each update replaces its own chains in one transaction.

## 7. Mission alignment

- **Client without a server.** Local checks and endpoint protection remain available on a standalone device.
- **Self-hosting.** The operator can run the API, mesh CA, and relay.
- **Transparency to the device user.** Local agent status and administrator console status show the managed connection.
- **License zone.** Agent and shared mesh types use MIT OR Apache-2.0. The server and relay use AGPL-3.0-only.

## 8. Security and privacy

The server uses device certificates to verify requests for maps and relay tickets.
The relay receives encrypted packets and needs limited mailbox state to deliver them.
The server keeps node identity, access grants, and check results to make access decisions.
The agent must continue to protect local data during a connection failure.

## 9. Testing

- The PostgreSQL test covers concurrent node registration and access based on check results.
- The Fedora two-VM test covers direct WireGuard, MagicDNS, internal HTTPS, and grant revocation.
- The same test checks CLI certificate issue and status.
- The test blocks direct WireGuard UDP and verifies private HTTPS through the packaged relay.
- Add a certificate renewal test when automatic renewal is available.

## 10. Drawbacks

A self-hosted relay needs an address that devices can reach.
An internal CA requires trust on clients that access an HTTPS service.

## 11. Rationale and alternatives

Reuse the enrolled device identity and current check results for access decisions.
Separate VPN and compliance products can provide these functions but need a separate policy integration.

## 12. Prior art

The original MDM RFC compares managed private network products and self-hosted WireGuard control planes.
The Zorva design keeps the operator in control of the signing keys, relay, and policy.

## 13. Unresolved questions

- Which certificate renewal workflow should the agent and server support?
- How should the operator distribute the mesh CA to clients that use internal HTTPS?

## 14. Future possibilities

Optional public ACME with DNS validation can support services with public domain names.
It needs a separate assessment of DNS provider access and certificate renewal.

## 15. Implementation plan

1. Keep the Fedora regression tests for direct, relayed, and revoked access.
2. Keep the Fedora test for mesh and protection rule updates in the shared table.
3. Complete certificate lifecycle tests for issuance, renewal, and expiry.
4. Update the administrator guide after the supported workflow changes.
