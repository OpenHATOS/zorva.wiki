# RFC-0011: iPadOS Management

- **Status:** draft
- **Date:** 2026-12-21
- **Authors:** Zorva contributors
- **Reviewers:** Not yet assigned
- **PRD:** None
- **Target milestones:** None
- **Tracking issues:** [Zorva #126](https://github.com/OpenHATOS/zorva/issues/126)
- **Related ADRs:** [ADR-0008](ADR-0008-Use-an-In-Process-Apple-MDM-Adapter-for-iPadOS) (proposed)
- **Background research:** [Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity), [RFC-0003](RFC-0003-Private-Access-Mesh-MagicDNS-and-TLS), [RFC-0008](RFC-0008-Tenant-Isolation-and-Authorization), [Plan: Windows clients](Plan-Windows-Clients)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

This RFC proposes iPad support in Zorva. iPadOS does not allow a
background agent to enforce device policy, so Zorva cannot use the agent
model that it uses on Fedora and Windows. Instead, the server manages
iPads through the Apple MDM protocol. A new platform adapter in
`zorva-server` handles enrolment, check-in, commands and status. The
first phase supports personal iPads that enrol through User Enrollment.
Later phases add a DNS filtering profile, supervised company-owned iPads
through Automated Device Enrollment, and an optional on-device app.

## 2. Motivation

Families and small offices use iPads for school, work and home. Zorva
covers Fedora and Windows computers today. An administrator who uses
Zorva cannot see or set policy on an iPad that belongs to the same group.

A person can set DNS filtering on an iPad by hand, with a configuration
profile from a DNS provider. That setting has three limits. The
administrator cannot see it. The device user can remove it at any time.
The administrator cannot change it from one place for several devices.

The [Windows plan](Plan-Windows-Clients) chose a service model and
deferred a second enrolment protocol. The same choice does not work for
iPadOS. The Apple MDM protocol is the only supported way to manage an
iPad, so this RFC makes that protocol part of the server.

Typical cases are:

- **UC1 (family):** A parent enrols a personal iPad and sees its status in
  the console.
- **UC2 (family or office):** An administrator applies one DNS filtering
  policy to several iPads.
- **UC3 (small office):** An administrator enrols company-owned iPads that
  Apple Business Manager assigns to the organization.

## 3. Goals and non-goals

### Goals

- Enrol personal and supervised iPads on a self-hosted Zorva server.
- Show each iPad, its enrolment type, its OS version, its last check-in
  and its installed profiles.
- Send a DNS filtering profile that the administrator sets and changes
  from the console.
- Make every profile that Zorva installs visible in the device Settings
  app.

### Non-goals

- An on-device agent in phases 1 to 3.
- Zorva checks from the Linux and Windows baselines on iPadOS. Phase 1
  reports only the inventory that the Apple protocol returns.
- Management of macOS, Android or other platforms. Each needs its own
  RFC.
- HTTPS URL or path filtering. That needs an on-device Network Extension
  app (see section 14).
- Purchase and distribution of apps through Apple Business Manager.
- A hosted-only service. The self-hosted server must support every iPad
  feature.

## 4. Requirements

The requirements use EARS patterns and BCP 14 keywords. Each identifier
stays fixed after review.

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0011-R1 | The server SHALL manage iPads through a platform adapter that uses the Apple MDM protocol and does not share the agent protocol of the Linux and Windows clients. | UC1, UC2 |
| RFC-0011-R2 | When an administrator creates an iPad enrolment, the server SHALL issue an enrolment profile that names the tenant and the enrolment type. | UC1 |
| RFC-0011-R3 | When an iPad enrols through User Enrollment, the server SHALL create a device record with platform `ios`, the enrolment type and the time of enrolment. | UC1 |
| RFC-0011-R4 | While an iPad is enrolled, the console SHALL show the enrolment type, the OS version, the time of the last check-in and the installed profiles. | UC1 |
| RFC-0011-R5 | The server SHALL store the push certificate and the MDM identity key encrypted at rest and SHALL allow only authorized administrators to use them. | Security |
| RFC-0011-R6 | If the push certificate expires within 30 days, the console SHALL show a warning to every administrator of the tenant. | UC1 |
| RFC-0011-R7 | When an administrator assigns a DNS filtering policy to an iPad, the server SHALL send a DNS settings profile that names only the resolver set by the administrator. | UC2 |
| RFC-0011-R8 | The server SHALL NOT install a profile on an iPad unless the device Settings app shows that profile to the device user. | Transparency |
| RFC-0011-R9 | If the MDM protocol reports that the device user removed the enrolment, the server SHALL mark the device as unenrolled and SHALL show that status to administrators. | Transparency |
| RFC-0011-R10 | The server SHALL request only the device data that the enrolment type allows, and SHALL list each requested data item in the administrator guide. | Transparency, data minimization |
| RFC-0011-R11 | The console SHALL state which Zorva checks do not apply to iPadOS. | Transparency |
| RFC-0011-R12 | When an enrolled iPad checks in, the server SHALL return the policy version that the iPad has installed. | UC2 |
| RFC-0011-R13 | Where Automated Device Enrollment is configured, the server SHALL accept supervised enrolment only from devices that Apple Business Manager assigns to the administrator's organization. | UC3 |
| RFC-0011-R14 | The iPad support SHALL NOT add a dependency from client crates to server crates. | License boundary |

## 5. Guide-level explanation

### Enrol a personal iPad

1. In the console, the administrator opens **Devices > Add iPad** and
   chooses **Personal (User Enrollment)**.
2. The console shows a link and a QR code. The link is valid for one
   enrolment and expires after 24 hours.
3. The device user opens the link in Safari and follows the prompts.
   The exact steps follow Apple's current enrolment flow. The
   administrator guide shows them with screenshots.
4. The iPad appears in the console with the status **Enrolled
   (personal)**.

### Apply DNS filtering

1. The administrator opens an iPad and chooses **Policy > DNS filter**.
2. The administrator enters the resolver address. Zorva offers presets
   for common providers.
3. The console shows the profile name and the resolver address. The
   device Settings app shows the same profile name.

### Example messages

- `Push certificate expires in 12 days. Renew it in the Apple Push
  Certificates portal before the date shown.`
- `This iPad is enrolled for personal use. Zorva cannot read its
  installed apps. The DNS profile is visible in Settings.`

## 6. Reference-level explanation

### Components

- **`zorva-apple-mdm` (new server crate):** check-in handling, command
  queue, enrolment profile builder, APNs client and device record
  mapping. The crate sits in `server/crates/`, under AGPL-3.0-only.
- **`zorva-server`:** routes for enrolment and check-in, and the tenant
  checks from RFC-0008.
- **Web console:** iPad list, iPad detail page, policy editor and expiry
  warnings.
- **Documentation:** administrator guide in `web/`, with setup steps for
  the push certificate and the enrolment flow.

### Data model

The device record gains these fields:

- platform: `ios` (already present in the `SyncPlatformSchema` enum at
  `server/crates/zorva-server/src/api_schema.rs`, which now has no
  implementation)
- enrolment type: `user-enrollment` or `automated-device-enrollment`
- MDM identity: the certificate serial number and the topic
- push token, with the time of the last token update
- time of the last check-in and the OS version
- applied profile identifiers and the policy version

### Protocol

The adapter handles the Apple MDM check-in messages (Authenticate,
TokenUpdate and CheckOut) and the command messages that Zorva sends
(DeviceInformation, InstallProfile, RemoveProfile and ProfileList). The
server sends a push notification through APNs when a command is queued.
The device connects to the server and returns the command result.

The adapter uses Apple's current message names and fields. The
implementation checks each name against Apple's documentation before
release.

### Enrolment and identity

The enrolment profile holds the server address and a short-lived
enrolment token. The device identity certificate comes from the tenant's
internal CA, through SCEP or another method from the PKI decision in
[Cryptography, PKI and Device Identity](Cryptography-PKI-and-Device-Identity).
Unresolved question 3 in section 13 covers the choice.

### Policy delivery

A DNS policy is a record in the tenant. The server builds a DNS settings
profile from that record and sends it with InstallProfile. A change to
the record creates a new policy version. The server sends the new
profile when the iPad checks in and when APNs wakes it.

### Offline behavior

After a profile is installed, the device keeps it when the server is not
reachable. The device cannot send a report while it is offline. The
server records the last check-in time, so the console shows a stale
device. This does not match the queued-report model of the Linux and
Windows clients. Section 7 states the difference.

### Limits of personal enrolment

User Enrollment gives the administrator less control than supervised
enrolment. The server works within those limits. It does not try to work
around them.

## 7. Mission alignment

- **Client without a server:** iPadOS has no Zorva client. The installed
  profile keeps the last policy when the server cannot be reached, but
  enrolment itself needs the server. The administrator guide states this
  limit.
- **Self-hosting:** The administrator supplies the Apple account, the
  push certificate and the APNs connection. Apple operates APNs. The
  server does not depend on any Zorva-hosted service. Unresolved
  question 2 covers whether a self-hosted server can get a push
  certificate without a Zorva vendor certificate.
- **Transparency to the device user:** Every profile appears in the
  Settings app (R8). Personal enrolment shows the managed status on the
  device. The server does not collect data that the enrolment type does
  not allow (R10). The console states which checks do not apply (R11).
- **License zone:** `zorva-apple-mdm` is server code under AGPL-3.0-only.
  Any future iOS app is client code under MIT OR Apache-2.0 and must not
  depend on server code. Each new dependency is checked against its zone
  before it is added.
- **Small administrators first:** The console walks through the push
  certificate step. DNS presets remove the need to know the resolver
  address. Personal enrolment needs no Apple management knowledge.

## 8. Security and privacy

### Threats

- **Stolen push certificate or MDM identity key:** An attacker could send
  commands to enrolled devices. R5 requires encryption at rest and
  restricted access. The key rotates when an administrator renews the
  push certificate.
- **Reused enrolment link:** An attacker could enrol a device into the
  wrong tenant. Each enrolment token is single-use, bound to one tenant
  and expires after 24 hours.
- **Malicious DNS profile:** A profile that names an attacker resolver
  could redirect traffic. R7 limits each profile to the resolver that the
  administrator sets, and the console shows that resolver.
- **Hidden profile:** A profile that the device user cannot see would
  break transparency. R8 forbids it.

### Trust boundaries

Apple operates APNs and the MDM trust chain. The device talks to the
Zorva server over TLS. The server talks to APNs over TLS. Zorva does not
hold Apple's keys.

### Data

The server keeps the fields in section 6 and only those fields. It uses
them to show status and to send commands. It does not keep browsing
data. The DNS resolver chosen by the administrator may keep query logs.
The console states whether the chosen resolver keeps logs, and it
shows that a personal device user can ask for this information. Zorva
adds no per-device query logging in phase 2.

## 9. Testing

- **Unit tests:** check-in parser, command queue, enrolment token rules
  and profile builder.
- **Integration tests:** server tests that replay recorded check-in
  messages, with the expected responses and stored records.
- **Device tests:** physical iPads on the current and previous major
  iPadOS versions. Test both personal enrolment and supervised enrolment.
  The iOS simulator cannot test MDM enrolment.
- **Requirement checks:** each requirement in section 4 has one test or
  one manual check. The release checklist lists the checks.

## 10. Drawbacks

- The server gets a second device-management protocol. The Windows plan
  deferred such a protocol for that reason.
- The design depends on Apple accounts, an annual push certificate
  renewal and Apple's protocol. Apple can change any of them.
- Personal enrolment limits what Zorva can enforce.
- The scope is large for a small team.

## 11. Rationale and alternatives

- **Apple MDM adapter in the server (proposed):** It is the only supported
  way to manage an iPad. It keeps the self-hosted model. It needs the most
  work.
- **Manual DNS profile from a provider:** No Zorva work is needed, and the
  documentation can describe it now. It gives no status view and no
  central control.
- **Existing open-source Apple MDM server as a companion:** It reduces the
  protocol work. It adds a second system to run and a second license to
  review, and it limits the console integration. Evaluate it in an ADR
  before the phase 1 build.
- **Commercial MDM, such as Jamf or Intune:** It gives full control, but
  it conflicts with the self-hosted-first principle.
- **Do nothing:** iPads stay outside Zorva. The documentation states this
  limit.

## 12. Prior art

- Apple's device management documentation describes the MDM protocol,
  User Enrollment, Automated Device Enrollment and the DNS settings
  payload. It is at <https://developer.apple.com/documentation/devicemanagement>.
- MicroMDM is an open-source MDM server for Apple devices.
- Fleet is an open-source device management product with Apple MDM
  support.

## 13. Unresolved questions

Spike results for questions 1 to 3 are recorded in [Zorva #154](https://github.com/OpenHATOS/zorva/issues/154).

1. **DNS settings payload and User Enrollment (confirmed):** Apple
   documentation states that User Enrollment does not allow the
   `com.apple.dnsSettings.managed` payload (`Allowed in User Enrollment:
   N/A`). User Enrollment also requires a Managed Apple Account from
   Apple Business Manager or Apple School Manager, which families cannot
   get. The DNS settings payload works on profile-based Device Enrollment
   and Automated Device Enrollment. `ProhibitDisablement` requires a
   supervised device. Under User Enrollment, `DeviceInformation` returns
   only privacy-scoped fields (`OSVersion`, `BuildVersion`, `ModelName`,
   `Model`, `DeviceName`) and omits hardware IDs such as `UDID` and
   `SerialNumber`. ADR-0008 ([Zorva #127](https://github.com/OpenHATOS/zorva/issues/127))
   must decide whether personal iPads use profile-based Device Enrollment
   to support DNS filtering (UC1 and UC2).
2. **Self-hosted APNs push certificate (confirmed, mission conflict to
   decide in ADR-0008):** Apple's Push Certificates Portal rejects a raw
   self-signed CSR for MDM. The portal requires a CSR signed by an Apple
   MDM Vendor Certificate. Self-hosted servers use one of three paths: an
   organization's own Apple MDM Vendor Certificate, the free community
   signer `mdmcert.download`, or a free Zorva vendor CSR signer. In all
   three paths, the self-hosted server keeps its private key and connects
   directly to APNs. Push certificates expire every 365 days, and renewal
   must use the same Apple Account or the topic changes and breaks
   enrolment. Because Apple requires a vendor-signed CSR, ADR-0008 must
   evaluate this constraint against `docs/MISSION.md` principle 2.
3. **Device identity certificate method (confirmed):** Apple recommends
   ACME (`com.apple.security.acme`, with Managed Device Attestation on
   iPadOS 16+) as the modern replacement for SCEP
   (`com.apple.security.scep`). Apple also supports PKCS#12
   (`com.apple.security.pkcs12`). Zorva's internal tenant CA can back
   SCEP or ACME with no external CA dependency. ADR-0008 selects between
   ACME and SCEP for phase 1.
4. **On-device filtering app (open for phase 4):** Does the project build
   an on-device app for HTTPS filtering? This decision belongs in phase 4
   ([Zorva #136](https://github.com/OpenHATOS/zorva/issues/136)) and needs
   its own ADR.

## 14. Future possibilities

- An on-device Network Extension app for URL and path filtering, with
  distribution through TestFlight or the App Store.
- Shared protocol code for macOS, which uses the same MDM protocol.
- App distribution through Apple Business Manager.
- Android management, in a separate RFC.

## 15. Implementation plan

| Phase | Scope | Tracking issues |
|-------|-------|-----------------|
| 1 | Architecture decision, push certificate setup, personal enrolment, device status | [Zorva #126](https://github.com/OpenHATOS/zorva/issues/126), phase 1 issues |
| 2 | DNS filtering profile, console policy editor, administrator guide | [Zorva #126](https://github.com/OpenHATOS/zorva/issues/126), phase 2 issues |
| 3 | Supervised enrolment through Automated Device Enrollment, device test matrix | [Zorva #126](https://github.com/OpenHATOS/zorva/issues/126), phase 3 issues |
| 4 | Decision on the on-device app | [Zorva #126](https://github.com/OpenHATOS/zorva/issues/126), phase 4 issue |

Each phase ends with a release decision. The release decision follows the
Windows pilot model: a pilot prerelease, a list of tested devices and iPadOS
versions, and stop rules.
