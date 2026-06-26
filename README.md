# jeumero-flutter

Public **update feed** for the [Jeumero](https://jeumero.com) app.

`appcast.xml` is a Sparkle-format feed consumed in-app by the
[`upgrader`](https://pub.dev/packages/upgrader) package. It shows an
"update available" prompt — or a **forced** update — that sends users to the
App Store / Google Play. This is separate from Shorebird (which delivers silent
Dart code patches); the appcast points users to full **store** releases.

Raw feed the app reads:
`https://raw.githubusercontent.com/32bitsret/jeumero-flutter/main/appcast.xml`

## Releasing an update
1. Ship the new build to the App Store and/or Google Play.
2. In `appcast.xml`, set `sparkle:shortVersionString` and `sparkle:version` to
   the new version on the matching `<item>` (`sparkle:os="ios"` / `"android"`).
3. **Optional — force it:** add inside that item
   `<sparkle:tags><sparkle:criticalUpdate/></sparkle:tags>` to hide
   Later/Ignore so users must update.
4. Commit + push to `main`. Changes take effect on the next app launch.
