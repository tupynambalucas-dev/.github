# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Features

* **workflows:** add reusable Discord notifications for releases and root changelogs (@tupynambalucas) ([#65](https://github.com/tupynambalucas-dev/.github/pull/65)) ([0f3d346](https://github.com/tupynambalucas-dev/.github/commit/0f3d346c3fb7c4e69cc5ae42945772a4a5af8bf8))
* **workflows:** add reusable release-please and release-cliff workflows and templates (@tupynambalucas) ([#63](https://github.com/tupynambalucas-dev/.github/pull/63)) ([544280d](https://github.com/tupynambalucas-dev/.github/commit/544280d3b671645be28db4455cca6ffda1e2bd17))
* **governance:** add release.yml, starter workflow templates, and lefthook.yml (@tupynambalucas) ([#56](https://github.com/tupynambalucas-dev/.github/pull/56)) ([dba5f0c](https://github.com/tupynambalucas-dev/.github/commit/dba5f0c860e0222f64e32f05c9d987b31f0a13b5))
* **identity:** modularize github app architectural plan suite (@tupynambalucas) ([#28](https://github.com/tupynambalucas-dev/.github/pull/28)) ([3cec27a](https://github.com/tupynambalucas-dev/.github/commit/3cec27ac6e41dfc87e7d084a48e37b9fa5d3c195))
* **governance:** add workstation bootstrap and readiness verification scripts (@tupynambalucas) ([#16](https://github.com/tupynambalucas-dev/.github/pull/16)) ([5302e5d](https://github.com/tupynambalucas-dev/.github/commit/5302e5dfac08ff50bb179f8a2ea9dc14e334492f))


### Bug Fixes

* **workflows:** align release-please and git-cliff with upstream docs (@tupynambalucas) ([#69](https://github.com/tupynambalucas-dev/.github/pull/69)) ([639589b](https://github.com/tupynambalucas-dev/.github/commit/639589b83f992713bb0d1dedea8876e715a7761c))
* **release-please:** guard release-notes branch cleanup on pending PRs (@tupynambalucas) ([#68](https://github.com/tupynambalucas-dev/.github/pull/68)) ([9fa0fef](https://github.com/tupynambalucas-dev/.github/commit/9fa0fef45bffc2ec572c481d6e379f34f349e7b7))
* **changelog:** align git-cliff template with docusaurus pr link standard (@tupynambalucas) ([#60](https://github.com/tupynambalucas-dev/.github/pull/60)) ([b781966](https://github.com/tupynambalucas-dev/.github/commit/b781966343b76dc8985430c312ce42a53d3024b7))
* **ignore:** remove trailing wildcard from .ignore and .rgignore (@tupynambalucas) ([#55](https://github.com/tupynambalucas-dev/.github/pull/55)) ([38b5b96](https://github.com/tupynambalucas-dev/.github/commit/38b5b960f1ea0f189e26d8f6428cc669c8f5e2a6))
* **plans:** update developer-tools profile permission to read and write (@tupynambalucas) ([#37](https://github.com/tupynambalucas-dev/.github/pull/37)) ([c877fcb](https://github.com/tupynambalucas-dev/.github/commit/c877fcbafa5b31b827a8b01228d342831e084567))
* **vscode:** enable deep workspace search indexing without ignore file restrictions (@tupynambalucas) ([#14](https://github.com/tupynambalucas-dev/.github/pull/14)) ([a34a164](https://github.com/tupynambalucas-dev/.github/commit/a34a1648e5d70f9c882d3566de51fc7454940e70))
* **plans:** align corporate project slugs with tupynambalucas-dev organization prefix (@tupynambalucas) ([fb1afe0](https://github.com/tupynambalucas-dev/.github/commit/fb1afe07eb76e02392290123659e5717f3ff0c7d))


### Documentation

* **contributing:** replace changesets guide with release-please and git-cliff (@tupynambalucas) ([#70](https://github.com/tupynambalucas-dev/.github/pull/70)) ([31b6f05](https://github.com/tupynambalucas-dev/.github/commit/31b6f054371b60e2e551f81f5dc0f3ff932c0860))
* **governance:** align references to org and ecosystem repositories (@tupynambalucas) ([#62](https://github.com/tupynambalucas-dev/.github/pull/62)) ([196ff86](https://github.com/tupynambalucas-dev/.github/commit/196ff86bec530d93360603705a1b27e364c0b5ba))
* **changelog:** adopt docusaurus isolated link and committers standard (@tupynambalucas) ([#61](https://github.com/tupynambalucas-dev/.github/pull/61)) ([d653ae9](https://github.com/tupynambalucas-dev/.github/commit/d653ae98de038508097f6791b727cab341faa298))
* **changelog:** align with docusaurus pull request link format (@tupynambalucas) ([#58](https://github.com/tupynambalucas-dev/.github/pull/58)) ([3d24395](https://github.com/tupynambalucas-dev/.github/commit/3d24395e37b9966349ba12a5f9cf49b52efdbb8a))
* **changelog:** create keep a changelog file (@tupynambalucas) ([#57](https://github.com/tupynambalucas-dev/.github/pull/57)) ([5ff7122](https://github.com/tupynambalucas-dev/.github/commit/5ff712233b49c8d6f94c4107ca00e2efdf477fa9))
* **governance:** align workspace filenames and .agents/plans standard (@tupynambalucas) ([#54](https://github.com/tupynambalucas-dev/.github/pull/54)) ([e91525b](https://github.com/tupynambalucas-dev/.github/commit/e91525bf9008f55fb0a41ac3c1f2a4f10bf2ff25))
* **readme:** standardize public governance root documentation (@tupynambalucas) ([#53](https://github.com/tupynambalucas-dev/.github/pull/53)) ([f27c9c0](https://github.com/tupynambalucas-dev/.github/commit/f27c9c023cb5f15254b48a696bb64b1c3c2a66ba))
* **agents:** document plan dual-storage and register plugins (@tupynambalucas) ([#52](https://github.com/tupynambalucas-dev/.github/pull/52)) ([99e3a78](https://github.com/tupynambalucas-dev/.github/commit/99e3a7817f21a2f32a38edcb00e27e0d24f46625))
* **governance:** document package distribution and two-stage publishing (@tupynambalucas) ([#49](https://github.com/tupynambalucas-dev/.github/pull/49)) ([fb86c04](https://github.com/tupynambalucas-dev/.github/commit/fb86c049bd389458b82c1a2b1f4b31b199d7c8c3))
* **references:** document sod token boundaries and github packages governance (@tupynambalucas) ([#48](https://github.com/tupynambalucas-dev/.github/pull/48)) ([ec73042](https://github.com/tupynambalucas-dev/.github/commit/ec730426b256f3e13b0bc4172f57d3e291c67459))
* **plans:** isolate ci-bot app secrets from org-manager in workflow snippets (@tupynambalucas-org-manager[bot]) ([#47](https://github.com/tupynambalucas-dev/.github/pull/47)) ([67d1d80](https://github.com/tupynambalucas-dev/.github/commit/67d1d80361d137c31859c1dff6453e12861fc503))
* **plans:** align github-app-architecture with scoped mcp and token standards (@tupynambalucas-org-manager[bot]) ([#46](https://github.com/tupynambalucas-dev/.github/pull/46)) ([46691ef](https://github.com/tupynambalucas-dev/.github/commit/46691ef18e92b9d57aa059f23d0e0f1dbc167c3f))
* **references:** sync GitHub App identity architecture with scoped MCP servers (@tupynambalucas) ([#45](https://github.com/tupynambalucas-dev/.github/pull/45)) ([65d7fc4](https://github.com/tupynambalucas-dev/.github/commit/65d7fc409ae846215643358430fb52cdd38c3e21))
* **references:** document prefixless secrets and unified mcp server architecture (@tupynambalucas) ([#44](https://github.com/tupynambalucas-dev/.github/pull/44)) ([dc14ece](https://github.com/tupynambalucas-dev/.github/commit/dc14eced3e6ae53963fa467dc7232c87350ddca9))
* **references:** fix parent navigation links and upstream urls across diataxis files (@tupynambalucas) ([#43](https://github.com/tupynambalucas-dev/.github/pull/43)) ([aa0d64a](https://github.com/tupynambalucas-dev/.github/commit/aa0d64ac8d798dce48d47524012e56253d3c5fae))
* **references:** restructure library into diataxis quadrants and add github app guides (@tupynambalucas) ([#42](https://github.com/tupynambalucas-dev/.github/pull/42)) ([2ce87f1](https://github.com/tupynambalucas-dev/.github/commit/2ce87f182daf38029513299873d7e7ef56d83c83))
* **github-app:** add app managers delegation step to developer tools guide (@tupynambalucas) ([#41](https://github.com/tupynambalucas-dev/.github/pull/41)) ([d403be0](https://github.com/tupynambalucas-dev/.github/commit/d403be06bd708af6c00d8a2e06a274cb2d606c7b))
* **plans:** standardize domain-prefixed github app environment variables in setup guides (@tupynambalucas) ([#40](https://github.com/tupynambalucas-dev/.github/pull/40)) ([5eb8a9d](https://github.com/tupynambalucas-dev/.github/commit/5eb8a9d9c7c3f958320889b50407ea32d50fd719))
* **plans:** update credentials tab and key pairs ui navigation guide (@tupynambalucas) ([#39](https://github.com/tupynambalucas-dev/.github/pull/39)) ([649fd0f](https://github.com/tupynambalucas-dev/.github/commit/649fd0f2356e103d914d75972aa4f15000d52969))
* **plans:** document stateless github app installation tokens and override header (@tupynambalucas) ([#38](https://github.com/tupynambalucas-dev/.github/pull/38)) ([2141420](https://github.com/tupynambalucas-dev/.github/commit/2141420b8790be700e723fa52674683bce307d9d))
* **plans:** add ci-cd workflow integration and runner architecture guide (@tupynambalucas) ([#36](https://github.com/tupynambalucas-dev/.github/pull/36)) ([48623d9](https://github.com/tupynambalucas-dev/.github/commit/48623d9ed144db1598a2b8d759fc547874252e81))
* **identity:** add key generation and credential configuration runbooks across app setup guides (@tupynambalucas) ([#35](https://github.com/tupynambalucas-dev/.github/pull/35)) ([5a7ea3b](https://github.com/tupynambalucas-dev/.github/commit/5a7ea3bb9b606644fcbc74903e2d85e1352baaef))
* **identity:** set repository license policy to read-only (@tupynambalucas) ([#34](https://github.com/tupynambalucas-dev/.github/pull/34)) ([6635dcf](https://github.com/tupynambalucas-dev/.github/commit/6635dcf858c9a50c5b56868b010c9064d635dd9f))
* **identity:** add plugin integration and mcp multi-user authorization blueprint (@tupynambalucas) ([#33](https://github.com/tupynambalucas-dev/.github/pull/33)) ([e694b87](https://github.com/tupynambalucas-dev/.github/commit/e694b8762ca5c23b07397652b3cae69a8bfae6bd))
* **identity:** configure git ssh keys as read and write for developer tools app (@tupynambalucas) ([#32](https://github.com/tupynambalucas-dev/.github/pull/32)) ([ebfef70](https://github.com/tupynambalucas-dev/.github/commit/ebfef709190aa1189221c690278ccf003bcfb8cb))
* **identity:** synchronize all app setup artifacts with complete recommended permissions (@tupynambalucas) ([#31](https://github.com/tupynambalucas-dev/.github/pull/31)) ([7d3f6ca](https://github.com/tupynambalucas-dev/.github/commit/7d3f6ca6f1df9a26455e8d2bbf533858974be647))
* **identity:** enrich setup runbooks with security bypass and ssh signing permissions (@tupynambalucas) ([#30](https://github.com/tupynambalucas-dev/.github/pull/30)) ([6940710](https://github.com/tupynambalucas-dev/.github/commit/69407103512f044f64e2110a5c6849ce1fee5c37))
* **identity:** clarify administration permission governs organization rulesets (@tupynambalucas) ([#29](https://github.com/tupynambalucas-dev/.github/pull/29)) ([2fdf17e](https://github.com/tupynambalucas-dev/.github/commit/2fdf17ec5959e77ac9c9322296d056561082defa))
* **identity:** enhance github app descriptions with rich markdown (@tupynambalucas) ([#27](https://github.com/tupynambalucas-dev/.github/pull/27)) ([c221e5a](https://github.com/tupynambalucas-dev/.github/commit/c221e5a4ce321ab23f27fe900ecb5a15830b8194))
* **identity:** add master permission matrix and 5-layer rbac governance (@tupynambalucas) ([#26](https://github.com/tupynambalucas-dev/.github/pull/26)) ([bf64437](https://github.com/tupynambalucas-dev/.github/commit/bf6443707eb7e1bb18f03a1a1b6934c6566c9ac6))
* **identity:** upgrade to three-tier github app architecture (@tupynambalucas) ([#25](https://github.com/tupynambalucas-dev/.github/pull/25)) ([a09ee31](https://github.com/tupynambalucas-dev/.github/commit/a09ee316aa15661e6f72a336b66ddd5d03070e7a))
* **identity:** add github app permissions reference and calibrate org manager superpowers (@tupynambalucas) ([#24](https://github.com/tupynambalucas-dev/.github/pull/24)) ([31f9d3b](https://github.com/tupynambalucas-dev/.github/commit/31f9d3b2ef115aa5d10218d900886f745acce1f4))
* **identity:** add manual setup guide and webhook architecture (@tupynambalucas) ([#23](https://github.com/tupynambalucas-dev/.github/pull/23)) ([24890e3](https://github.com/tupynambalucas-dev/.github/commit/24890e35826fab79777d8e5171a05c6afce466af))
* **identity:** document dual-verification standard for gh-tl and github apps (@tupynambalucas) ([#22](https://github.com/tupynambalucas-dev/.github/pull/22)) ([73f122c](https://github.com/tupynambalucas-dev/.github/commit/73f122caebe701e1437f5d4195d2a603b8044fba))
* **identity:** add github app architecture and setup guide (@tupynambalucas) ([#21](https://github.com/tupynambalucas-dev/.github/pull/21)) ([c69054a](https://github.com/tupynambalucas-dev/.github/commit/c69054a322d803a7da0556d1c61c93de7175a29e))
* **plan:** update execution status for modular actions and npmrc architecture (@tupynambalucas) ([#20](https://github.com/tupynambalucas-dev/.github/pull/20)) ([a9179ed](https://github.com/tupynambalucas-dev/.github/commit/a9179edca3c9a05d5e66e8f43e527652750b0715))
* **plans:** finalize release architecture and zero scripts (@tupynambalucas) ([#19](https://github.com/tupynambalucas-dev/.github/pull/19)) ([5273ba0](https://github.com/tupynambalucas-dev/.github/commit/5273ba05149e960845c9714d5c483498c4e99943))
* **plans:** update package release and registry governance (@tupynambalucas) ([#18](https://github.com/tupynambalucas-dev/.github/pull/18)) ([36a23be](https://github.com/tupynambalucas-dev/.github/commit/36a23bef8001d4a3477359d30744ef513feead78))
* **plans:** add organization .github standardization and plugin plan (@tupynambalucas) ([#17](https://github.com/tupynambalucas-dev/.github/pull/17)) ([b62ec38](https://github.com/tupynambalucas-dev/.github/commit/b62ec382d05e1ec22be14e90c37687b1065152df))
* **architecture:** author org-ecosystem portfolio workspace specification (@tupynambalucas) ([#15](https://github.com/tupynambalucas-dev/.github/pull/15)) ([12fa93f](https://github.com/tupynambalucas-dev/.github/commit/12fa93f55be7c80b84eb456ba935e2025c35e77e))
* **references:** add github onboarding automation reference guide (@tupynambalucas) ([#13](https://github.com/tupynambalucas-dev/.github/pull/13)) ([1351d37](https://github.com/tupynambalucas-dev/.github/commit/1351d377c930abeb7feb9aa98dc243c4700b6e78))
* **profile:** update org-core description to mani orchestrator (@tupynambalucas) ([#12](https://github.com/tupynambalucas-dev/.github/pull/12)) ([694e48f](https://github.com/tupynambalucas-dev/.github/commit/694e48f26be6a8c192e6e7f7d188d6cadccc0470))
* **governance:** align contributing and agents routers with mani multi-repo model (@tupynambalucas) ([#11](https://github.com/tupynambalucas-dev/.github/pull/11)) ([608514f](https://github.com/tupynambalucas-dev/.github/commit/608514f872950bd4a92e4b75b770da6f1ef50bf8))
* **plans:** add multi-repo and modern orchestration analysis reports (@tupynambalucas) ([#10](https://github.com/tupynambalucas-dev/.github/pull/10)) ([61ebda6](https://github.com/tupynambalucas-dev/.github/commit/61ebda60ab31529a8b881314aa1d0dc4686c7f3a))
* **plans:** add appsheet antigravity integration architecture plan (@tupynambalucas) ([2f960cb](https://github.com/tupynambalucas-dev/.github/commit/2f960cb6161442487cf3654d3ac192cb2da55bd4))
* **plans:** add architecture implementation roadmap and progress tracker (@tupynambalucas) ([3ad6b14](https://github.com/tupynambalucas-dev/.github/commit/3ad6b14ee4e4a4c6d3feeba4b7291cb022fd31bb))
* **architecture:** clarify lean sovereign email routing and identity standards (@tupynambalucas) ([8eeca0e](https://github.com/tupynambalucas-dev/.github/commit/8eeca0e560f735c97b03c8c7359636b19dc57705))
* **onboarding:** adopt hasconfig remote url matching and individual commit email standards (@tupynambalucas) ([1c269d5](https://github.com/tupynambalucas-dev/.github/commit/1c269d5e822e2023eb74cb3c52b9fd73c6f62678))
* **onboarding:** centralize minimal setup with husky v9 and universal node runner (@tupynambalucas) ([9964d3e](https://github.com/tupynambalucas-dev/.github/commit/9964d3e3734eacc2c029e11f796e9e78db933389))
* **onboarding:** refine standalone vs umbrella workflows and 8 compliance gates (@tupynambalucas) ([62d11fa](https://github.com/tupynambalucas-dev/.github/commit/62d11faf4526dea76974104ec93fc762afb65100))
* **governance:** adopt github flow, automated changesets, and branch rulesets (@tupynambalucas) ([fb22c84](https://github.com/tupynambalucas-dev/.github/commit/fb22c849d67bc22666474a64cdb3eb95e12dd26a))
* **plans:** add github organization security rulesets plan and harden developer onboarding (@tupynambalucas) ([5fece4f](https://github.com/tupynambalucas-dev/.github/commit/5fece4f0080d6a63e68036235751336715d78f04))
* **plans:** document standalone child repo push risks and mitigations (@tupynambalucas) ([579e2be](https://github.com/tupynambalucas-dev/.github/commit/579e2bee1f27130c28ecd85466a24c56f309c651))
* **plans:** add git submodules and worktree subtree evaluation master plan (@tupynambalucas) ([c20c46f](https://github.com/tupynambalucas-dev/.github/commit/c20c46f6190a993f1df38b85769f80322907fcd8))
* **plans:** add developer workstation and github onboarding master plan (@tupynambalucas) ([e631ba4](https://github.com/tupynambalucas-dev/.github/commit/e631ba4a4da3c5cbe853917af091ae76d4375bf4))
* **governance:** update ecosystem references, agents context, and public profile (@tupynambalucas) ([27381d0](https://github.com/tupynambalucas-dev/.github/commit/27381d02be7606c5d119c9ff46699466055ee70d))
* **plans:** update mcp variables declaration with infisical universal auth (@tupynambalucas) ([2c04f56](https://github.com/tupynambalucas-dev/.github/commit/2c04f56028fc9b652c5a8f19fb3b593015b4a88d))
* **plans:** formalize github organization ownership and multi-email hierarchy (@tupynambalucas) ([bf38c40](https://github.com/tupynambalucas-dev/.github/commit/bf38c4072f68b44dc057bfa1b2ac5091ccaa378c))
* **plans:** formalize platform root email governance and idp transition (@tupynambalucas) ([c14d776](https://github.com/tupynambalucas-dev/.github/commit/c14d7763045a8307462334987d654c2feaad56c9))
* **plans:** expand deterministic slug formulas and tenant provisioning runbooks (@tupynambalucas) ([51dcbac](https://github.com/tupynambalucas-dev/.github/commit/51dcbac08dd5475ec6ac67df51d12fcf8065b927))
* **plans:** formalize dual-tenant account isolation and email topology (@tupynambalucas) ([ffdd908](https://github.com/tupynambalucas-dev/.github/commit/ffdd9086e97d3f0757e197a29c3d5d5c87b90e5f))
* **plans:** add enterprise identity and multi-platform nomenclature master plan (@tupynambalucas) ([f6a57c6](https://github.com/tupynambalucas-dev/.github/commit/f6a57c6d66a92599407fe7dc405261104c53b70d))
* **plans:** update enterprise naming conventions for infisical and cloudflare (@tupynambalucas) ([9daccdf](https://github.com/tupynambalucas-dev/.github/commit/9daccdffbc9edf6413c745c4b9b6a74631922914))
* **plans:** add infisical secret governance and multi-layer fallback architecture (@tupynambalucas) ([d96c1ae](https://github.com/tupynambalucas-dev/.github/commit/d96c1ae01e8b13143703b3a5a8fc868dd7409058))
* **plans:** add company branding strategy and agent-toolkit implementation plans (@tupynambalucas) ([c5c6fcf](https://github.com/tupynambalucas-dev/.github/commit/c5c6fcf77173f5e2e86b3ca599a4c0ede371298d))
* **profile:** update organizational brand to tupynambalucas.dev (@tupynambalucas) ([737981b](https://github.com/tupynambalucas-dev/.github/commit/737981b6549b9f8728028e798c5be85784c41ff3))
* **plans:** update enterprise plan with Approach A, submodule toolkit and backup protocol (@tupynambalucas) ([a6000f2](https://github.com/tupynambalucas-dev/.github/commit/a6000f2a90c1ca494c98a984c85ccf825bb9fa8c))
* **plans:** expand enterprise agent plan with multi-ai compatibility, gateway router fallback and repo audit (@tupynambalucas) ([ce81712](https://github.com/tupynambalucas-dev/.github/commit/ce81712da2aeddc1532e8d11cde36d5679ff3265))
* **plans:** update enterprise plugin plan with dedicated repo and github packages strategy (@tupynambalucas) ([049e5dd](https://github.com/tupynambalucas-dev/.github/commit/049e5dd16c9cc239f91147613877c0a5da92a46d))
* **plans:** add enterprise agent plugins and governance architectural specification (@tupynambalucas) ([9d0cc69](https://github.com/tupynambalucas-dev/.github/commit/9d0cc69af9ffaf15ad1d2cc58390b3fd53b7d588))
* **plans:** update meta-repo naming to org-core (@tupynambalucas) ([34308fa](https://github.com/tupynambalucas-dev/.github/commit/34308fa8eb9e1a90a47d2615d00a35e271035d0b))
* **plans:** add senior architectural evaluation on meta-repo pattern vs monorepo (@tupynambalucas) ([30b163a](https://github.com/tupynambalucas-dev/.github/commit/30b163aacc744795497ad18789d79ae2abd3e714))
* **plans:** adopt multi-tenant organizations directory pattern (@tupynambalucas) ([128cb46](https://github.com/tupynambalucas-dev/.github/commit/128cb4679418f22d62345042f3e1ad353d4a03b8))
* **plans:** simplify workstation directory tree to repository level (@tupynambalucas) ([d056352](https://github.com/tupynambalucas-dev/.github/commit/d056352b98437e0dec16af523c14aa47213f0d93))
* **plans:** document complete directory tree in workstation architecture (@tupynambalucas) ([978ec88](https://github.com/tupynambalucas-dev/.github/commit/978ec884fa1bf6e29a4d939868c797f4b82a4792))
* **plans:** update workstation topology and meta-repository architecture (@tupynambalucas) ([597886f](https://github.com/tupynambalucas-dev/.github/commit/597886f74283bc64544813509c571217eb9d958f))
* **plans:** add meta-repository architecture and personal profile strategy (@tupynambalucas) ([44ee6c0](https://github.com/tupynambalucas-dev/.github/commit/44ee6c016e2e22a2a6f3e88ec918f7bb7ad00c05))
* **profile:** highlight continuous kubernetes development with skaffold (@tupynambalucas) ([#8](https://github.com/tupynambalucas-dev/.github/pull/8)) ([0dffca3](https://github.com/tupynambalucas-dev/.github/commit/0dffca30fb8bb6eaf3dc525716ecb659e0f19e47))
* **profile:** relocate software engineering fundamentals to concluding sections (@tupynambalucas) ([#7](https://github.com/tupynambalucas-dev/.github/pull/7)) ([b0154d7](https://github.com/tupynambalucas-dev/.github/commit/b0154d7d8fb2c2eeafa654565e2f0aba4953d1d9))
* **profile:** left-align tagline and link metadata in profile header (@tupynambalucas) ([#6](https://github.com/tupynambalucas-dev/.github/pull/6)) ([6a027c6](https://github.com/tupynambalucas-dev/.github/commit/6a027c6ead90236489f5478e18e025336ae08267))
* **profile:** document software engineering fundamentals and expand stack (@tupynambalucas) ([#5](https://github.com/tupynambalucas-dev/.github/pull/5)) ([80f1af3](https://github.com/tupynambalucas-dev/.github/commit/80f1af384b9439c9a7e855d43c763d5894c1f533))
* **profile:** refine header and align technology stack languages (@tupynambalucas) ([#4](https://github.com/tupynambalucas-dev/.github/pull/4)) ([12373f9](https://github.com/tupynambalucas-dev/.github/commit/12373f92096da62c382cbccfa56ad01272fcf53a))
* **profile:** reorient organization profile towards enterprise capabilities and governance (@tupynambalucas) ([#3](https://github.com/tupynambalucas-dev/.github/pull/3)) ([ebd9405](https://github.com/tupynambalucas-dev/.github/commit/ebd94057e0ae37b8a619472c16f47e7670b6efe1))


### Code Refactoring

* **governance:** decommission legacy scripts in favor of foundation (@tupynambalucas) ([#59](https://github.com/tupynambalucas-dev/.github/pull/59)) ([d83441f](https://github.com/tupynambalucas-dev/.github/commit/d83441f7a0c3360b28849b6647ab75e9f61240ad))
* **plans:** consolidate meta-repository architecture plans and remove retired enterprise-architecture (@tupynambalucas) ([228376a](https://github.com/tupynambalucas-dev/.github/commit/228376af699e4fe873db372cc62ccbcc58f65540))
* **plans:** standardize canonical variable names without synthetic prefixes (@tupynambalucas) ([cdf6dc5](https://github.com/tupynambalucas-dev/.github/commit/cdf6dc57f27abbd33a83edea1b677269ca9a6872))
* **plans:** consolidate corporate workloads into platform and clarify github workflow secret boundaries (@tupynambalucas) ([5ee8622](https://github.com/tupynambalucas-dev/.github/commit/5ee8622c5127a3fb1ce8f79c61f625d1b2f417ef))
* **.agents:** remove redundant plugins and skills in favor of agent-toolkit (@tupynambalucas) ([93228d8](https://github.com/tupynambalucas-dev/.github/commit/93228d803128505483ad446167312bdd4330ba14))



### New Contributors

* @tupynambalucas-org-manager[bot] made their first contribution in [#47](https://github.com/tupynambalucas-dev/.github/pull/47)
## [1.0.0] (2026-10-23)

### Features

* **governance:** establish organization profile, community standards, and agent plugins (@tupynambalucas) ([#1](https://github.com/tupynambalucas-dev/.github/pull/1)) ([dd08feb](https://github.com/tupynambalucas-dev/.github/commit/dd08feba05a9312de2e83386a598e0d2c97ec724))


### Bug Fixes

* **governance:** align organization identifiers to tupynambalucas-dev (@tupynambalucas) ([#2](https://github.com/tupynambalucas-dev/.github/pull/2)) ([12a9d0d](https://github.com/tupynambalucas-dev/.github/commit/12a9d0db742ec1756cde0359fcd6041e77decf25))



### New Contributors

* @tupynambalucas made their first contribution in [#2](https://github.com/tupynambalucas-dev/.github/pull/2)
