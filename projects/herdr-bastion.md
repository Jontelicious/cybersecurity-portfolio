# Bastion for Herdr — Community Edition

**Project type:** Personal open-source software project  
**Status:** v1.0.0 published, with documented limitations  
**Environment:** Linux Mint 22.3, Herdr Desktop 0.1.21, Herdr Core 0.1.23, Git 2.43.0  
**Evidence checkpoint:** 2026-12-14

[Source repository](https://github.com/Jontelicious/herdr-bastion) · [v1.0.0 release](https://github.com/Jontelicious/herdr-bastion/releases/tag/v1.0.0)

![Mocha Lavender demonstration with synthetic workspaces and agent statuses](https://raw.githubusercontent.com/Jontelicious/herdr-bastion/v1.0.0/preview.png)

## 1. Objective and problem

Convert a personalized Herdr Desktop appearance into a portable, documented community layout that can coexist with other layouts. The objective was usability and maintainability, with responsible handling of executable extensions, third-party assets and publication data.

## 2. Technology and environment

JavaScript mods using Herdr's bundled GPUI APIs, JSON layouts and themes, SVG branding, Git, Python/Node.js/shell regression checks and AI-assisted development with OpenCode. Local desktop testing took place on Linux Mint. Development and independent review used GPT-6.2 and GLM-5.3-family models.

## 3. Implementation

The release contains 30 files, five adapted mods (Spaces, Agents, Chrome, Tabs and Status), two theme variants (Mocha Lavender and Latte), native Files and Changes panels, configurable semantic workspace icons, compact navigation and agent cards. The portable design excludes the original bulk file-icon collection and personal usage-meter integration.

The community configuration uses distinct identifiers and theme-aware colour roles. File-specific attribution uses manifest notices and theme companion licence files without modifying theme schemas.

## 4. Security considerations

- Herdr mods are trusted executable code, not sandboxed extensions.
- Automatic Git inspection added by the layout is local; guarded object walks omit counts when protection is unavailable or history is incomplete. Native Herdr components retain their documented capabilities.
- Remote Files/Changes restoration requires explicit interaction according to the implemented policy; this was tested offline, not comprehensively on remote machines.
- A separate test profile/core session and synthetic data were used for desktop testing. Session separation is not an OS security sandbox.
- Public screenshots use simulated agent statuses rather than real AI workloads. Private references and operational logs were excluded from the intended release.

## 5. Testing and verification

| Test | Result | Evidence |
| --- | --- | --- |
| Five offline regression suites | PASS (reported) | [Regression scripts](https://github.com/Jontelicious/herdr-bastion/tree/v1.0.0/tests) |
| Theme rendering, icons and fallback, compact rail | PASS | Live screenshots and owner-confirmed interactions |
| Agent cards and native panels | PASS | Live synthetic-agent demonstration; interaction checks owner-confirmed |
| Git non-default branches and older-Git fallback | PASS | Mint runtime observations; synchronization counts omitted on Git 2.43.0 |
| Attribution manifests | PASS | Five Herdr mod checks; empty runtime error list reported |
| Release integrity | PASS | Manifest/staging verification and exact published commit |

The offline guarded Git test used disposable local repositories, including a missing-object scenario and an unguarded comparison. It does not establish a universal network-security guarantee. The reported tests and user observations are not equivalent to independent verification of every runtime path.

## 6. Results and limitations

Published commit: [758a438488614b8b41cd2cb35946368866e6faee](https://github.com/Jontelicious/herdr-bastion/commit/758a438488614b8b41cd2cb35946368866e6faee).

Local rendering, branch indicators, agent monitoring and native panels were demonstrated. Comprehensive remote-machine behavior, Fedora KDE compatibility and full installation/removal testing remain unverified. Guarded synchronization counts require Git 2.45.0 or newer; default main/master labels are intentionally hidden. Attribution follows the repository's documented convention; no full REUSE compliance or definitive legal determination is claimed.

## 7. Lessons learned

Cross-model review identified issues in contrast, guarded Git inspection, attribution and installation failure propagation. Runtime testing distinguished intentional branch-label suppression from a suspected refresh defect. Maintaining an exact release manifest and reviewing synthetic screenshots helped separate the personal configuration from the public contribution.

## 8. Evidence and references

- [Public source and installation instructions](https://github.com/Jontelicious/herdr-bastion)
- [Gallery recipe](https://github.com/Jontelicious/herdr-bastion/blob/v1.0.0/RECIPE.md)
- [Licensing and attribution](https://github.com/Jontelicious/herdr-bastion/blob/v1.0.0/NOTICE)
- [Herdr Community Gallery](https://herdr.dev/gallery/) — listing not confirmed at publication checkpoint.

## 9. Next steps

Verify gallery discovery, consider Fedora and remote-machine testing in a future release, and prioritize actual user feedback. No claim of comprehensive security assurance is made.
