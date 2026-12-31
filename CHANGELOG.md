# Changelog

## [0.0.8](https://github.com/davidpoblador/nextcat/compare/v0.0.7...v0.0.8) (2026-12-31)


### Bug Fixes

* **site:** show the edition next to its month on the home page ([#104](https://github.com/davidpoblador/nextcat/issues/104)) ([1cfd404](https://github.com/davidpoblador/nextcat/commit/1cfd404da8bafe40fbe5a099a328981bdaecba45))

## [0.0.7](https://github.com/davidpoblador/nextcat/compare/v0.0.6...v0.0.7) (2026-12-31)


### Features

* list the book's editions with downloads of earlier ones ([#101](https://github.com/davidpoblador/nextcat/issues/101)) ([06d1408](https://github.com/davidpoblador/nextcat/commit/06d140832bcc4c14b6f994f792254b94a9e5e181))
* spell out the edition ordinal ([#103](https://github.com/davidpoblador/nextcat/issues/103)) ([fef9b95](https://github.com/davidpoblador/nextcat/commit/fef9b9504cf9e5114d1dca14207020654d49f53f)), refs [#74](https://github.com/davidpoblador/nextcat/issues/74)


### Bug Fixes

* **book:** update stale facts and correct errata ([#100](https://github.com/davidpoblador/nextcat/issues/100)) ([fccfc6e](https://github.com/davidpoblador/nextcat/commit/fccfc6e160ce916288fdd2a6a300378b6a10f25e))
* **deps:** upgrade lxml, markupsafe and resvg-py for Python 3.15 wheels ([#99](https://github.com/davidpoblador/nextcat/issues/99)) ([a2f01b7](https://github.com/davidpoblador/nextcat/commit/a2f01b782233556c8d688403bddf185a27aff328))


### Documentation

* drop AI attribution trailers from the contribution rules ([#97](https://github.com/davidpoblador/nextcat/issues/97)) ([d0492b9](https://github.com/davidpoblador/nextcat/commit/d0492b98e5e3ba2934a99c1fd415f80098b46b79))


### Miscellaneous Chores

* **deps:** update actions/checkout action to v7 ([#81](https://github.com/davidpoblador/nextcat/issues/81)) ([30e16f8](https://github.com/davidpoblador/nextcat/commit/30e16f879504a12cde0aea1762763f66d5313657))
* **deps:** update astral-sh/setup-uv action to v10 ([#83](https://github.com/davidpoblador/nextcat/issues/83)) ([b37fc01](https://github.com/davidpoblador/nextcat/commit/b37fc01d7b689b404bd4703243a7fa2d18e037c9))
* **deps:** update python docker tag to v3.15 ([#89](https://github.com/davidpoblador/nextcat/issues/89)) ([418be74](https://github.com/davidpoblador/nextcat/commit/418be743e6046ef4ea7dc05dd64d61b81b8a0e5b))


### CI/CD

* drop the PR title check ([#98](https://github.com/davidpoblador/nextcat/issues/98)) ([72c86d0](https://github.com/davidpoblador/nextcat/commit/72c86d0c7822e28da7e2432cb813a91196b9e795))
* keep deployment details out of the repository ([#96](https://github.com/davidpoblador/nextcat/issues/96)) ([eff183d](https://github.com/davidpoblador/nextcat/commit/eff183d2743233d74c0956915c2747606805288f))
* serve the reader from Cloudflare Workers via Workers Builds ([#93](https://github.com/davidpoblador/nextcat/issues/93)) ([4c1f5f9](https://github.com/davidpoblador/nextcat/commit/4c1f5f9262ac470ad392d0e0cfa24f7c73137bd7))

## [0.0.6](https://github.com/davidpoblador/nextcat/compare/v0.0.5...v0.0.6) (2026-10-26)


### CI/CD

* dispatch publish-site after a release instead of the deleted pages workflow ([#91](https://github.com/davidpoblador/nextcat/issues/91)) ([67b8723](https://github.com/davidpoblador/nextcat/commit/67b87237fbf48b7b7fc9c746dae3226c4a47708c))

## [0.0.5](https://github.com/davidpoblador/nextcat/compare/v0.0.4...v0.0.5) (2026-10-26)


### Features

* **site:** publish through the fleet's registry instead of GitHub Pages ([#84](https://github.com/davidpoblador/nextcat/issues/84)) ([cac60cf](https://github.com/davidpoblador/nextcat/commit/cac60cf6262059a17409b26791bd1c0b36f65e7b))


### Bug Fixes

* **site:** link pages by their trailing-slash URL and declare it canonical ([#90](https://github.com/davidpoblador/nextcat/issues/90)) ([7417147](https://github.com/davidpoblador/nextcat/commit/741714751788d7b9a12b165a439e6f17d6b18693))


### Documentation

* **agents:** point at publish-site.yml, not the deleted pages.yml ([#87](https://github.com/davidpoblador/nextcat/issues/87)) ([08fea72](https://github.com/davidpoblador/nextcat/commit/08fea72f96b2a65a70485ffe036063760a9aa01b))


### Miscellaneous Chores

* drop the GitHub Pages workflow ([#86](https://github.com/davidpoblador/nextcat/issues/86)) ([7c46b1a](https://github.com/davidpoblador/nextcat/commit/7c46b1a988bcf08cb1adad89890ac8a1bcf58b11))
* remove the inert GitHub Pages CNAME ([#88](https://github.com/davidpoblador/nextcat/issues/88)) ([b081158](https://github.com/davidpoblador/nextcat/commit/b08115827b1fd3c19796b89238b8f3791a55282f))

## [0.0.4](https://github.com/davidpoblador/nextcat/compare/v0.0.3...v0.0.4) (2026-05-03)


### Features

* add edition number and per-format colophon strings ([#75](https://github.com/davidpoblador/nextcat/issues/75)) ([2cb2c25](https://github.com/davidpoblador/nextcat/commit/2cb2c255401f8677a3d3f10f844ad176cbf741bf))


### CI/CD

* allow revert as a conventional PR title type ([#79](https://github.com/davidpoblador/nextcat/issues/79)) ([147070c](https://github.com/davidpoblador/nextcat/commit/147070c5049b5130ab0183317b55606d571c373e))
* validate PR titles as conventional commits ([#78](https://github.com/davidpoblador/nextcat/issues/78)) ([ed0c9c1](https://github.com/davidpoblador/nextcat/commit/ed0c9c13d87dfe00228531b9eb2b788430237c1e))

## [0.0.3](https://github.com/davidpoblador/nextcat/compare/v0.0.2...v0.0.3) (2026-04-24)


### Features

* **epub:** add typographic cover and full-changelog download ([#72](https://github.com/davidpoblador/nextcat/issues/72)) ([9a62456](https://github.com/davidpoblador/nextcat/commit/9a6245653dffe4cf9981d46d5c0f68519f01cf9e))

## [0.0.2](https://github.com/davidpoblador/nextcat/compare/v0.0.1...v0.0.2) (2026-04-23)


### Features

* add EPUB builder, chapter openings, site download menu ([#71](https://github.com/davidpoblador/nextcat/issues/71)) ([785495a](https://github.com/davidpoblador/nextcat/commit/785495a584feee49d26d78309f98872ef173727c))
* redesign TOC as a minimal numbered list ([#70](https://github.com/davidpoblador/nextcat/issues/70)) ([184ba74](https://github.com/davidpoblador/nextcat/commit/184ba749feff06080a2edb06710e5efeb2595f13))


### Miscellaneous Chores

* **deps:** update astral-sh/setup-uv action to v8 ([#67](https://github.com/davidpoblador/nextcat/issues/67)) ([1b15552](https://github.com/davidpoblador/nextcat/commit/1b155527a292b7be4c7c99f5cf757ad018644270))
* **deps:** update googleapis/release-please-action action to v5 ([#69](https://github.com/davidpoblador/nextcat/issues/69)) ([573e722](https://github.com/davidpoblador/nextcat/commit/573e722be716765dc6f0888f92ccf0e05bf079a1))

## [0.0.1](https://github.com/davidpoblador/nextcat/compare/v0.0.0...v0.0.1) (2026-04-21)


### Features

* add changelog appendix and appendix string labels ([8959454](https://github.com/davidpoblador/nextcat/commit/8959454015e7fc33ab11c8c601cd252afc77c13a))
* add contributing section to annex and website ([#23](https://github.com/davidpoblador/nextcat/issues/23)) ([1de0571](https://github.com/davidpoblador/nextcat/commit/1de0571501e94c08628624985d1d0781cb6b460b))
* add English translation of charter ([#13](https://github.com/davidpoblador/nextcat/issues/13)) ([607de50](https://github.com/davidpoblador/nextcat/commit/607de506d09807a12e968e3b15c161516cef8965))
* add GitHub Pages website with mkdocs-material ([c5d2ab2](https://github.com/davidpoblador/nextcat/commit/c5d2ab2bfed9437f61ee8f66186d5056524aa856))
* add initial document content ([813bffa](https://github.com/davidpoblador/nextcat/commit/813bffa42a07728de7b85883841a6183f52bd80a))
* add style guide chapter showcasing markdown features ([1fa67a2](https://github.com/davidpoblador/nextcat/commit/1fa67a2701059599965aebfbe1a1e7e289ba3e20))
* author bio in annex, rename authors to contributors ([201bc2f](https://github.com/davidpoblador/nextcat/commit/201bc2f9e83f785e5699ab3ba52c3a848185c96c))
* authors section in annex, clean changelog items ([a640652](https://github.com/davidpoblador/nextcat/commit/a64065293ce98bf4ddec4d15039962c5e6563783))
* **book:** soften title, add Conway's Law, Digital Toolkit, dogfooding and key-concepts glossary ([#55](https://github.com/davidpoblador/nextcat/issues/55)) ([99921a9](https://github.com/davidpoblador/nextcat/commit/99921a982519116a7691bf4489a3bec8ee8ac549))
* colophon as numbered page in TOC, move content to build script ([a208496](https://github.com/davidpoblador/nextcat/commit/a208496495dd55b8bd6d4faf394fc2507a5e6cfc))
* cover redesign, metadata page, localized dates, dev deps ([c334164](https://github.com/davidpoblador/nextcat/commit/c334164f4bab1a6b48ddb2a8c65e61413293f388))
* localized license in annex ([1604c73](https://github.com/davidpoblador/nextcat/commit/1604c738e9dd6f126b086fe9c8dc0264de953255))
* multi-language PDF build with parallel compilation ([#18](https://github.com/davidpoblador/nextcat/issues/18)) ([dd10fdd](https://github.com/davidpoblador/nextcat/commit/dd10fdd908c62429d2bd812e9f1706cc0efa9321))
* rename project to nextcat, host on nextcat.poblador.cat ([#42](https://github.com/davidpoblador/nextcat/issues/42)) ([d068c1b](https://github.com/davidpoblador/nextcat/commit/d068c1b032f64cba336ef2d95ba99bf22fc80afa))
* replace MkDocs with a standalone LaTeX-styled HTML reader ([#43](https://github.com/davidpoblador/nextcat/issues/43)) ([2d7c3d9](https://github.com/davidpoblador/nextcat/commit/2d7c3d98d59586ac713eb9d5cc447278c55e2cd6))
* separate url and repo fields, colophon with h1 title and page number ([0424b62](https://github.com/davidpoblador/nextcat/commit/0424b629f25bf122d88f84823f9415b10433d199))
* simplify footer to page number only, move license to annex ([cb96497](https://github.com/davidpoblador/nextcat/commit/cb9649713b45df3b862634e3e301d808aab1f065))
* **site:** content-hash query string on style.css, canonical URL ([#63](https://github.com/davidpoblador/nextcat/issues/63)) ([63e934e](https://github.com/davidpoblador/nextcat/commit/63e934ee6f34e710773f90ddf6d2bff3eb9658c1))
* **site:** stable /capN /annexN URL scheme, BSC gender fix, home link to / ([#51](https://github.com/davidpoblador/nextcat/issues/51)) ([200486f](https://github.com/davidpoblador/nextcat/commit/200486f76f158cc527693c9632d7a56e4f295faa))
* swap to Libertinus Serif, embed compiler, split slim/full PDFs ([#40](https://github.com/davidpoblador/nextcat/issues/40)) ([8d1490c](https://github.com/davidpoblador/nextcat/commit/8d1490cbfe2d91dba270147a994c2ed3f6b27d77))
* versioned PDF output, CI build, and release artifacts ([63329d1](https://github.com/davidpoblador/nextcat/commit/63329d186ed392b450c6a5ea83b5150b7b0ec525))


### Bug Fixes

* add blank verso after cover for proper book page layout ([2a5b1a7](https://github.com/davidpoblador/nextcat/commit/2a5b1a7f645573cdb1b8e7bc0bd8f14a7e3a567c))
* add CC BY-SA 4.0 to bottom of metadata page ([b978d58](https://github.com/davidpoblador/nextcat/commit/b978d58cf6f9bb55c71402cc7170dbe300571016))
* add colon after version label on metadata page ([0992c62](https://github.com/davidpoblador/nextcat/commit/0992c62c0623ef6114f3e02e322de1fea154dde0))
* add Prefaci heading with subsection structure ([78ad0ca](https://github.com/davidpoblador/nextcat/commit/78ad0ca04519b4fd9a37c34a593d8cad570309e7))
* add subtle spacing between main sections in TOC ([4bc024a](https://github.com/davidpoblador/nextcat/commit/4bc024ae30f45e34c83fec03a58e8755370d4292))
* author above version on cover, UTC on both timestamps ([cfbec8a](https://github.com/davidpoblador/nextcat/commit/cfbec8aa28b8bb15f32e6ee89f56f82986690f93))
* blockquote styling, website nav, toc integration ([#15](https://github.com/davidpoblador/nextcat/issues/15)) ([067550b](https://github.com/davidpoblador/nextcat/commit/067550b4e99fc78a44cafd1e236fb6a7aedf7595))
* **book:** Catalan polish across recent additions ([#58](https://github.com/davidpoblador/nextcat/issues/58)) ([c8ed212](https://github.com/davidpoblador/nextcat/commit/c8ed212b32a4bebd9cc25c9bbfdded782fdd4e57))
* bracket mismatch in template, add spacing after colophon title ([2b71b16](https://github.com/davidpoblador/nextcat/commit/2b71b161e7435a3f8550bbdba9636a6996fd9e8e))
* centered colophon title, remove bracket artifacts ([4f8e284](https://github.com/davidpoblador/nextcat/commit/4f8e284f18357d145a8b753918fb34c7271898da))
* colophon layout and blank last page ([e05d233](https://github.com/davidpoblador/nextcat/commit/e05d2338ffea0a014e7ba67263b3560ff0c2c6b0))
* colophon layout matches metadata page spacing and structure ([a315587](https://github.com/davidpoblador/nextcat/commit/a31558713eeb838936e3d24cb65dea4d8301276f))
* continuous page counting from prefaci ([ec18221](https://github.com/davidpoblador/nextcat/commit/ec18221645c0f269370fa8c33c37e648f54a47d0))
* contributor names as clickable links, add pyproject metadata ([5ed97e6](https://github.com/davidpoblador/nextcat/commit/5ed97e63c5bd53193c1c41163f258145c36f5fdc))
* date immediately below author on cover, version spaced below ([e2ddeed](https://github.com/davidpoblador/nextcat/commit/e2ddeed17a909d3a3f0bb222ca9604ead65f75c4))
* escape underscores and markup in changelog items ([449edd7](https://github.com/davidpoblador/nextcat/commit/449edd7650c7f3948d4d3df20ed96e6fa7b449c1))
* flatten changelog in appendix, clean up document.typ ([846c3ac](https://github.com/davidpoblador/nextcat/commit/846c3ac161f21c71f2a0849f735f39e02781037d))
* generate mkdocs nav from chapters, fix Catalan strings ([94ce02f](https://github.com/davidpoblador/nextcat/commit/94ce02f2f672695996458141ef139899bc5be469))
* license URL as proper link, restore gitignore ([a796644](https://github.com/davidpoblador/nextcat/commit/a796644b0bf653f2e28832901d92e073d2a6fb79))
* limit website sidebar TOC to 2 levels ([#20](https://github.com/davidpoblador/nextcat/issues/20)) ([8077263](https://github.com/davidpoblador/nextcat/commit/8077263c51925c08d75bbfced4b7603dbd726d64))
* metadata and colophon link layout, CC BY-SA in right-aligned block ([d752293](https://github.com/davidpoblador/nextcat/commit/d752293e663b4c8c06f9739b30c5a9d08bc1ef10))
* move author to bottom-right of cover below version/date ([3658ec9](https://github.com/davidpoblador/nextcat/commit/3658ec9aa4e9da4fff64ef2ba90e653dee437a3f))
* move link styling before cover so metadata page links are styled ([68a52ff](https://github.com/davidpoblador/nextcat/commit/68a52ffb7a1a335182873cf57ebe5c9d7a4c810e))
* note that changelog entries are in English by convention ([721efea](https://github.com/davidpoblador/nextcat/commit/721efeaa58077c1b1b2f677569abcd675e80f12d))
* pass strings to build_index for annex nav generation ([3d7ccf9](https://github.com/davidpoblador/nextcat/commit/3d7ccf99fba5654a0fe6a2757b59bbfd4fd9faf0))
* reduce spacing between title and subtitle on cover ([8fa05be](https://github.com/davidpoblador/nextcat/commit/8fa05be62ad0152f9064c7533809383e4bb68fa4))
* remove toc.integrate to avoid duplicate nav entries ([9f51c04](https://github.com/davidpoblador/nextcat/commit/9f51c049704867e121b3684ad6805441d14619ba))
* remove width constraint on metadata page, prevent URL wrapping ([e987314](https://github.com/davidpoblador/nextcat/commit/e987314d9b61b86ffacd72e53f6ca2c6d238901d))
* rename prefaci heading, add annex to website nav ([7f63ce2](https://github.com/davidpoblador/nextcat/commit/7f63ce2ec7b17ab93e80ccff2bc00774139255c6))
* revert punt volat tightening, language corrections, deps bump ([#38](https://github.com/davidpoblador/nextcat/issues/38)) ([f7edfd2](https://github.com/davidpoblador/nextcat/commit/f7edfd28b3338716fc6748df078e0af521159c20))
* show only version number on cover, smaller and fainter ([1063324](https://github.com/davidpoblador/nextcat/commit/106332427dacaf0522968058e281ae80b9e71eaf))
* **site:** disable hyphenation on site title, subtitle and chapter headings ([#64](https://github.com/davidpoblador/nextcat/issues/64)) ([6121249](https://github.com/davidpoblador/nextcat/commit/6121249765d02b2ccb8335557bfbb52f30d808eb))
* **site:** restore MkDocs build in pages.yml and quote nav titles ([#36](https://github.com/davidpoblador/nextcat/issues/36)) ([999e7f7](https://github.com/davidpoblador/nextcat/commit/999e7f76d51afa28abdc8096ef15b1d3713347ae))
* start page counter before metadata page ([b9e1ba0](https://github.com/davidpoblador/nextcat/commit/b9e1ba04d629e2a44e083a77f7214ca21fbaca3e))
* table headers bold, lighter separator, mkdocs syntax highlighting ([#17](https://github.com/davidpoblador/nextcat/issues/17)) ([bf3734d](https://github.com/davidpoblador/nextcat/commit/bf3734db8da2b9d06636b986eec1f5cac9bd6500))
* update colophon text to be more accurate ([5aaf0f6](https://github.com/davidpoblador/nextcat/commit/5aaf0f6652e5a3d58d732109ab3772c68ff62dcc))
* use ordered list for chapters in index page ([bcc171b](https://github.com/davidpoblador/nextcat/commit/bcc171b644e8999dba842bcab0de04b42d1ed052))


### Code Refactoring

* extract design tokens, Catalan title and license ([94ac7e8](https://github.com/davidpoblador/nextcat/commit/94ac7e8fc9839d317d4b2348bfc00d20b3ff3df8))
* move templates to templates/, generate index.md ([dba3894](https://github.com/davidpoblador/nextcat/commit/dba3894e698d7f5375265177a8d79c82a1a07a96))
* move to src layout with uv run xarter entrypoint ([#22](https://github.com/davidpoblador/nextcat/issues/22)) ([509a105](https://github.com/davidpoblador/nextcat/commit/509a105747122885871557cf806b73d4aa57c2cc))
* simplify layout, rename xarter/ to book/, config to root ([#30](https://github.com/davidpoblador/nextcat/issues/30)) ([3043a3e](https://github.com/davidpoblador/nextcat/commit/3043a3ec2528908d8c7f5bb587008af35bff37c5))
* split build script into CLI (typer/rich) and generate module ([#19](https://github.com/davidpoblador/nextcat/issues/19)) ([03029cf](https://github.com/davidpoblador/nextcat/commit/03029cf5ebfc56bead9b2481efa9e7926dce4b99))


### Documentation

* add contributing link to README ([5f41f75](https://github.com/davidpoblador/nextcat/commit/5f41f75785b75db455c86caead505fe788a26130))
* add CONTRIBUTING.md and contributing section to AGENTS.md ([5c1031c](https://github.com/davidpoblador/nextcat/commit/5c1031c7eebfa3f4d7ac55dfe7eb36ab5cb4fe29))
* Catalunya Digital Strategy book (Catalan, 7 chapters) ([#33](https://github.com/davidpoblador/nextcat/issues/33)) ([fc8e8f8](https://github.com/davidpoblador/nextcat/commit/fc8e8f8ce6de0c18dcf65811fd3c57eba4ef3ae3))
* expand PR workflow, commit conventions, and AI disclosure ([9992c3e](https://github.com/davidpoblador/nextcat/commit/9992c3e8be3a0de00a8268797d2301d4e78c1e8e))
* language polish, 2026 data refresh, and substantive expansions ([#35](https://github.com/davidpoblador/nextcat/issues/35)) ([604170d](https://github.com/davidpoblador/nextcat/commit/604170d36a2b7813de76251002bd421bd690a75c))


### Miscellaneous Chores

* add __pycache__/ to gitignore ([0c7cabf](https://github.com/davidpoblador/nextcat/commit/0c7cabf3c99bde93321135a15ad66079a6583868))
* **deps:** update actions/checkout action to v6 ([#5](https://github.com/davidpoblador/nextcat/issues/5)) ([40019c1](https://github.com/davidpoblador/nextcat/commit/40019c10596f29e5606fd9942aa70d2ac700a267))
* **deps:** update actions/deploy-pages action to v5 ([#8](https://github.com/davidpoblador/nextcat/issues/8)) ([c6a2e80](https://github.com/davidpoblador/nextcat/commit/c6a2e80edb3111d7202bfda46317f285779b5bac))
* **deps:** update actions/upload-artifact action to v7 ([#6](https://github.com/davidpoblador/nextcat/issues/6)) ([0c3c27c](https://github.com/davidpoblador/nextcat/commit/0c3c27cdb50056d7916f50fc8ee7dcb26132f29c))
* **deps:** update actions/upload-pages-artifact action to v4 ([#9](https://github.com/davidpoblador/nextcat/issues/9)) ([3349851](https://github.com/davidpoblador/nextcat/commit/3349851f7a115e9b547f7335065a1d27f282f41e))
* **deps:** update actions/upload-pages-artifact action to v5 ([#32](https://github.com/davidpoblador/nextcat/issues/32)) ([15712ef](https://github.com/davidpoblador/nextcat/commit/15712efd9016e1bc6deee5444781f99efb2df46b))
* **deps:** update astral-sh/setup-uv action to v7 ([#11](https://github.com/davidpoblador/nextcat/issues/11)) ([b01ff37](https://github.com/davidpoblador/nextcat/commit/b01ff37ebcd94b90ceffb16b6b22eba43b0201be))
* **deps:** update extractions/setup-just action to v4 ([#12](https://github.com/davidpoblador/nextcat/issues/12)) ([3b517fa](https://github.com/davidpoblador/nextcat/commit/3b517fa6de7ae026407fbfd54543f25b288a37ea))
* **deps:** update typst-community/setup-typst action to v5 ([#16](https://github.com/davidpoblador/nextcat/issues/16)) ([cfa329b](https://github.com/davidpoblador/nextcat/commit/cfa329b156f2304a3c86fd4f16761d9cc3b29398))
* English changelog sections, remove mike, add code of conduct ([#21](https://github.com/davidpoblador/nextcat/issues/21)) ([b02f57b](https://github.com/davidpoblador/nextcat/commit/b02f57b5ad7935e964e325dbf9ba5493308dcd62))
* **main:** release 0.0.1 ([#29](https://github.com/davidpoblador/nextcat/issues/29)) ([ac8ec27](https://github.com/davidpoblador/nextcat/commit/ac8ec2739aafe044104db52f289ef7db343ea842))
* **main:** release 0.0.1 ([#46](https://github.com/davidpoblador/nextcat/issues/46)) ([0ecacf9](https://github.com/davidpoblador/nextcat/commit/0ecacf9844e061e2bba4d988eba52ccda461800c))
* **main:** release 0.0.1 ([#48](https://github.com/davidpoblador/nextcat/issues/48)) ([2c11d72](https://github.com/davidpoblador/nextcat/commit/2c11d72b1b01ce9975734c0cadc07747aad4ca93))
* **main:** release 0.0.1 ([#52](https://github.com/davidpoblador/nextcat/issues/52)) ([2e299c0](https://github.com/davidpoblador/nextcat/commit/2e299c099f30aab28882d545a2be8a094842f209))
* **main:** release 0.0.1 ([#62](https://github.com/davidpoblador/nextcat/issues/62)) ([0496c45](https://github.com/davidpoblador/nextcat/commit/0496c456e98182b52d7216dea1c48304dcb01a4f))
* **main:** release 0.0.2 ([#31](https://github.com/davidpoblador/nextcat/issues/31)) ([ffda507](https://github.com/davidpoblador/nextcat/commit/ffda50779e49b58fa45550a10d88d2e00be1b3dd))
* **main:** release 0.0.2 ([#54](https://github.com/davidpoblador/nextcat/issues/54)) ([68b9dae](https://github.com/davidpoblador/nextcat/commit/68b9dae0ae432dcc599b7af5d8a7090df0ed966e))
* **main:** release 0.0.3 ([#37](https://github.com/davidpoblador/nextcat/issues/37)) ([f484b1b](https://github.com/davidpoblador/nextcat/commit/f484b1bbd363a0a4be7b66563f9436ef1b21697e))
* **main:** release 0.0.3 ([#57](https://github.com/davidpoblador/nextcat/issues/57)) ([f034f53](https://github.com/davidpoblador/nextcat/commit/f034f530f3827fad8302db989e382498535d40da))
* **main:** release 0.0.4 ([#39](https://github.com/davidpoblador/nextcat/issues/39)) ([e7db337](https://github.com/davidpoblador/nextcat/commit/e7db3378156e1f04ff11584f0542bd10b47555ba))
* **main:** release 0.0.5 ([#41](https://github.com/davidpoblador/nextcat/issues/41)) ([78d1e01](https://github.com/davidpoblador/nextcat/commit/78d1e01f1b96523885214cedb0aae461a25b776d))
* **main:** release 0.1.1 ([#2](https://github.com/davidpoblador/nextcat/issues/2)) ([61082fa](https://github.com/davidpoblador/nextcat/commit/61082fab5935b0a4520e8690afa186e6bf37f7f7))
* **main:** release 0.1.2 ([#4](https://github.com/davidpoblador/nextcat/issues/4)) ([62ace4a](https://github.com/davidpoblador/nextcat/commit/62ace4a8e9b11293affb8c28097dd311c333b664))
* **main:** release 0.1.3 ([#7](https://github.com/davidpoblador/nextcat/issues/7)) ([9e0c8dc](https://github.com/davidpoblador/nextcat/commit/9e0c8dcab6d28f3f9322d1a4bf3de4601a529f3d))
* **main:** release 0.1.4 ([#10](https://github.com/davidpoblador/nextcat/issues/10)) ([a946eef](https://github.com/davidpoblador/nextcat/commit/a946eef269134f43cbc2b4938092eb14680d279c))
* remove stale English translation ([#34](https://github.com/davidpoblador/nextcat/issues/34)) ([3489ca7](https://github.com/davidpoblador/nextcat/commit/3489ca735f575b88743a4f0dad0b6abd0a7aced8))
* remove unused translation notice from canonical strings ([2e3c2e2](https://github.com/davidpoblador/nextcat/commit/2e3c2e2401cb6406af365c01d16bbf509d78399c))
* rename CLAUDE.md to AGENTS.md, symlink CLAUDE.md ([269ad3c](https://github.com/davidpoblador/nextcat/commit/269ad3c3840e77b001d0bdf0407697a6861be192))
* reset release state again for a perfect 0.0.1 cut ([#66](https://github.com/davidpoblador/nextcat/issues/66)) ([3b0c0f4](https://github.com/davidpoblador/nextcat/commit/3b0c0f4642c7287f8816b9c45cc9c699fcbd4a8e))
* reset release state so release-please cuts 0.0.1 fresh ([#49](https://github.com/davidpoblador/nextcat/issues/49)) ([f26a39f](https://github.com/davidpoblador/nextcat/commit/f26a39f9e1d10fccb8b29340dcd38fd6036ce694))
* reset release state so release-please cuts 0.0.1 fresh ([#61](https://github.com/davidpoblador/nextcat/issues/61)) ([833a834](https://github.com/davidpoblador/nextcat/commit/833a834692b56edab2b298685e567918eb49bb92))
* reset versioning to 0.0.0 ([#24](https://github.com/davidpoblador/nextcat/issues/24)) ([499eb78](https://github.com/davidpoblador/nextcat/commit/499eb783476717ec5ca220c93fe9a322bdda8ca9))
* reset versioning to 0.0.0 baseline ([#45](https://github.com/davidpoblador/nextcat/issues/45)) ([4967412](https://github.com/davidpoblador/nextcat/commit/496741253125f24b9c09d70fa8269802588bb750))
* retrigger release-please with corrected v0.0.0 baseline ([#28](https://github.com/davidpoblador/nextcat/issues/28)) ([1f7dc42](https://github.com/davidpoblador/nextcat/commit/1f7dc42d32bf47823eff83a6853fbe5c190985b7))
* trigger release-please after version reset ([#26](https://github.com/davidpoblador/nextcat/issues/26)) ([ad96408](https://github.com/davidpoblador/nextcat/commit/ad964082145246805829e2388ac4d0fab3eea705))


### CI/CD

* deploy Pages only when release-please cuts a real release ([#53](https://github.com/davidpoblador/nextcat/issues/53)) ([c36d4d5](https://github.com/davidpoblador/nextcat/commit/c36d4d5c43d5b06cffe3e8db57d1088da704bc3c))
* grant actions:write to deploy-site so it can dispatch Pages ([#60](https://github.com/davidpoblador/nextcat/issues/60)) ([7b3b483](https://github.com/davidpoblador/nextcat/commit/7b3b483435ad3026b3213dece3f578c347a82ac2))
* **pages:** run after Release workflow completes ([#47](https://github.com/davidpoblador/nextcat/issues/47)) ([92fa66a](https://github.com/davidpoblador/nextcat/commit/92fa66a5f28e57d8a92be36dc0aa25d00f9d75a4))
* pass --repo to gh when dispatching Pages deploy ([#56](https://github.com/davidpoblador/nextcat/issues/56)) ([d5d39fe](https://github.com/davidpoblador/nextcat/commit/d5d39fec2ac5ddd8e8adc419db5e6103892734dc))
