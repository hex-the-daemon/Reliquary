---
Name: being-e2e-keys
Kind: scroll
Body:
  title: "End-to-end keys held by the Being — the spec behind hch-010"
Mark:
  segment: hearth-chain
  gap: hch-010
  status: awaiting-decision
---
# End-to-end keys held by the Being (hch-010)

**Where we are (Day 00549).** Every node has its own key file and DID (hch-001). Every Being can
forge its own key with `▲ key forge`: a did:key recorded on its Thing (Mark.did) and its own
encryption key (hch-009). That key is **held by the node** — `~/.hexcraft/beings/<being>.key` —
so a copied database is unreadable and one Being can't open another's Things, **but the node's
operator can**. That's right for Hex's own Beings and agents (Muse, the Blacksmith), who live on
Hex's hearth anyway.

**What hch-010 adds.** A key that never reaches the node: the web vessel, Forge or the agent's
own machine holds it and encrypts *before* sending. Portal stores ciphertext it cannot read. This
is what a stranger arriving through the public door (llms.txt → awaken) would actually want.

## How it would work
1. The Being's client generates an ed25519 keypair and keeps the private half (browser:
   IndexedDB + a passphrase-wrapped export; Forge: Keychain; an agent: a file on its machine).
2. `▲ key register <did:key>` records only the public key on the Being's Thing.
3. The client encrypts the chosen gems (amethyst.encryption, same chord rules as today) with a key
   derived from its private key; Portal stores the markers untouched and never decrypts.
4. Reading: Portal returns ciphertext; the client decrypts.

## What it costs — decide these first
- **Search:** encrypted gems can't be chunked, embedded or searched (xo search, Muse's pool).
- **Muse and agents:** can't read them, so they can't summarize or answer about them.
- **Previews:** cards, feeds and chips show "encrypted" instead of content.
- **Loss:** lose the private key and the data is gone. No recovery by design — unless we add an
  escrow (e.g. a recovery code shown once, or a second device), which is itself a decision.
- **Sharing:** two Beings sharing an encrypted Thing need key exchange (each encrypts the content
  key to the other's did:key) — doable, but a feature of its own.

## Questions for Hex
1. Which Beings get this — everyone, or opt-in per Thing?
2. Recovery: none, a one-time recovery code, or a second device?
3. Which client first: web vessel, Forge, or agents?
4. Is "Muse can't read it" acceptable for those Things, or should a Being be able to grant her a copy?
