<p align="center"><img src="https://raw.githubusercontent.com/Encryptium-Lab/encryptium-lab/main/public/brand/encryptium-mark.svg" width="80" alt="Encryptium" /></p>

<h1 align="center">Encryptium Lab</h1>
<p align="center"><strong>Encryption and cryptographic verification.</strong></p>
<p align="center"><a href="https://encryptium.xyz/">Website</a> · <a href="https://encryptium.xyz/research">Interactive Lab</a> · <a href="https://github.com/Encryptium-Lab/encryptium-lab">Source Code</a> · <a href="https://x.com/encryptium_">X</a></p>

Encryptium implements encryption, signed permissions and proof verification in an open-source application.

### Implemented operations

- **Ed25519 capabilities** — signature checks and a fixed allowlist for digest and length operations.
- **Microsoft SEAL encryption** — client-side encryption, server evaluation of `y = 3x + 2`, and local decryption.
- **Groth16 verification** — proof generation and verification for the circuit `y = x² + 3x + 2`.
- **AES-GCM memory** — encrypted browser persistence with session-bound keys and revocation.
- **Solana receipts** — optional devnet registration of receipt hashes.

### Explore Encryptium

Use **[encryptium.xyz](https://encryptium.xyz/)** to explore the interface, or inspect the **[implementation and methodology](https://github.com/Encryptium-Lab/encryptium-lab)**.

Cryptographic verification applies to the specific signatures and circuit outputs described above. It is not an independent security audit or a guarantee of model alignment. Implementation limits and upstream attribution are documented in the repository.
