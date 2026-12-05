### Yuya Bunya · Product QA tester based in Osaka, Japan

I test Android apps, web libraries and PC peripherals on real devices, and turn what I find into reports that developers can reproduce. Native Japanese speaker.

**Fixed after my reports** (a maker's open-source Android app, Nov 2026)
- [#102](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/102) A second ongoing notification, without buttons, stayed in the notification shade
- [#103](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/103) Auto-unlock armed only once after leaving
- [#104](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/104) Rotating or folding the phone sent the app back to Home

The maintainers fixed all three in app 3.0.266, and I re-tested each fix on the release. The maker's [official changelog](https://jp.candyhouse.co/pages/changelog) credits me by name for all three.

**Confirmed by the maintainers**
- [#107](https://github.com/CANDY-HOUSE/SesameSDK_Android_with_DemoApp/issues/107) Guest key: the app stayed at "Waiting gatt" after the internet returned. Reproduced on Android and iOS; the fix is listed in the maker's Dec 4 changelog.

**Open pull requests** (Dec 2026)
- three.js [#35796](https://github.com/mrdoob/three.js/pull/35796): `HTMLMesh` left out every line of wrapped text after the first, which happens more often with Chinese, Japanese and Korean text. The PR draws each line where the browser laid it out. [vincentfretin](https://github.com/vincentfretin) added line caching and justify/RTL support and measured it on a Quest 3; his [aframe-htmlmesh#36](https://github.com/AdaRoseCannon/aframe-htmlmesh/pull/36) (open) uses the same code and cites this PR. [Example pages and benchmark](https://github.com/bunyayuya-sketch/htmlmesh-tests)
- three.js [#35842](https://github.com/mrdoob/three.js/pull/35842): `HTMLMesh` kept its first texture and plane size after the element was resized. Found while testing the PR above.
- The same maker's web app, [#16](https://github.com/CANDY-HOUSE/biz.candyhouse.co/pull/16): four Japanese UI strings (a typo, a particle and two wording fixes)

**How I work**
- Daily use on my own Windows 11 desktop and Android phones, then one report: steps to reproduce, expected and actual behavior, how often it happens, screenshots or logs
- Firmware and web-driver updates: I can re-test the same points to see whether a fix holds
- Japanese wording in apps, drivers and manuals
- Security issues are never posted publicly: I report them privately to the maker first, and to IPA (Japan) when needed. Under an NDA, I follow its terms.
- I don't publish reviews or post on social media. My reports stay with the maker, unless the maker uses a public issue tracker.

**Past work**

External QA for DrunkDeer (Hall-effect keyboards), April 2023 to February 2024: reproduced and organized issues reported by users in Japan, passed them to the R&D team, and checked products before release.

I don't have QA certifications. I write English with translation tools and AI.

Contact: bunyayuya@gmail.com
