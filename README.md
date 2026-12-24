### Yuya Bunya · Product QA & Japanese Localization (Osaka, Japan)

I test apps, SDKs and hardware on a Japanese Windows 11 PC and Android phones, reproduce each issue, and send the engineering team one clear report they can reproduce.

**A sample of how I report:** [openvino.genai #5392](https://github.com/openvinotoolkit/openvino.genai/issues/5392). JSON schema output changes "¥1,000" to a different character with no error. The report has a short script, the cause, and a workaround.

**Recent work (2026)**
- **Google GenAI SDKs**: two bugs labeled `type: bug` / `priority: p2` by the maintainers ([python-genai #3491](https://github.com/googleapis/python-genai/issues/3491), [js-genai #2264](https://github.com/googleapis/js-genai/issues/2264)).
- **MCP python-sdk**: [#4118](https://github.com/modelcontextprotocol/python-sdk/issues/4118), confirmed on `main` by another contributor.
- **esptool**: [#1209](https://github.com/espressif/esptool/issues/1209), reported with a minimal reproduction and a regression test, fixed by the maintainers. [#1210](https://github.com/espressif/esptool/issues/1210), a regression after v4.8.1, fixed by a community contributor and merged.
- **three.js**: fix merged ([#35842](https://github.com/mrdoob/three.js/pull/35842)). My PR [#35796](https://github.com/mrdoob/three.js/pull/35796) (line-by-line drawing of wrapped text, including Japanese) became the basis of two merged fixes: [three.js #35870](https://github.com/mrdoob/three.js/pull/35870) and [aframe-htmlmesh #36](https://github.com/AdaRoseCannon/aframe-htmlmesh/pull/36), which credits my work by name.
- **CANDY HOUSE Android app** (open source): four issues fixed by the maintainers ([#102](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/102), [#103](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/103), [#104](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/104), [#110](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/110)). I re-tested #102–#104 on the 3.0.266 release, and the maker's [official changelog](https://jp.candyhouse.co/pages/changelog) credits me by name for those three.

**Open reports:** [openvino.genai #5392](https://github.com/openvinotoolkit/openvino.genai/issues/5392) and a [Japanese reproduction on #5250](https://github.com/openvinotoolkit/openvino.genai/issues/5250#issuecomment-7940927191), [MaixCDK #146](https://github.com/sipeed/MaixCDK/issues/146), [lmstudio-js #725](https://github.com/lmstudio-ai/lmstudio-js/issues/725), [gemini-cli](https://github.com/google-gemini/gemini-cli/issues?q=author%3Abunyayuya-sketch), [pulsar2-docs #22](https://github.com/AXERA-TECH/pulsar2-docs/issues/22), [ax-llm #87](https://github.com/AXERA-TECH/ax-llm/issues/87), and an open Japanese translation PR for [QIDIStudio](https://github.com/QIDITECH/QIDIStudio/pull/275).

**Earlier paid work:** external QA tester for DrunkDeer (Hall-effect keyboards), Apr 2023 – Feb 2024: reproduced issues reported by users in Japan, passed them to the R&D team, and checked products before release.

---

**Test setup**
- Windows 11 desktop (Ryzen 7 5800X3D, RTX 3080 12GB, 64GB RAM), and a ThinkPad L390 Yoga (Windows 11 Pro) to check whether an issue also happens on a second PC
- Android: Galaxy Z Fold7 and OPPO Find X8 Ultra (China ROM), with adb for repeatable runs and logs
- Keyboards (including a Hall-effect model), wireless mice, smart-home devices (smart lock and hub, SwitchBot)
- Windows and Android only (no iOS devices)

**What I check**
- Bugs found in daily use, written up as steps to reproduce, expected and actual behavior, how often it happens, and screenshots or logs
- Re-tests after firmware, app or web-driver updates, to confirm a fix holds
- Japanese wording in apps, drivers and manuals

**Working with me:** available for paid freelance and contract QA · text only, by email or WeChat · reports go only to you, or to your public tracker if you use one: I don't publish reviews or post on social media, and I can sign an NDA before you share anything pre-release · rate on request · bunyayuya@gmail.com

Security issues go to the maker privately, never to a public issue. I use AI tools to help find causes, write scripts and word reports. I check each result myself before I report it.
