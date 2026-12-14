# 1:1 verify for the exam hall door

![platform](https://img.shields.io/badge/platform-Android-3DDC84) ![language](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![minSdk](https://img.shields.io/badge/minSdk-24-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Compares a live capture with one reference photo for the candidate and says pass or fail, with the reason. Invigilators check each candidate against their registration photo on the way into the hall.

> Work in progress. Things move around between releases.

## Features

- One reference photo against one live capture
- Liveness is checked before the match
- Clear reason when it fails
- No gallery, no database

## Quick start

The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`. Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`. Import the project in Android Studio. It builds with compileSdk 34 and minSdk 24. Deploy to a phone, not an emulator. Pick a reference photo and a live photo; the result shows up under the buttons.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.82 | similarity needed to count as the same candidate |
| `Policy.LIVENESS` | 0.55 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 8 | seconds before the same candidate can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`
- `Ui.kt`
- `Verifier.kt`

## Roadmap

- [x] One reference photo against one live capture
- [ ] Show the reason as a coloured chip instead of plain text
- [ ] Optional second attempt before failing
- [ ] Export the last result as JSON
- [ ] Compare against the front-camera preview instead of a still

## Related

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.

Related: [idv-agent](https://github.com/faceonlive/idv-agent) runs ID document reading, liveness and 1:1 matching end to end if you want more than the on-device check.

## License

MIT. See `LICENSE`.
