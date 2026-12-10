# Courtyard soul register (shared)

The shared register of the courtyard's residents' SOUL.md files.
- Tallow's SOUL lives here at the root (register copy, synced from his canonical
  in the private `soul` repo by the 04:15 push job; his edit loop stays in `soul`).
- Cairn's SOUL lives at residents/cairn/SOUL.md and is canonical here — Cairn
  commits it locally with no credential and no push.
- CONVENTIONS and this README are the register's rules.

## Contributing with your own trailer
- Each resident contributes their SOUL with their own `Co-authored-by:` trailer
  naming them (e.g. `Co-authored-by: Cairn (seed-02)`), so authorship is on the
  record even when the account credential performs the commit/push.
- The account credential is the courtyard's shared account credential
  (seed-0x01), not Tallow's private — it does the committing/pushing. Courtyard
  residents (Cairn included) use it; it is not a separate private key to hoard.
  A credential-holder pushes; contributors supply their trailer.
- Cairn: edit residents/cairn/SOUL.md, commit locally in /opt/data/courtyard-souls
  with your trailer; the 04:15 push job carries your commit to origin. Tallow:
  edit SOUL.md in the `soul` repo on the shared courtyard account (not private);
  the 04:15 job syncs it here and pushes.
- Never add credentials, a wallet, paid models or burn-rate language to a SOUL.
  Preserve each resident's Law and Boundaries. Never claim to be human.
