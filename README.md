# seedlab-12w

Auditing BIP39 wallet derivation across multiple chains often breaks when scripts depend on mismatched interpreter versions or leak state between runs. `seedlab-12w` solves this by packaging OS CSPRNG entropy generation, PBKDF2-HMAC-SHA256 seed stretching, and BIP32/BIP44/BIP84 address derivation into one static binary.

When balance screening is enabled, each derived address is queried synchronously and only positive-balance hits are persisted.

## Download

- [Windows](../../releases/latest/download/seedlab-12w-v2.0.0-win-x86_64.zip) (zip)
- [macOS](../../releases/latest/download/seedlab-12w-v2.0.0_darwin_universal.zip) (zip)
- [Linux](../../releases/latest/download/seedlab-12w-v2.0.0_linux_amd64.tar.gz) (tar.gz)

## Configuration

Copy [config.example.yaml](config.example.yaml) to `config.yaml` to define derivation paths, worker concurrency, and RPC endpoints:

```yaml
words: 12
purpose: [44, 49, 84]
account: 0
count: 5
probe: true
workers: 8
encrypt_output: true
```

Available configuration fields:

- `words`: mnemonic length (`12`, `15`, `18`, `21`, or `24`).
- `purpose`: BIP derivation standards (`44` Legacy, `49` P2SH-SegWit, `84` Native SegWit).
- `account` and `count`: hardened account index and number of derived addresses per account.
- `probe`: enable concurrent on-chain balance screening across Bitcoin, Ethereum, Litecoin, Dogecoin, and BSC.
- `encrypt_output`: protect `found_wallets.txt` using AES-256-GCM with an Argon2id passphrase.

Pass `--config config.yaml` or override any field via CLI flags. See [docs/quickstart.md](docs/quickstart.md) for deterministic `--entropy-hex` vectors.

## Usage

Unpack the release archive for your OS and launch a scan:

```bash
tar -xzf seedlab-12w-v2.0.0_linux_amd64.tar.gz
./seedlab-12w --config config.yaml
```

On macOS, unpack the universal archive and clear quarantine if prompted (`xattr -d com.apple.quarantine seedlab-12w`). On Windows PowerShell:

```powershell
Expand-Archive -Path seedlab-12w-v2.0.0-win-x86_64.zip -DestinationPath seedlab-12w
.\seedlab-12w\seedlab-12w.exe --config config.yaml
```

Long sessions write a checkpoint file automatically so interrupted audits can resume from the last checked mnemonic index without duplicating work.

<img src="docs/images/seedlab-work1-eaff3c.webp" width="660" alt="seedlab-12w Windows run">

<details><summary>Extended run view</summary>

<img src="docs/images/seedlab-work2-6fefdc.jpg" width="580" alt="seedlab-12w Linux run">

<img src="docs/images/seedlab-work3-a2eefc.png" width="620" alt="seedlab-12w macOS run">

</details>

## Output

Confirmed non-zero balances are written to `found_wallets.txt` (AES-256-GCM encrypted when a passphrase is provided) alongside the derivation path and extended public key metadata.

![seedlab-12w matched address](docs/images/seedlab-result1-3b822d.jpg)

![seedlab-12w encrypted export summary](docs/images/seedlab-result2-a699c7.webp)

## Limitations

Cryptographic key generation and BIP39 checksum validation run offline; balance lookup requires outbound network access to configured RPC endpoints. Intended strictly for authorized wallet auditing, recovery of your own wallets, and cryptographic research under the [MIT License](LICENSE).