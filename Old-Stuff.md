HOME
Welcome to the 7SegmentClock wiki!

Links:
* Youtube: https://www.youtube.com/watch?v=Smv5BMQUkt8
* Reddit: https://www.reddit.com/r/3Dprinting/comments/1mjy50h/i_designed_built_an_electromechanical_7segment/
  * It’s 126mm tall, 60mm wide, 90mm deep
* AS5600 info: https://github.com/RobTillaart/AS5600
* Similar project (but split-flap): https://www.instructables.com/Split-Flap-Display-3D-Printed-Modular-Compact-Encl/

General links:
* ESP32 info: https://www.espboards.dev/esp32/esp32-s3-super-mini/
* DC-DC converters: https://labitat.dk/wiki/Small_DC-DC_converters

Code:
* OTA updating on esp32: https://randomnerdtutorials.com/esp32-ota-elegantota-arduino/
* Save data on esp32 (e.g. wifi creds): https://randomnerdtutorials.com/esp32-save-data-permanently-preferences/
* Button libray (debouncing + long press): https://github.com/Dlloydev/Toggle

Questions
* Find out if things should run on 3,3v or 5v?
  * ESP32 is 3,3v
  * Does the stepper driver board work with 3,3v signals from the esp32?
* Which magnets to use?

BOM:
* Stepper motors (+ drivers) 28BYJ-48
* ESP32
* Decoupling capacitors...
* Maybe a solonoid for a colon between hours and minutes
* Libricant for pla plastic...
* Homing
  * Rotation encoder: AS5600
  * Digital hall effect sensor: A3144
* RTC (real time clock module)
* Bearings
* GPIO expanders
* USB power plug
  * [1](https://www.aliexpress.com/item/1005007469640237.html?spm=a2g0o.detail.pcDetailTopMoreOtherSeller.3.14c1NRmaNRma03&gps-id=pcDetailTopMoreOtherSeller&scm=1007.40050.354490.0&scm_id=1007.40050.354490.0&scm-url=1007.40050.354490.0&pvid=cad99e90-2de0-4d9d-87f9-b66c6163efc4&_t=gps-id:pcDetailTopMoreOtherSeller,scm-url:1007.40050.354490.0,pvid:cad99e90-2de0-4d9d-87f9-b66c6163efc4,tpp_buckets:668%232846%238115%232000&pdp_ext_f=%7B%22order%22%3A%223360%22%2C%22eval%22%3A%221%22%2C%22sceneId%22%3A%2230050%22%7D&pdp_npi=6%40dis%21DKK%2117.51%2116.92%21%21%2119.26%2118.61%21%40211b815c17560245860435484e9e3d%2112000040884196834%21rec%21DK%21858008885%21XZ%211%210%21n_tag%3A-29919%3Bd%3A4fe2ad44%3Bm03_new_user%3A-29895&utparam-url=scene%3ApcDetailTopMoreOtherSeller%7Cquery_from%3A%7Cx_object_id%3A1005007469640237%7C_p_origin_prod%3A) or [2](https://www.aliexpress.com/item/1005007469691687.html?spm=a2g0o.detail.pcDetailTopMoreOtherSeller.2.14c1NRmaNRma03&gps-id=pcDetailTopMoreOtherSeller&scm=1007.40050.354490.0&scm_id=1007.40050.354490.0&scm-url=1007.40050.354490.0&pvid=cad99e90-2de0-4d9d-87f9-b66c6163efc4&_t=gps-id:pcDetailTopMoreOtherSeller,scm-url:1007.40050.354490.0,pvid:cad99e90-2de0-4d9d-87f9-b66c6163efc4,tpp_buckets:668%232846%238115%232000&pdp_ext_f=%7B%22order%22%3A%223160%22%2C%22eval%22%3A%221%22%2C%22sceneId%22%3A%2230050%22%7D&pdp_npi=6%40dis%21DKK%2118.10%2117.51%21%21%2119.91%2119.26%21%40211b815c17560245860435484e9e3d%2112000040884443896%21rec%21DK%21858008885%21XZ%211%210%21n_tag%3A-29919%3Bd%3A4fe2ad44%3Bm03_new_user%3A-29895&utparam-url=scene%3ApcDetailTopMoreOtherSeller%7Cquery_from%3A%7Cx_object_id%3A1005007469691687%7C_p_origin_prod%3A)
* [Wires](https://www.aliexpress.com/item/1005009726416788.html?spm=a2g0o.productlist.main.1.74485948vayqUI&algo_pvid=74b9c5d4-6a54-4f65-95c4-5b20561bb286&algo_exp_id=74b9c5d4-6a54-4f65-95c4-5b20561bb286-0&pdp_ext_f=%7B%22order%22%3A%223%22%2C%22eval%22%3A%221%22%7D&pdp_npi=6%40dis%21DKK%2178.63%2178.63%21%21%2186.16%2186.16%21%40210384b917561099247654445efcc8%2112000049961205943%21sea%21DK%21858008885%21X%211%210%21n_tag%3A-29919%3Bd%3A5a7d78db%3Bm03_new_user%3A-29895&curPageLogUid=kVRieGzlC4FL&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005009726416788%7C_p_origin_prod%3A)
* Jst xh connectors + crimping tool
  * [Set](https://www.aliexpress.com/item/4001142557350.html?spm=a2g0o.productlist.main.10.d60a312cqoQxDZ&algo_pvid=a335f70c-9119-48f6-942a-d04c84a08be3&algo_exp_id=a335f70c-9119-48f6-942a-d04c84a08be3-9&pdp_ext_f=%7B%22order%22%3A%2222%22%2C%22eval%22%3A%221%22%7D&pdp_npi=6%40dis%21DKK%2178.99%2150.55%21%21%2186.56%2155.40%21%4021038df617561097007516462ec761%2110000014882411470%21sea%21DK%21858008885%21X%211%210%21n_tag%3A-29919%3Bd%3A5a7d78db%3Bm03_new_user%3A-29895&curPageLogUid=jYMhtkVZFTlC&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A4001142557350%7C_p_origin_prod%3A)
* Springs (if magnets doesn't work): [springs](https://www.aliexpress.com/item/1005002799003214.html?spm=a2g0o.productlist.main.22.125dN0lgN0lgGi&aem_p4p_detail=20250902224506153727788683150008693632&algo_pvid=bea3e3cc-23bd-4237-80b5-d5888984e565&algo_exp_id=bea3e3cc-23bd-4237-80b5-d5888984e565-19&pdp_ext_f=%7B%22order%22%3A%22263%22%2C%22eval%22%3A%221%22%7D&pdp_npi=6%40dis%21DKK%2127.24%2125.66%21%21%214.14%213.90%21%40211b612817568783061672256e35f8%2112000022237298711%21sea%21DK%21858008885%21X%211%210%21n_tag%3A-29919%3Bd%3A5a7d78db%3Bm03_new_user%3A-29895&curPageLogUid=KnHRUch3yMAM&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005002799003214%7C_p_origin_prod%3A&search_p4p_id=20250902224506153727788683150008693632_5)