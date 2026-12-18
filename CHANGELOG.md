# Changelog

All notable changes to this project are documented here.

## Unreleased — release preparation

This entry tracks release preparation only. It does not claim that the unreleased local modifications have been merged into `main` or successfully built.

### Working snapshot reviewed

The latest usable working archive reviewed for this preparation was:
`QSBT1_Mod14_MultiTune_FamilyColors_VehicleValues.zip`

Changes represented by that working snapshot, pending source integration and a successful Windows build:

- Multi Tune dropdown groups parameter variants under one tune entry (for example, one Longitudinal G-Force entry rather than separate Gain and Sharpness entries).
- Multi Tune rendering applies the H13 and BT1 family colours.
- Vehicle-related tunes use a distinct green accent aligned with the nutho313 palette.
- Vehicle-related Multi Tune values are shown numerically, following the Single Tune value presentation.

### Explicitly excluded

- The later Mod15 single-parameter layout change is excluded because it did not work as expected.
- The network-status indicator and the earlier bar-height adjustment are not included as completed features; they were reported as non-working and were deferred.

### Validation status

- The local Mod14 archive passed ZIP integrity checking.
- The .NET build has not yet been verified on Windows.
- No public release should be tagged until the source is integrated, the GitHub Actions build succeeds, and the installed plugin is tested in Stream Deck with the QS-BT1 software.
