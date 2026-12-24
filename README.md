# go2rtc with Xiaomi pan and tilt

Home Assistant app. Official go2rtc v1.11.0, built from source, plus one small patch
that adds `POST /api/xiaomi/motor?src=<stream>&operation=<1 left | 2 right | 3 up | 4 down>`.

The patch is the motor part of https://github.com/AlexxIT/go2rtc/pull/2531 (by bcamarneiro, not merged yet).
The ONVIF part of that pull request is left out. go2rtc is MIT licensed: https://github.com/AlexxIT/go2rtc

Uses the same `go2rtc.yaml` as the official app. Run only one of them at a time.
