# Helena Desktop — Licensing and Contribution Policy

> **Windows-first platform baseline (2026-12-06):** Helena Desktop 1.0 now targets Windows 11 x64 first. See PLATFORM_WINDOWS.md for the authoritative platform implementation baseline. It supersedes earlier CachyOS/Linux-first target assumptions and platform-specific implementation instructions in this document. Product capabilities and platform-neutral requirements remain in force. Linux is a possible later port, not a required dependency; WSL2 is optional and must never be required for core functionality. The separate Helena OS/CachyOS direction is deferred and has no approved base distribution.


**Version:** 1.0 planning baseline  
**Date:** 2026-12-06  
**Status:** Selected policy direction; final repository/dependency/asset audit required before release.

## 1. Project licence

| Material | Default licence/policy |
|---|---|
| Helena application source code | GPL-3.0-or-later |
| Project documentation | CC BY-SA 4.0 |
| Original visual/creative assets | CC BY-SA 4.0 only when the creator explicitly agrees and has full redistribution rights |
| Voice packs, model weights, datasets and phonemiser assets | Their own exact upstream licence; never assume the application licence applies |
| Third-party dependencies | Their upstream licence, recorded in the dependency inventory and SBOM |
| Plugins | Each plugin declares its own SPDX licence; compatibility and redistribution reviewed independently |
| User-created/private content | Remains the user's content; project licences do not apply |

Use SPDX identifiers exactly. The application source identifier is GPL-3.0-or-later, not GPL-3.0-only. Do not silently change a dependency or asset's upstream licence.

## 2. Why GPL-3.0-or-later

The project owner chose copyleft. GPL-3.0-or-later requires distributed derivatives of Helena's covered application code to remain under GPL-compatible terms and includes the GPLv3 patent and installation-information provisions where applicable. It is a better fit for a distributed desktop application than AGPL, whose additional network-use provisions are not needed for the current local desktop product.

The selected Qt 6.12 module direction is compatible in principle: Qt documents LGPLv3 modules as usable in applications under LGPLv3 or GPLv3, and its GPLv3-only modules can be used by a GPLv3 application. Keep the module set small and audit exact versions. Apache-2.0 is compatible with GPLv3 according to the Apache Software Foundation; MIT/BSD/ISC and other dependencies still require normal notices and exact licence verification.

Sources:
- SPDX GPL-3.0-or-later: https://spdx.org/licenses/GPL-3.0-or-later
- GNU GPL FAQ/compatibility: https://www.gnu.org/licenses/gpl-faq.html
- Apache License 2.0 and GPL compatibility: https://www.apache.org/licenses/GPL-compatibility
- Qt 6.12 licensing: https://doc.qt.io/qt-6.12/licensing.html

## 3. Qt-specific rules

- Prefer Qt modules available under LGPLv3 or GPLv3.
- Do not assume every Qt module has the same licence. Check the exact module/version and bundled third-party notices.
- Avoid GPLv2-only Qt components in the GPLv3 codebase unless an explicit compatible licensing route is documented.
- Do not use Qt commercial-licensed components or Marketplace-only components.
- If distributing Qt under LGPLv3, comply with Qt's LGPL obligations, including notices, source availability for the exact Qt libraries/modifications and a relinking mechanism where required by the chosen distribution method.
- Maintain the Qt module list and notices in THIRD_PARTY_LICENSES.md.

## 4. Dependency and asset intake

Every source dependency, runtime, model, dataset, voice pack, phonemiser, pronunciation dictionary, font, icon, image, 3D model, texture, animation, sound and other asset must have:
- Name, version/revision and immutable source URL or repository.
- Content hash where feasible.
- SPDX licence identifier or exact licence text if no SPDX identifier exists.
- Copyright holder/creator and attribution requirements.
- Source and provenance, including dataset/model lineage where relevant.
- Redistribution, modification and commercial-use restrictions.
- Required notices and patent/attribution obligations.
- Approval status and reviewer/date.

Unknown provenance, missing licence, incompatible terms or ambiguous redistribution rights means do not bundle or enable the asset in Stable releases. Model code licences do not automatically license model weights or training datasets.

## 5. Third-party code and notices

- Commit Cargo.lock and uv.lock; use locked/frozen dependency installation.
- Use cargo-deny for Rust licence/advisory/banned-source checks and pip-audit for Python vulnerability checks.
- Maintain an SBOM for every release and a generated THIRD_PARTY_LICENSES.md with exact notices.
- Use SPDX identifiers in source headers and REUSE-compatible metadata where practical.
- Preserve copyright, licence and NOTICE files when redistributing dependencies.
- Record Qt, Godot, ONNX Runtime, MediaPipe, sherpa-onnx, llama.cpp, model runtimes and every bundled component separately.
- Scanners are necessary but not sufficient; a human provenance review is required for models, datasets, voices and creative assets.

## 6. Contributor policy

- Contributors retain copyright; Helena does not require copyright assignment or a CLA.
- A pull request must include a contributor declaration that the submitter created the contribution or has the rights needed to submit it under the applicable project licence.
- Code contributions are accepted under GPL-3.0-or-later; documentation under CC BY-SA 4.0; creative assets require an explicit per-asset licence declaration.
- Do not require public signing of personal identity details or DCO sign-off as a default.
- Contributions copied from external projects require source, exact licence and attribution review before acceptance.
- Generated code/assets must include the tool/model and licence/provenance information required by the applicable source terms.

## 7. Plugin and marketplace policy

- A plugin must declare its own SPDX licence, publisher, source, version, dependency inventory and asset notices.
- Plugin licence compatibility is reviewed separately from core licence compatibility.
- Installation does not grant redistribution rights to the plugin's bundled dependencies or assets.
- Marketplace listings show licence, source, attribution, commercial restrictions and review status.
- Unlicensed or incompatible plugins are not distributed through the official registry.

## 8. Branding and creative rights

- Helena's broad astral aesthetic may be inspired by a private reference, but public releases use original or explicitly licensed character/voice/creative assets under D-051.
- Do not bundle game-extracted models, textures, animations, dialogue, music, logos or voice recordings; do not clone/closely imitate the original voice actor.
- Project name, logo and character branding are separate from copyright licences. Complete P7-13 brand/IP review before Stable 1.0.
- User data and user-generated content are not relicensed by the project.

## 9. Release acceptance

Stable 1.0 is blocked until:
- LICENSE contains GPL-3.0-or-later and documentation licence notices are clear.
- All direct/transitive dependencies pass licence review and appear in the SBOM/notice inventory.
- Qt module/version licence obligations are satisfied.
- Every bundled model, voice, dataset, phonemiser and creative asset has complete provenance and redistribution rights.
- Plugin licences are displayed and independently reviewed.
- Contributor declaration and PR templates are in place.
- No unknown, incompatible or unlicensed asset is included in the release.

## Windows distribution licensing

The source/documentation licensing policy remains unchanged. Windows release engineering must separately audit Qt modules, Godot export templates/runtime components, MSVC redistributable requirements, installer tooling, codecs, audio/video libraries, models and bundled assets. Use Qt's deployment tooling and include only redistributable components with their required notices. See PLATFORM_WINDOWS.md and maintain the SBOM/third-party notices.
