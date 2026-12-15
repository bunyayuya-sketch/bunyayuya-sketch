### Yuya Bunya · Technical QA & Bug Reproduction (Osaka, Japan)

I test Android apps, SDKs, web libraries, and PC peripherals on real devices and at the source-code level, turning issues into minimal, reproducible reports that engineering teams can act on directly. Native Japanese speaker. Available for freelance / contract QA.

**Highlights**
- **three.js**: Merged PR ([#35842](https://github.com/mrdoob/three.js/pull/35842)); text-wrapping fix approach in [#35796](https://github.com/mrdoob/three.js/pull/35796) referenced in `three.js` [#35870](https://github.com/mrdoob/three.js/pull/35870) and `aframe-htmlmesh` [#36](https://github.com/AdaRoseCannon/aframe-htmlmesh/pull/36)
- **Google GenAI SDKs**: Maintainer-confirmed bugs (`type: bug`, `priority: p2`) in `python-genai` ([#3491](https://github.com/googleapis/python-genai/issues/3491)) and `js-genai` ([#2264](https://github.com/googleapis/js-genai/issues/2264))
- **CANDY HOUSE (Android)**: Credited by name in the [official changelog](https://jp.candyhouse.co/pages/changelog) for [#102](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/102)–[#104](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/104) (re-tested on v3.0.266); [#107](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/107) and [#110](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/110) also reproduced and fixed by maintainers
- **Paid External QA (DrunkDeer, Apr 2023 – Feb 2024)**: Pre-release testing and Japanese-user bug reproduction / triage directly for R&D

**Fixed after my reports** (a maker's open-source Android app, Nov 2026)

- [#102](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/102) A second ongoing notification, without buttons, stayed in the notification shade

- [#103](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/103) Auto-unlock armed only once after leaving

- [#104](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/104) Rotating or folding the phone sent the app back to Home



The maintainers fixed #102–#104 in app 3.0.266, and I re-tested each fix on the release. The maker's [official changelog](https://jp.candyhouse.co/pages/changelog) credits me by name for all three.



**Confirmed by the maintainers**

- [#107](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/107) Guest key: the app stayed at "Waiting gatt" after the internet returned. Reproduced by the maintainers on Android and iOS; the fix is listed in the maker's Dec 4 changelog.

- [#110](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/110) Changing dark mode or font size sent the open screen back to Home. Fixed by the maintainers; I re-tested it on 3.0.266 (956) and the screen stays open.

- python-genai [#3491](https://github.com/googleapis/python-genai/issues/3491) `McpToGenAiToolAdapter` ignored `is_agent_platform`, so Agent Platform MCP sessions were converted to `Schema`. The maintainer confirmed it from the code (`type: bug`, `priority: p2`).

- js-genai [#2264](https://github.com/googleapis/js-genai/issues/2264) `LocalTokenizer` split out-of-vocabulary supplementary-plane characters by UTF-16 code unit, so its token counts and IDs did not match SentencePiece. The maintainers reproduced it, and a fix PR is under review (`type: bug`, `priority: p2`).


**Merged pull requests**

- three.js [#35842](https://github.com/mrdoob/three.js/pull/35842) (merged Dec 7): `HTMLMesh` kept its first texture and plane size after the element was resized.



**Closed pull request, approach used elsewhere**

- three.js [#35796](https://github.com/mrdoob/three.js/pull/35796): drew each wrapped line in `HTMLMesh` where the browser laid it out (wrapped text after the first line was missing, which happens more often with Chinese, Japanese and Korean text). Closed; [vincentfretin](https://github.com/vincentfretin)'s three.js [#35870](https://github.com/mrdoob/three.js/pull/35870) and [aframe-htmlmesh#36](https://github.com/AdaRoseCannon/aframe-htmlmesh/pull/36), both merged on Dec 7, reference it. [Example pages and benchmark](https://github.com/bunyayuya-sketch/htmlmesh-tests)



**Recent public reports** (Dec 2026): issues in [gemini-cli](https://github.com/google-gemini/gemini-cli/issues?q=author%3Abunyayuya-sketch) and [pulsar2-docs](https://github.com/AXERA-TECH/pulsar2-docs/issues/22), and Japanese translation fixes for [QIDIStudio](https://github.com/QIDITECH/QIDIStudio/pull/275).



**Test setup**

- Windows 11 desktop (Ryzen 7 5800X3D, RTX 3080 12GB, 64GB RAM)

- Android: Galaxy Z Fold7 and OPPO Find X8 Ultra (China version), with adb for repeatable runs and logs

- Keyboards and mice in daily use (Hall-effect keyboard, wireless mice), smart-home devices (smart lock and hub, SwitchBot)

- No iOS or macOS devices



**Working terms**

- Communication in English by email or WeChat (text only)

- The rate depends on the scope and is shared on request



**How I work**

- Available for paid QA and Japanese localization work (NDA OK)

- Daily use on my own Windows 11 desktop and Android phones, then one report: steps to reproduce, expected and actual behavior, how often it happens, screenshots or logs

- Firmware and web-driver updates: I can re-test the same points to see whether a fix holds

- Japanese wording in apps, drivers and manuals

- Security issues are never posted publicly: I report them privately to the maker first, and to IPA (Japan) when needed. Under an NDA, I follow its terms.

- I don't publish reviews or post on social media. My reports stay with the maker, unless the maker uses a public issue tracker.



**Past work**



Paid external QA for DrunkDeer (Hall-effect keyboards), April 2023 to February 2024: reproduced and organized issues reported by users in Japan, passed them to the R&D team, and checked products before release.



Contact: bunyayuya@gmail.com

