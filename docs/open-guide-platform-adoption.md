# OpenGuidePlatform adoption

## Current installation: stable OGP v2.2.2

The coordinated updater selects published stable OGP `v2.2.2`, source `e9c41e08a8536f7374877e89c58a799ddaf8855f`, with platform ring `production`. Its full Linux release pipeline passed before adoption. Site delivery environments remain independent of the platform ring. Preview OGP requires explicit, exact, expiring operator approval for temporary testing; production rejects previews. See the task PR for consumer build and hosted verification evidence.

## Historical attribution adoption: v2.2.0-Preview.1

On 2026-11-27 the coordinated Update workflow selected OGP `v2.2.0-Preview.1`, source `e3a623c0926095eb14968075b43f364103c61cc6`, with platform ring `preview`. The installation record, native Hugo dependency and both workflow callers select that release. Site delivery destinations and publication exclusions are unchanged; the platform ring does not determine the site deployment ring.

All 13 attribution files moved byte-for-byte from `site/data/contributions/` to each guide's `site/content/<guide>/data/` directory. Guide records use `contributors.yml`; translation teams use `translators.<language>.yml`. All 45 resolved edition/language credit selections match the pre-update baseline, and all 35 PDF hashes are unchanged. See [the maintained file layout](maintainer.md#contributor-attribution).

Full local preview and production builds passed with no ERROR lines, validating 323 and 242 output files respectively. Prepare evidence is in `.processing/attribution-preview/prepare` and `.processing/attribution-production/prepare`. Browser inspection confirmed the bespoke homepage's author bylines, both guides' contributor listings, and Persian contributor/translation-team credits. Independent read-only review found no actionable findings. These are technical adoption checks, not production-promotion approval or a claim of exhaustive editorial review.

`gh actions-lock --no-narrow` and `gh actions-lock --verify` succeeded. The tool covers the setup/stale workflows' action dependencies; reusable main/close workflow calls remain outside its lockfile coverage. Their version references were updated by coordinated Update while preserving triggers, inputs and secrets.

Existing caveats remain: The Kanban Guide's French translation has no translator record; the preview-versus-stable module warning and existing Hugo warnings remain; and the installation's independent-agent-controls adoption blocker is still recorded. This change does not invent translator identities, change content, regenerate PDFs or configure contributor machines.

## Earlier adoption record

The following sections retain historical decisions and evidence; the current installation above supersedes their version and file-location descriptions.

Status (2026-09-27): `.OpenGuidePlatform/installation.json` records stable OGP `v1.1.2`, from source `7c3f0af967191104478df2198be42558fbf6aaff`. User settings retain the `v1` version family and now select the `production` platform ring. Both workflow callers select `@v1`, and the native Hugo dependency is `v1.1.2`. The platform ring is independent of the site's deployment ring.

Local preview and production builds passed with zero ERROR lines and artifact validation passed (310 and 233 files respectively). Both recorded the same OGP version and source identity in `platform-context.json`. All 35 supplied PDF hashes and the production language-exclusion configuration are unchanged. [Hosted stages through Verify](https://github.com/KanbanGuides/KanbanGuides/actions/runs/36334270611) passed at consumer revision `4edbd5bc0bb92dad763b4f323d725217d461c863`. These are adoption-candidate checks, not proof of a production site deployment or exhaustive visual review.

## Execution checklist

- [x] Create the adoption branch from current KanbanGuides main.
- [x] Confirm the platform release, both package assets, manifest and matching native Hugo module tag are available and verified.
- [x] Record the exact selected release and the existing site's dependency and publication baseline.
- [x] Infer wrapper, guide, edition, language and route requirements from Hugo sources; remove the maintained policy file.
- [x] Install stable OGP `v1.1.2` through the coordinated Update workflow, preserving the `v1` family and selecting the production platform ring.
- [x] Adopt thin build.ps1 and shared workflow callers, including PR cleanup, while preserving consumer-owned integrations.
- [x] Adopt distributed skills and agent instructions; distinguish repository guidance from independently enforced controls.
- [x] Build and validate the PR canary and production locally using the installed build.ps1.
- [ ] Repeat the complete manual preview matrix after future platform upgrades. Earlier UX browser evidence covers both guides, Persian/Japanese and responsive navigation; hosted Verify passed at `26ea108`. Current artifact acceptance checks cover localized guide/PDF links and search anchors. The duplicated legacy Spanish PDF paths remain intentionally preserved as recorded below; this is not an unresolved missing-download finding.
- [x] Prove Minionese is excluded from production pages, indexes and downloads: production validation and homepage acceptance passed for `.processing/reviews-production`; no Minionese route or PDF is present.
- [x] Obtain maintainer acceptance: adoption was accepted in PR #112; Martin approved the UX preview and requested merge on 2026-09-16.

## Boundaries

Preserve guide content, supplied PDFs, the bespoke wrapper and deliberately structured multilingual behavior. Keep changes minimal and record any justified bug fixes or accepted output differences. Existing shared download and translation-directory aliases support legacy behavior only; do not expand them to new languages.

Hugo internal refactoring follows verified adoption across all three guide sites. This PR does not authorize platform promotion, production deployment, GitHub administrative changes or managed contributor-machine configuration. Independent agent enforcement and the trusted deployment boundary remain explicit later work.

## Historical adoption evidence

These records describe earlier checkpoints; the installation record and current status above describe the latest adoption candidate.

- The `v1.1.1-Preview.5` installation replaced `v1.0.0`; hosted stages through Verify passed at `8140a54` (PR #116).
- Earlier `v1.0.0` adoption: the floating `v1` selection resolved build runtime `v1.0.1` for the review-correction preview and production artifacts. Local canary and production validation passed; hosted stages through Verify passed at `ed7b29d` and the merged-main UX revision `26ea108`. Martin authorized merging with the disclosed malformed copy-link defect tracked for an upstream OGP fix.
- Historical installed release: `v0.5.3-Preview.6`; its manifest and native Hugo module identity were recorded in the installation record at that checkpoint.
- Prior native dependency: `github.com/nkdAgility/HugoGuides/module v0.8.4`. Site baseline: `b59056a594d70b860595befd46b2f8c36a88d506`; pre-adoption preview/production outputs retained locally under `.processing/adoption/baseline-*`.
- Candidate platform: `e5b7810`, PR #38. Preview passed with 306 files; production passed with 229 files. Six preview anchors cover both guides in Japanese, Persian and Minionese; four remain eligible in production. These are functional browser checks with external resources blocked, not CSS-complete visual approval.
- Minionese enablement returns blocker `PERMANENT_LANGUAGE_ENABLED`; the locally built production artifact contains no Minionese pages or PDFs. All existing source PDFs remain byte-identical.
- Historical Preview.6 validation: canary Prepare/Build/Validate passed with 341 files; production passed with 230 files. Evidence is retained under `.processing/adoption-preview6-*`.

## Reconciled findings and decisions

- Duplicate i18n IDs: remove earlier declarations, retaining Hugo's effective last values.
- Spanish wrapper links: use the existing lowercase public URL prefix; do not rename language configuration or source suffixes.
- Polish July 2020 alias: remove the erroneous duplicate from the December edition, preserving its July owner.
- Missing author placeholder: publish the existing missing-user image at the path expected by the module.
- Attribution URL: restore `/history/kanban-guide-2025/` as an alias to the May 2025 edition, without rewriting the attribution text.
- Spanish PDFs: preserve their existing duplicated public path segments and source bytes. Correcting those URLs is deferred to an explicit compatibility decision; artifact validation verifies their current locations.
- Preview keeps the existing `es-419` exclusion; production also keeps `min`, `pl`, `de` and `nl` exclusions. Legacy download aliases are frozen to existing declarations only.
- PR hosting uses the shared cleanup contract's numeric environment (the PR number), rather than the old `canary-<number>` name. The old environment may need retirement after adoption; no production deployment is enabled.
- The site-customized workflow caller remains reviewable; a future platform update must reconcile its managed-file conflict rather than overwrite hosting choices.

## Historical acceptance checklist (before PR #112 merged)

The statements below describe that earlier checkpoint, not the current merge status. Current evidence and maintainer acceptance are recorded at the top of this document.

- Verify the hosted adoption run and its deployed PR preview using the released platform.
- Four legacy publishing scripts are retired in favor of distributed operations. The existing cover template and PDF recipe requirements are retained in maintainer documentation. No PDFs were regenerated; future generated replacements require explicit policy and visual acceptance.
- Managed instructions, resolver and thin launcher are updated. Support configuration lives under `.OpenGuidePlatform`; no authored policy inventory remains.
- Verify the exact deployed PR, full styling, routes and downloads before requesting maintainer acceptance. No adoption merge or production promotion has occurred.

- Spanish Latin America latest link: retain the stable latest URL and declare its alias at the end of the May 2025 edition front matter; do not hard-code the edition in wrapper links.

- Preview.6 alias enforcement found the missing canonical French latest alias; it was added after existing metadata while preserving the localized French alias.
- Hosted Preview.5 passed every stage through Verify. A browser check with external CSS allowed returned HTTP 200 for the home page, both Japanese guides, both Persian guides, Minionese and the Spanish Latin America latest redirect. Persian rendered RTL with CSS. Screenshots and request evidence are under .processing/preview5-styled-review; this is not maintainer visual acceptance.

## Historical deployed comparison

At commit c5d244b, all hosted stages through Verify passed. The live comparison covered 13 routes per site at desktop size with CSS enabled and 22 matching PDF downloads, all byte-identical. English, Japanese and Persian guide text matched apart from canary/version controls. Preview repairs the French and Spanish Latin America latest aliases. Homepage contributor names and additional canary language entries are visible differences. The existing Japanese title/button overlap is present on both sites. This sampled comparison is not exhaustive mobile or every-route acceptance.

At that historical comparison checkpoint, live production served Minionese from v1.2.18: removal commit cb991c4 had been deployed to preview as 1.2.19-preview.2, not production. The recorded follow-up was to confirm removal after a separately authorized production release. Local comparison artifacts are under .processing/live-site-comparison; this is not a current live-production observation.

## Historical PR 112 validation repair (2026-09-15)

The release workflow and native Hugo dependency now select v0.5.4-Preview.2 together. This addresses the Prepare failure caused by resolving a newer platform with the older native module. The requested stable v0.5.4 package was downloaded, but its official updater rejects stable adoption; that upgrade remains blocked.

The Spanish Open Guide page explicitly names its supplied PDF resource so Hugo's `pdf/*` lookup includes it. This preserves the PDF bytes and existing URL (including its duplicated bundle segment), and restores the page download link and translation index entry.

Verified with the root entry point:

```powershell
./build.ps1 -Target canary -PullRequestNumber 112 -BaseUrl https://red-pond-0d8225910-112.centralus.2.azurestaticapps.net/ -OutputPath .processing/pr112-pdf-fixed-canary
./build.ps1 -Target production -OutputPath .processing/pr112-pdf-fixed-production
```

Both full builds and artifact validation passed. The Spanish download index and page link resolve to a PDF with the source SHA256; production has no Minionese directory. Existing contributor-template DEBUG messages and unsupported `isset` page-property warnings remain; no ERROR lines were emitted. These local checks do not establish hosted deployment success.

`gh actions-lock --no-narrow` generated the lockfile; `gh actions-lock --verify` passed. This tool version covers setup and stale workflows, but does not include the reusable main/close workflow calls in its lockfile. The bespoke main workflow's existing mismatch with its managed-file hash remains; future automatic updates may require reconciling that ownership.
