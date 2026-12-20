# zmk-app-link

A ZMK module that lets the Keeb app on iPhone and iPad receive every key, including shortcuts such as Cmd-Tab, Cmd-Space and F-keys that iOS normally takes from hardware keyboards.

While the app asks for it, the keyboard sends its keyboard, consumer and mouse reports to the app over a dedicated GATT service instead of HID. When the app stops asking (it writes every second; the link ends 4 seconds after the last write), on disconnect, or when you switch to another BLE profile, the keyboard goes back to being an ordinary HID keyboard. ZMK itself is not changed: the three HID send functions are wrapped at link time.

Status: prototype. Tested on one keyboard (torabo-tsuki LP); not yet checked for Cmd-Tab, F12, the wheel or the middle button.

## Use

Add the module to `config/west.yml`:

```yaml
manifest:
  remotes:
    - name: genkiologist
      url-base: https://github.com/genkiologist
  projects:
    - name: zmk-app-link
      remote: genkiologist
      revision: main
```

and turn it on in your `.conf`:

```
CONFIG_ZMK_APP_LINK=y
```

Only the central half (or a non-split keyboard) includes it.

### Options

| Option | Default | Meaning |
|---|---|---|
| `CONFIG_ZMK_APP_LINK_TIMEOUT_MS` | 4000 | Go back to HID when the app has not written for this long |
| `CONFIG_ZMK_APP_LINK_LAYER_OS_IOS` | -1 | A layer to turn off while linked (for example an iOS layer that swaps modifiers), and turn back on afterwards. -1 for none |
| `CONFIG_ZMK_APP_LINK_LAYER_OS_WIN` | -1 | A layer to turn on while linked to a Windows PC. -1 for none |

## Protocol

Service `31FA8200-D47C-4B8E-ABBA-98B655239527`

- `31FA8201` notify (encrypted): `[type][HID report body]`. Type 0 = link ended (release everything), 1 = keyboard, 2 = consumer, 3 = mouse.
- `31FA8202` write (encrypted): `[1][os]` to start or keep the link (os: 0 = Mac, 1 = Windows), `[0]` to stop. Only the currently selected BLE profile may write.

The service is named so that it sorts last, which keeps the handles of the existing HID service unchanged for hosts that are already paired.

## License

GPL-2.0-or-later
