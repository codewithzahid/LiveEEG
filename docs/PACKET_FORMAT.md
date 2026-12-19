# LiveEEG packet format profiles

LiveEEG contains **no hard-coded protocol**. A *profile* (JSON, edit it in
**Packet format…** or by hand) tells it how to cut your device's byte stream
into packets and where each channel lives. Share your profile file with your
hardware so anyone can plug it into LiveEEG.

## Binary streams (`"mode": "binary"`)

| Field | Meaning |
|---|---|
| `header`, `footer` | hex sync bytes (`"A0"`, `"AA 55"`, or `""` for none) |
| `packet_length` | total bytes per packet, header and footer included |
| `counter_offset`, `counter_bytes` | position/size of a packet counter (`-1` = none). Used for dropped-packet detection |
| `channel_offset` | byte offset of channel 1 |
| `sample_bytes` | 1-4 (ints) or 4/8 (float) |
| `channel_stride` | bytes between channels (`0` = `sample_bytes`; use it when channels are interleaved with other data) |
| `sample_type` | `int` (two's complement), `uint`, `float` |
| `byte_order` | `big` or `little` |

Packets are re-synchronised automatically after corruption (the *resync*
counter in the status bar). If both header and footer are empty, the stream is
assumed aligned and cannot resync.

## Text streams (`"mode": "text"`)

One sample per line; fields split by `delimiter` (`","`, `";"`, `"\t"`, or blank = any whitespace).
`counter_column` (-1 = none), `first_channel_column`, `comment_prefix`, and `counter_wrap`
(counter rolls over at this value, 0 = never).

## Scaling to microvolts

* `scale_mode: "adc"` - `uV = counts * vref / (gain * 2^(bits-1)) * 1e6` (e.g. ADS1299: 4.5 V, gain 24, 24 bit -> 0.02235 uV/count)
* `scale_mode: "fixed"` - `uV = counts * uv_per_count_fixed` (use 1.0 if the device already sends uV, e.g. float32)

## Optional device commands

`start_command` / `stop_command` are sent when you connect / disconnect
(`command_format`: `text` with `\n \r \x01` escapes, or `hex`). You can also type
commands in the *Raw packet monitor*.

## Tips

* **Test parser** - paste one packet as hex; you see counter, raw counts, µV and a field-annotated dump.
* **Detect from live stream** - captures 2.5 s and proposes header, length, footer, counter, or the CSV columns.
* Presets live in `liveeeg/profiles/`; drop your own JSON there and they appear in the editor.

## Example (the 33-byte frame this project started with)

```json
{ "mode": "binary", "header": "A0", "footer": "C0", "packet_length": 33,
  "counter_offset": 1, "counter_bytes": 1,
  "channel_offset": 2, "sample_bytes": 3, "sample_type": "int", "byte_order": "big",
  "n_channels": 8, "sample_rate": 250,
  "scale_mode": "adc", "vref": 4.5, "gain": 24, "adc_bits": 24 }
```
