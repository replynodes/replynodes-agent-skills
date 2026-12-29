# Release checklist

This branch prepares package version `v2.0.7` from `VERSION`.

## v2.0.7 release notes

- Web search, scrape, App Store, Google Play, Reddit, and YouTube routes now need
  an API key; every example sends one and the skills explain how to get it.
- Announces that the Brand and Logo endpoints need a key from 1 February 2027.
  The Markdown host stays keyless.
- Fixes the web search parameters: the query is `q`, not `text`.
- Documents that exhausted credits return `402 topup_required`, not `429`.

## v2.0.6 release notes

- Makes integration and target-market extraction evidence-token grounded and
  fail closed against generic category prose.

## v2.0.5 release notes

- Tightens typed-field quality and operational tool-call output requirements
  for real Agent Skills-compatible hosts.
- Adds the typed-field checks to the mandatory pre-return validation checklist.

## v2.0.4 release notes

- Makes the `company-research` Agent Skill emit the canonical Company Research V2 host-agent contract directly.
- Documents required schema fields, claim/evidence linkage, coverage limits, execution metadata, bounded page accounting, fail-closed extraction, and mandatory pre-return validation.

## v2.0.3 release notes

- Adds the agent-first `brandkitfetch` skill for the free, zero-auth
  `https://brand.replynodes.com/{domain}` endpoint.
- Keeps `brand-logo` focused on logo-only retrieval and links broader identity
  requests to `brandkitfetch`.
- Adds `brandkitfetch` to the skills.sh taxonomy and README install/discovery links.

## v2.0.2 release notes

- Documents the free, zero-auth brandkitfetch endpoint at
  `https://brand.replynodes.com` in the `brand-profile` skill.
- Adds a single-domain shortcut note to `brand-intelligence` that links to
  `brand-profile` for the full contract.
- Keeps the keyed MCP `brand_retrieve` path as the authenticated alternative.
- Lists the two no-key endpoints (`md.replynodes.com`, `brand.replynodes.com`)
  in the README so agents can find the zero-setup path.

## v2.0.1 release notes

- Adds the focused `url-to-markdown` OpenClaw skill.
- Documents the free read-only endpoint at `https://md.replynodes.com`.
- Links the canonical implementation repository at
  `https://github.com/replynodes/replynodes-markdown`.

## v2.0.0 release notes

- Replaces the old provider-specific publishing workflow with one ReplyNodes
  research umbrella skill.
- Routes agents across the live 51-tool production MCP surface.
- Adds progressive-disclosure capability and multi-source workflow references.
- Adds the skills.sh install command and official badge.
- Documents Bearer API-key storage and read-only public-data boundaries.

Before publishing a new version, a maintainer must:

1. Update `VERSION` to a SemVer value and update release notes.
2. Review `SKILL.md`, `README.md`, `PROVENANCE.md`, `LICENSE`, and `SECURITY.md`.
3. Run `bash scripts/validate-package.sh` and `bash tests/test-package.sh`.
4. Run the current Agent Skills validator against a directory named `replynodes`.
5. Confirm the live MCP `initialize` and `tools/list` contract before changing
   capability references.
6. Confirm the tree contains no credentials, provider tokens, generated archives,
   or unrelated files.
7. Commit and push the reviewed release, then create a matching annotated tag
   only after the branch is merged.

The skill has no runtime dependency manifest. If one is introduced, commit its
lockfile and require a successful high-severity vulnerability audit before
release.
