# zmk-app-link

**Send every key from your ZMK keyboard to the Keeb app on iPhone and iPad — including Cmd-Tab, Cmd-Space, Cmd-H and the function keys that iOS normally keeps for itself.**

[日本語の説明は下にあります](#日本語)

When a Bluetooth keyboard is connected to an iPhone or iPad as an ordinary HID keyboard, iOS handles some shortcuts before any app sees them. A remote desktop app cannot pass Cmd-Tab to the Mac you are controlling, because iOS switches apps instead.

This module adds a small extra Bluetooth (GATT) service to your keyboard. While the Keeb app is open and asks for it, the keyboard sends its keyboard, media-key and pointer reports to the app over that service instead of HID. iOS never sees them as key presses, so nothing is taken. When you close Keeb, the keyboard goes straight back to being an ordinary Bluetooth keyboard, and the layers it changed are put back as they were.

ZMK itself is not modified. The module wraps ZMK's three HID send functions at link time.

> **Status: prototype.** It has been tested on one keyboard only (torabo-tsuki LP, a split nRF52840 keyboard with a trackball), with ZMK v0.3. Keys and trackball movement reach the app. Cmd-Tab, F12, the scroll wheel, the middle button and returning to the iOS layer after closing the app have not been checked on a device yet. Expect rough edges.

## What you need

- A ZMK keyboard with Bluetooth on an nRF52840 (or another nRF52 that ZMK supports with BLE).
- ZMK **v0.3**. Other versions may work but are untested. The module relies on `zmk_hog_send_keyboard_report`, `zmk_hog_send_consumer_report`, `zmk_hog_send_mouse_report`, `hog_work_q` and `zmk_ble_active_profile_conn()`.
- For a split keyboard, the module only does anything on the **central** half (the one that talks to the phone). You can enable it in both halves' `.conf`; the peripheral simply leaves it out.
- The keyboard must already be paired with the iPhone or iPad as a normal Bluetooth keyboard.
- The Keeb app with keyboard direct-link support (in development; not yet on the App Store).

## Install

### 1. Add the module to `config/west.yml`

Add a remote and a project. Keep your existing entries.

```yaml
manifest:
  remotes:
    - name: zmkfirmware
      url-base: https://github.com/zmkfirmware
    - name: genkiologist
      url-base: https://github.com/genkiologist
  projects:
    - name: zmk
      remote: zmkfirmware
      revision: v0.3
      import: app/west.yml
    - name: zmk-app-link
      remote: genkiologist
      revision: main
  self:
    path: config
```

### 2. Turn it on in your `.conf`

For a split keyboard, put this in the `.conf` of the central half (or in both; it is harmless on the peripheral). For a keyboard built from a user config, `config/<shield>.conf` works.

```
CONFIG_ZMK_APP_LINK=y
```

That is all you need. The options below are optional.

### 3. (Optional) Layers that should change while linked

Many people keep a layer that is only on while typing on an iPhone or iPad — for example one that swaps Cmd and Ctrl, or one that turns a key into the globe key. While the keyboard is linked to Keeb you are controlling a Mac or PC, so that layer should be off. Tell the module its number:

```
CONFIG_ZMK_APP_LINK_LAYER_OS_IOS=15
```

If you also keep a layer for Windows hosts (switched on only when you send to Windows), the module can turn it on while Keeb is controlling a Windows PC:

```
CONFIG_ZMK_APP_LINK_LAYER_OS_WIN=14
```

Layer numbers count from 0 in the order the layers appear in your keymap. When the link ends, both layers go back to the state they were in before.

A minimal keymap with such layers:

```dts
/ {
    keymap {
        compatible = "zmk,keymap";

        default_layer {          // 0
            bindings = < ... >;
        };
        // ...
        windows_layer {          // 14: only on while sending to Windows
            bindings = < &trans &trans ... >;
        };
        ios_layer {              // 15: only on while typing on iPhone/iPad
            bindings = < &trans &kp LGUI ... >;
        };
    };
};
```

### 4. Build and flash

Push your config to GitHub. The standard ZMK GitHub Actions workflow (`zmkfirmware/zmk/.github/workflows/build-user-config.yml@v0.3`) picks up the module from `west.yml`; nothing else needs to change. Download the firmware from the Actions run and flash the central half as usual (double-tap reset and copy the `.uf2`).

To build locally, run `west update` after editing `west.yml`, then build as you normally do.

## Use it with Keeb

1. Pair the keyboard with your iPhone or iPad in **Settings > Bluetooth**, as usual.
2. Open Keeb and connect to your Mac or PC.
3. Keeb finds the keyboard among the connected Bluetooth devices and starts the link. iOS asks once for Bluetooth permission for Keeb; allow it.
4. Press Cmd-Tab. It should switch apps on the Mac, not on the iPad.
5. Close Keeb or switch to another app. Within about 4 seconds the keyboard types into iOS again.

## Troubleshooting

| What you see | What to check |
|---|---|
| Keeb does not find the keyboard | The keyboard must be connected to this iPhone/iPad in Settings > Bluetooth, and the selected BLE profile on the keyboard must be this device. Only the currently selected profile can start the link. Make sure you flashed the **central** half. |
| Keys go to iOS instead of the Mac | The link is not on. Check that `CONFIG_ZMK_APP_LINK=y` reached the build (look for `CONFIG_ZMK_APP_LINK=y` in `build/zephyr/.config`). If you added the module to a keyboard that was already paired, iOS may have cached the old list of services: forget the keyboard in Settings > Bluetooth, clear its bond on the keyboard (`&bt BT_CLR`), and pair again. |
| A key or modifier seems stuck after switching | The module sends "release everything" to the old destination every time it switches, in both directions. If something still sticks, press and release the key once. Please open an issue with the steps. |
| The keyboard stays in Keeb mode after closing the app | The link ends on its own when the app has not written for `CONFIG_ZMK_APP_LINK_TIMEOUT_MS` (4 seconds by default), when the connection drops, or when you switch to another BLE profile. Switching profiles is the quickest way back. |
| The iOS layer does not come back | Check that `CONFIG_ZMK_APP_LINK_LAYER_OS_IOS` has the right number (layers count from 0). If you switch to another profile while linked, the module leaves the layers to your keymap's own profile-switch macros. |
| Windows, Mac or other hosts paired before stopped working | They should not: the extra service is placed after the HID service, so existing handles do not move. If a host misbehaves, remove and pair it again, and please open an issue. |

## Options

| Option | Default | Meaning |
|---|---|---|
| `CONFIG_ZMK_APP_LINK` | `n` | Turn the module on |
| `CONFIG_ZMK_APP_LINK_TIMEOUT_MS` | `4000` | Go back to HID when the app has not written for this long |
| `CONFIG_ZMK_APP_LINK_LAYER_OS_IOS` | `-1` | Layer to turn off while linked, and put back afterwards. `-1` for none |
| `CONFIG_ZMK_APP_LINK_LAYER_OS_WIN` | `-1` | Layer to turn on while linked to a Windows PC. `-1` for none |

## How it works

GATT service `31FA8200-D47C-4B8E-ABBA-98B655239527`:

| Characteristic | Properties | Content |
|---|---|---|
| `31FA8201-…` report | notify, encrypted | `[type][HID report body]`. Type `0` = link ended (release everything), `1` = keyboard `[mods][reserved][keys…]`, `2` = consumer `[usages…]`, `3` = mouse `[buttons][dx][dy][scroll y][scroll x]` (int16 little-endian) |
| `31FA8202-…` control | write, encrypted | `[1][os]` starts or keeps the link (`os`: `0` = Mac, `1` = Windows). `[0]` stops it. Only the currently selected BLE profile may write |

The app writes `[1][os]` about once a second while it is in use. While the link is on, the wrapped HID send functions put each report on a queue instead, and the HID work queue sends it as a notification. Pointer movement is dropped when the queue is full; key reports push out the oldest entry so the latest state always gets through.

The service is named so that it sorts last among ZMK's services. This keeps the attribute handles of the existing HID service where they were, so hosts that are already paired keep working.

The link carries exactly what the keyboard would have sent over HID. It does not add encryption beyond Bluetooth's own pairing, and it does not log keys.

## Limitations

- Tested on one keyboard (torabo-tsuki LP, nRF52840, split, trackball) with ZMK v0.3 only.
- Bluetooth only. USB connections are not affected.
- One app at a time: the link follows the currently selected BLE profile.
- While the link is on, iOS gets no keys from this keyboard. That is the point, but it also means you cannot type into iOS until you leave Keeb.
- QMK keyboards are not supported by this module.

## License

MIT © genkiologist. See [LICENSE](LICENSE).

---

## 日本語

**ZMK キーボードのキーを、iPhone・iPad の Keeb アプリへ全部そのまま届けるモジュールです。** iOS が先に使ってしまう ⌘Tab・⌘スペース・⌘H やファンクションキーも届きます。

Bluetooth キーボードを普通の HID キーボードとして iPhone・iPad につなぐと、iOS は一部のショートカットをアプリより先に処理します。リモートデスクトップのアプリから Mac に ⌘Tab を送ろうとしても、iOS がアプリを切り替えてしまいます。

このモジュールは、キーボードに小さな Bluetooth（GATT）のサービスを1つ足します。Keeb を開いて Keeb が頼んでいる間だけ、キー・メディアキー・ポインタの報告を HID ではなくこのサービスでアプリへ送ります。iOS からはキー入力に見えないので、横取りされません。Keeb を閉じると普通の Bluetooth キーボードに戻り、切り替えたレイヤーも元の状態に戻ります。

ZMK 本体は変えません。HID を送る3つの関数を、リンクのときに包むだけです。

> **状態: 試作です。** 実機で試したのは torabo-tsuki LP（nRF52840・分割・トラックボール）の1台だけで、ZMK は v0.3 です。キーとトラックボールの動きがアプリに届くことは確かめました。⌘Tab・F12・ホイール・中ボタン・アプリを閉じたあとに iOS 用レイヤーへ戻ることは、まだ実機で確かめていません。

### 必要なもの

- Bluetooth の ZMK キーボード（nRF52840 など、ZMK が BLE で対応している nRF52 系）
- ZMK **v0.3**（ほかの版は未確認）
- 分割キーボードでは、働くのは **central 側**（iPhone とつながる側）だけです。両方の `.conf` に書いても、peripheral 側では入りません
- iPhone・iPad と、普通の Bluetooth キーボードとしてペアリング済みであること
- キーボード直結に対応した Keeb（開発中。App Store にはまだありません）

### 入れ方

1. `config/west.yml` に、上の英語の例のとおり `genkiologist` の remote と `zmk-app-link` の project を足します。
2. central 側の `.conf` に `CONFIG_ZMK_APP_LINK=y` を書きます。必要なのはこれだけです。
3. （任意）iPhone・iPad で打つときだけ立てているレイヤー（⌘ と Ctrl の入れ替えなど）があれば、その番号を `CONFIG_ZMK_APP_LINK_LAYER_OS_IOS` に書きます。直結の間は下ろし、終わったら元に戻します。Windows に送るときだけ立てるレイヤーがあれば、`CONFIG_ZMK_APP_LINK_LAYER_OS_WIN` に書きます。番号は keymap の並び順で 0 から数えます。
4. GitHub に push すると、ZMK の標準の GitHub Actions がモジュールごとビルドします。できた `.uf2` を、いつもどおり central 側に書き込みます。手元でビルドするときは、`west.yml` を変えたあとに `west update` を実行してください。

### Keeb での使い方

1. iPhone・iPad の「設定 → Bluetooth」で、いつもどおりキーボードをペアリングします。
2. Keeb を開き、Mac・PC につなぎます。
3. Keeb が、つながっている Bluetooth 機器の中からキーボードを見つけて直結を始めます。初回だけ Bluetooth の許可を求められるので、許可してください。
4. ⌘Tab を押して、iPad ではなく Mac のアプリが切り替わるかを確かめます。
5. Keeb を閉じるかほかのアプリに移ると、4秒ほどで iOS に入力できる状態に戻ります。

### うまくいかないとき

- **Keeb がキーボードを見つけない**: その iPhone・iPad に Bluetooth でつながっているか、キーボード側で選んでいる接続先（プロファイル）がその端末かを確かめます。直結を始められるのは、選択中の接続先だけです。書き込んだのが central 側かも確かめてください。
- **キーが Mac ではなく iOS に入る**: 直結が始まっていません。`build/zephyr/.config` に `CONFIG_ZMK_APP_LINK=y` があるかを確かめます。ペアリング済みのキーボードにあとからモジュールを足した場合は、iOS が古いサービスの一覧を覚えていることがあります。設定でキーボードの登録を解除し、キーボード側でも `&bt BT_CLR` で消してから、ペアリングし直してください。
- **切り替えたあとにキーが押しっぱなしになる**: 切り替えるたびに、前の送り先へ「全部離した」を送っています。それでも残るときは、そのキーを1回押して離してください。手順を添えて issue を開いてもらえると助かります。
- **アプリを閉じても直結のまま**: アプリからの書き込みが `CONFIG_ZMK_APP_LINK_TIMEOUT_MS`（既定 4 秒）途切れるか、接続が切れるか、別の接続先に切り替えると、自動で終わります。急ぐときは接続先を切り替えるのが早いです。
- **iOS 用レイヤーが戻らない**: `CONFIG_ZMK_APP_LINK_LAYER_OS_IOS` の番号が合っているか（0 から数える）を確かめます。直結中に別の接続先へ切り替えた場合は、レイヤーは keymap 側の切り替えマクロに任せます。
- **前からペアリングしていた Windows・Mac が使えなくなった**: 足したサービスは HID のサービスより後ろに置いてあるので、既存の番号は変わらないはずです。おかしいときは、その機器でペアリングし直し、issue で知らせてください。

### 設定項目・仕組み・制約

設定項目の一覧、GATT のサービス UUID と送る内容、制約は、上の英語の節（Options・How it works・Limitations）を見てください。

### ライセンス

MIT © genkiologist
