# acdc-in-depth

Electronics Student Desk (ACID), part of SquirrelGo Institute.

Build: `cd native && ./gradlew :core:jvmTest :ui:kana:jvmTest :learner:jvmTest :ui:electronics:jvmTest :android:electronics:assembleDebug :desktop:electronics:checkElectronicsPages`

Language content comes from the `squirrel-lang-data` submodule at `data/`.

## Releases

- `.github/workflows/release.yml` (run by hand) builds `ElectronicsStudentDesk.apk`, signed with the committed debug key, and attaches it to a draft GitHub release. It never publishes and never touches a tag.
- `.github/workflows/play.yml` (run by hand) sends the Play bundle to closed testing. It needs the repository or organization secrets `UPLOAD_KEYSTORE_BASE64`, `UPLOAD_STORE_PASSWORD`, `UPLOAD_KEY_ALIAS`, `UPLOAD_KEY_PASSWORD` and `PLAY_SERVICE_ACCOUNT_JSON`, which the owner sets; it stops at its first step without them.
