# Upstream sync

This component is an independent reimplementation of the protocol from
[Benas09/FujitsuAC](https://github.com/Benas09/FujitsuAC). It is not a fork and
shares no git history, so upstream changes are reviewed by hand and ported
where they apply.

## Last reviewed

| Upstream tag | Commit    | Date       | Reviewed on |
| ------------ | --------- | ---------- | ----------- |
| `1.4.12`     | `b5050d0` | 2026-12-03 | 2026-12-07  |

Update this table on every review, even when nothing is ported.

## How to review

List upstream commits since the last reviewed date:

```sh
curl -s "https://api.github.com/repos/Benas09/FujitsuAC/commits?since=2026-12-03T00:00:00Z&per_page=100"
```

What matters is the protocol and UART layer:

- `src/TFSXW1Bridge.cpp`, `src/TFSXW1Controller.{cpp,h}`, `src/Buffer.cpp`:
  register map, value encodings, framing, handshake
- `src/IMqttBridge.h`, `src/FujitsuAC.cpp`, `src/Config.cpp`: these look like
  MQTT and config plumbing, but also hold UART and pin setup (the 1.4.0 wake-up
  sequence was missed because it lives in `IMqttBridge.h`)

ESPHome already owns WiFi, MQTT, OTA and network updates, the config portal,
and chip support, so changes there don't apply.

## Changes

Upstream changes reviewed since this repository started (2026-06-29). Changes
outside the protocol and UART layer are not listed.

| Upstream | Commit    | Change                                                   | Status                                                                                                 |
| -------- | --------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 1.4.0    | `d4ee031` | TX wake-up sequence before UART init                     | In progress: `feat/wake-up-sequence`, sent only after 3 unanswered handshakes instead of at every boot |
| 1.4.4    | `e0aa775` | `0xFFFF` "no reading" on ActualTemp and OutdoorTemp      | Ported (#5)                                                                                            |
| 1.4.5    | `b33eb1b` | `Buffer::loop` frame-length overflow                     | Not needed: `read_uart_()` already bounds the buffer, rejects bad `LEN` and resyncs                    |
| 1.4.6    | `448fa8a` | Climate action inferred from mode and temperatures       | Ported (#3)                                                                                            |
| 1.4.8    | `b488927` | Init reply check used `memcmp(...) > 0`                  | Not needed: ours compares `== 0`                                                                       |
| 1.4.9    | `51703e3` | Airflow select showed "unknown"/"1" for closed and swing | Not needed: ours has explicit "Closed" and "Swing" options                                             |
| 1.4.9    | `a76277a` | Minimum heat enabled, climate minimum 18 → 16 °C         | Not needed: ours already has both                                                                      |
| 1.4.11   | `f33119e` | Climate entity re-registration condition                 | Not applicable: MQTT discovery                                                                         |
| 1.4.12   | `406d5c5` | Register `0x2021` is Defrosting (0 = off, 1 = on)        | Ported, also drives the climate action                                                                 |
