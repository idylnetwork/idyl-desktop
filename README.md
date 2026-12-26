# IDYL Desktop (public beta)

Installers for IDYL Desktop, the app for IDYL, a private AI network. Download from
[Releases](https://github.com/idylnetwork/idyl-desktop/releases/latest) or from
[idylnetwork.com/download.html](https://idylnetwork.com/download.html), which also has install steps.

This is a beta. The installers are not yet signed by Apple or Microsoft. A new account starts at $0,
and you top it up yourself with crypto, in the app or on the website.

## What IDYL verifies

IDYL Desktop does not take our word for anything. Before it sends a single message, it checks:

1. **The gateway runs in sealed hardware.** The IDYL gateway runs inside a hardware-isolated confidential computing
   enclave. The app asks for the enclave's hardware attestation and checks it against the chip vendor's root of trust.
   Not even the operator of the machine can read what runs inside.
2. **It runs exactly the code we published.** The attestation contains a measurement of the software in the enclave.
   The app accepts it only if that measurement is on a release list signed by the IDYL release key. The key is hybrid,
   Ed25519 plus ML-DSA-65 (post-quantum), and both signatures must be valid. The gateway source is public in
   [idylnetwork/idyl-gateway](https://github.com/idylnetwork/idyl-gateway), and its images rebuild byte for byte
   (see its VERIFY.md).
3. **The connection ends inside the enclave.** The gateway's TLS key is created inside the enclave and bound to its
   attestation, so nobody in between can stand in for it. The connection uses hybrid post-quantum key exchange.
4. **Models run in attested environments too.** The gateway sends requests only to model hosts whose own attestation
   matches measurements on a signed list. If a host changes its software, it is refused until the new measurement is
   reviewed and signed.
5. **Every answer comes with evidence.** In the app, "Verified" means the checks above passed for that answer, and
   "Evidence" shows the details.
6. **Updates are signed.** The app installs an update only if its checksum file is signed by the same release key,
   names that exact version, is newer than the installed app and lists that exact file. A compromised download server
   cannot push an old, altered or unsigned build.

## Check a download yourself

Each release has `SHA256SUMS` and its two signatures (`SHA256SUMS.sig`, Ed25519; `SHA256SUMS.ml-dsa-65.sig`,
ML-DSA-65). Compare your file with `sha256sum -c SHA256SUMS --ignore-missing` (macOS: `shasum -a 256 -c`).

## Not yet

- Installers signed by Apple and Microsoft.
- One-click updates on macOS (the app links to the download page there).
