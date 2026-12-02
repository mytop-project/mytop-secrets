# mytop-secrets: interface sketch

Status: sketch for review (mytop-project/tracker#960 step 1.7, task 7). No code yet. Names are proposals.

## What droidtop does today (Android implementations, at develop c469d67b8)

| Where | What | Backend |
|---|---|---|
| `net-core` `KeystoreSecretCipher` (implements `SecretCipher`: `encrypt`, `decrypt`) | Seals a byte array under a keystore alias | Android Keystore, AES |
| `net-core` `GitHubTokenStore` | The GitHub token: `get`, `store`, `clear`, `login`, behind a `GitHubCredentialStore` interface | `SecretCipher` over app preferences |
| `plugin-host` `PluginVault` | Per-plugin secrets: `put/get/delete/keys/clear` by `(pluginId, key)`, plus host-owned keys (`putHost`, `getHost`) the plugin cannot read | `SecretCipher` over a file |
| `input-keyboard` `ClipboardVault` | `seal` / `open` of clipboard history blobs, versioned frame (`VERSION`, iv, body) | Android Keystore |
| `stores` `EaCrypto`, `plugin-host` `MegaCrypto`, `runtime-windows` `Crypto` | Protocol crypto for specific services, not secret storage | none: stay in their modules |

Pythia keeps its own secrets code (#960 task 1.7.7 names it); its inventory is for that session to add.

## Proposed contract

```
interface SecretCipher { seal(plain: ByteArray): ByteArray; open(sealed: ByteArray): ByteArray? }   // existing shape
interface SecretStore {                                // one namespace, string values
    get(namespace, key): String?
    put(namespace, key, value)
    delete(namespace, key): Boolean
    keys(namespace): List<String>
    clear(namespace)
}
interface SecretBackend { id; available(): Availability; cipher(alias): SecretCipher; store(): SecretStore }
```

- `PluginVault` becomes a policy layer over `SecretStore` (key grammar, the host-key prefix, per-plugin namespaces); the policy stays in the plugin host.
- `GitHubTokenStore` becomes a `SecretStore` consumer; its login lookup stays in `mytop-http`.
- Sealed blobs keep the versioned frame (`ClipboardVault.frame`) so existing data opens unchanged. Parity test for the first move: open a blob written by the old class.
- No secret in logs, no plaintext fallback: a backend that cannot protect returns `Availability.Unavailable(reason)` and the caller decides.
- Android Keystore adapter is a separate marked module (`mytop-secrets-android`); the core is plain JVM.

## Linux backends (Plasma 6.8.4 upstream, read-only at `mytop-plasma/upstream`)

| Backend | Source to read | Notes |
|---|---|---|
| Secret Service (libsecret / org.freedesktop.secrets) | not in Plasma; KWallet 6 serves it in a Plasma session | Default on desktop sessions, including mobile Linux |
| KWallet directly | kwalletd (KDE Frameworks, not among the imported upstreams) | Only if the Secret Service bridge is off |
| kwallet-pam | `kwallet-pam/README.txt`, `pam_kwallet.c`, `plasma-kwallet-pam.service.in` | Unlocks the wallet at login with the login password (hashed with a salt, passed over a socket to kwalletd). The library never touches the password: it only needs to detect "wallet open" and fail closed otherwise |
| ksshaskpass | `ksshaskpass/src/main.cpp`, `prompt.cpp` | A client of the wallet for ssh passphrases; shows the prompt contract (`SSH_ASKPASS`) that a remote-storage SFTP key prompt can reuse |
| File backend | none | Encrypted file under the user's data dir with a key from the TPM or a prompt; only for sessions with no wallet (headless agent) |

Open questions for the owner: whether a headless droidtop-agent may store secrets without a wallet; which backend wins when both Secret Service and KWallet answer.
