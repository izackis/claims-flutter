# Flutter: Claim holder check

Confirms the person filing an insurance claim is the policy holder. I put this together in Dart for Flutter.

The claimant takes a selfie at submission and we match it to the policy photo on file.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Getting it running

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Notes

The gallery lives on the device, so enrolled faces are gone after an uninstall.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
