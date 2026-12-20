# SPDX-License-Identifier: GPL-2.0-or-later

# Only the central half talks to the phone, so only it gets the link.
if(CONFIG_ZMK_APP_LINK AND ((NOT CONFIG_ZMK_SPLIT) OR CONFIG_ZMK_SPLIT_ROLE_CENTRAL))
  target_sources(app PRIVATE src/app_link.c)
  # ZMK itself is not changed: the three HID send functions are wrapped at link time.
  zephyr_ld_options(
    -Wl,--wrap=zmk_hog_send_keyboard_report
    -Wl,--wrap=zmk_hog_send_consumer_report
    -Wl,--wrap=zmk_hog_send_mouse_report
  )
endif()
