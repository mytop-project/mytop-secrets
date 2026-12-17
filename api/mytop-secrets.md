# mytop-secrets API (draft 0.1.0)

Language-neutral contract for the secret and token store. No code lives here yet (the repo is a skeleton); the first code
arrives in the change that deletes an OniiDroid copy ("replace in place"). Written 2026-12-17 from OniiDroid `develop`
(read, not compiled) and the plugin API catalogue (`oniidroid` `docs/plugin-api.md`, group G1).

## 1. Rules

1. **Sealed at rest, always.** A value is never written in clear text, never logged, never in a backup (plugin API G1,
   H4: vault entries are excluded from backup and re-asked on restore).
2. **Namespaces.** Every secret belongs to a namespace: `app` (the program's own keys), `plugin:<id>` (one per plugin),
   `environment:<id>` (one per environment). A caller can open only its own namespace; the broker, not this library,
   decides who the caller is.
3. **Plain failures.** A missing key reads as `null`, not an error. An unavailable backend is `unsupported(reason)`
   with a sentence a person can read, never a silent in-memory fallback.
4. **Limits.** Key: 1 to 128 of `[A-Za-z0-9._-]`. Value: up to 16 KiB. Up to 256 keys per namespace. (These are the
   plugin vault's limits today; they are the contract so every backend matches.)
5. **Host keys.** Keys starting with the host prefix are written and read only by the host side and never listed to a
   plugin (today `PluginVault.putHost` and `HOST_PREFIX`).
6. **Async, cancellable.** Unlocking a keyring can ask the person; no call blocks a UI thread.
7. **Compartment honesty.** A secret store belongs to one scope (host, session, one environment). A backend never
   answers for a scope it cannot see, and secrets never cross a compartment boundary by default.

## 2. Operations

- `open(namespace) -> Vault` or `unsupported(reason)`.
- `Vault.get(key) -> string?`, `put(key, value)`, `delete(key) -> bool`, `keys() -> string[]` (sorted, host keys hidden),
  `clear()` (namespace removed and its backend key dropped; called on uninstall).
- `Vault.snapshot(keys) -> map` for settings export; export never includes values unless the person confirmed it.
- `migrateFrom(oldStore, keys)`: one-time move of legacy plaintext or older-cipher values, then the old entries are
  removed (today `CredentialVault.migrateFrom`).
- `capabilities() -> {backend, hardwareBacked, needsUnlock, perNamespaceKey}`.
- Event `locked` / `unlocked` (level-triggered, rule 8 of mytop-system).

## 3. Backends

| Platform | Backend | Notes |
| --- | --- | --- |
| Android | Android Keystore AES-GCM key per namespace, ciphertext in app private storage (`noBackupFilesDir`) | Today: `KeystoreSecretCipher`, `CredentialVault`, `PluginVault`. |
| Linux desktop | Secret Service (`org.freedesktop.secrets`; KWallet and GNOME Keyring both provide it) via libsecret | Per-namespace collection or attribute set. Locked until the session keyring unlocks. |
| Linux, no session keyring (service, container) | Kernel keyring, or file sealed by a key held in the TPM or the host | Reported as a weaker `capabilities()`, never silent. |
| Windows, macOS | DPAPI, Keychain | Only where the programs run there. |

## 4. What moves first

`CredentialVault` (cipher interface, `StringStore`, `migrateFrom`) and the key/value limits from `PluginVault`, platform-free,
with their tests. The Android Keystore cipher stays a marked Android module. The credential key names in `CredentialStore`
(IGDB, SteamGridDB, Real-Debrid and so on) are application data and stay in the program, not here.

## 5. Plugin API alignment

Exposed to plugins only as plugin API group G1 (`vault.put/get/delete/keys`, permission `vault.own`), through the broker.
No second path. OAuth tokens (G2) are stored here by the host, never handed to the plugin.

## 6. Not verified

File names and limits are from OniiDroid `develop` on 2026-12-17, not compiled. Secret Service behavior on Lavender
(KWallet as provider, unlock at login) is from knowledge of the standard, not run.
