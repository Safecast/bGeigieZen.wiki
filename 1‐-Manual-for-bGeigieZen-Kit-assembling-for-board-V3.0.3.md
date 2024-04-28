Manual for bGeigieZen Kit assembling for board V3.0.3


# General:

The kit is an excellent tool for DIY learning. Assembly can take as little as 15-30 minutes, depending on your level of skill and experience with electronics. 

Current board version V3.x.x is for firmware 3.x.x. And works with M5StackCore(gray only power up from the power switch. M5StackCore Black can be used but need to have the switch on AND the power button on the M5Stack core pressed), M5StackCore2 and M5Stack AWS.

As with any project, take the time to prepare by gathering the necessary tools, clearing space, reading the manual, and turning off distractions before you start.

**WARNINGS:**

- The temperature of the soldering iron should be about 200–350 degrees Celsius (400–650 degrees Fahrenheit).

- Smoke from solder is dangerous for your health, so work in a well-ventilated area.

- Wear safety glasses when cutting off leads.

- Do not puncture the Li-Po battery.

- Be gentle with the kit. Some components are fragile. For example, it's possible to inadvertently break the wire leads from the battery.

**TOOLS NEEDED:**

- Nippers (for cutting pin headers)

- Solder iron (fine tip) 

- Solder (60/40)

- Hex-/ Allen-key 2.5 mm (for M3 screws)

- Power to heat the solder iron.

- Screwdrivers (small flat-head and a Phillips-head)

**OPTIONAL PARTS:**

- USB-C cable for programming/charging

- IPA (isopropyl alcohol) for cleaning up the flux from the soldering.

**BEFORE YOU START:**

Note that the LND\_7317 pancake sensor is very delicate. It has a thin mica covering on one face, inside which there is a partial vacuum. The mica is easily punctured. Should this occur, it will damage the tube irreparably. We recommend that you leave the pancake sensor in the box until you're ready to attach it.

**IMPORTANT:** 

Some kits are provided with a protective mesh screen already attached. Check the sensor in your kit now before you begin building. If the protective mesh screen has not yet been attached, please complete section…

![](https://lh7-us.googleusercontent.com/ihWrwwfUy4qVAyzgNzYxVQLSTKsz0lxDV-x8kt0MNpB42wbXNxUw-DBT-pHW3ZW06A8E89grLTuzVHRtePbKGS38ji5JIrc4o4MNJAeWH6-X3QaUHMHeCZhgQnugOOqCkbbT1J-aldQDQpsK41SGCg)

NOTE: This step is only necessary in cases where the sensor provided in the kit does not already have the screen mesh attached.

The copper mesh cover should be attached to the pancake sensor so that it protects the membrane. We've found that a thin coat of clear acrylic nail polish carefully applied to the edge of the mesh works well as an adhesive. It can also easily be removed later if needed by using nail polish remover.

Use clear nail polish or "nail top coat," without glitter or other anything like that in it. Only a thin coat is needed. You should apply it to the edge of the mesh because it's easier to handle than the sensor. Carefully position it on the sensor as shown in the photo, and press down on it lightly with your finger for a minute or so until the polish starts to set. Let it dry for about 5 minutes.


# Index:

[**General: ****1**](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.ev6y6ceeuvzf)

[**Index: ****3**](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.nk2bk7a29qoi)

[● Parts check: 3](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.fdeut4am0d3)

[● Remove the backplate of the M5Stack: 4](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.3dptvovfx7ou)

[● Basic solder instructions: 5](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.4rbhq2jkl9o6)

[● Solder the board with pins only. 5](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.6zfsmga3i84g)

[● Prepare the next group of parts to be soldered (see picture below for the parts): 10](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.1g2hc7z39on)

[● Prepare tube: 15](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.11pfw7ylkz7g)

[● Connecting the cathode of the tube to the safepulse. 19](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.34m3u6hiq31y)

[● Case Preparation: 20](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.sgk3eq7iwwa4)

[● Case closure checks: 21](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.ccq39eqev3t)

[Software install/M5Burner 22](https://docs.google.com/document/d/12TYUaHMUvgCJ3pYCgbkrjyNs0sRlNbS_9Z76aBY7TlU/edit#heading=h.zceocfr621qi)


##

# Kit assembling

## Hardware bGeigieZen

- ### **Parts check:**

* Check if all correct parts and the correct counts are there.

* All parts in picture below except the Pelican 1015 micro case, inner rubber liner, battery, and wireless charging pad.

![](https://lh7-us.googleusercontent.com/BRuGi0n----oFyeG_LuVq4aIfcn70L92z5B4xuGK1FxgRacYdWUA4w7eMi_11W5KSKUf_pKYnxzUga5ZRcbNHvLpA9JA_e31sK7tR74GHLcH_qdz3b2PS8Qn_JgMeW0qz6GxZKFKJwdNWsc9C_rgcA)

- M5StackCore(grey), Core2 and AWS versions can be used.

.

- ### **Remove the backplate of the M5Stack:**

![M5Stack Grey - moduł deweloperski z czujnikiem 9-osiowym - ESP32](https://lh7-us.googleusercontent.com/PsNKrPtpOJtANITo9rOqXB4BPeOyhq-CScGtZtqPY_xHkmB6Zz2QBa8Q0rjQbmDctBYRMsSkSltM2CMH-8bHEGur4VnAk15v1Y43Oz3sQQkJU_4akHGrDVWYno_q5WwamY2ZpkFfssaLjioReTLomA "M5Stack Grey - moduł deweloperski z czujnikiem 9-osiowym - ESP32")Picture Core1 (2 Hexagon socket countersunk head M3 screws)\
![](https://lh7-us.googleusercontent.com/orylP9mqnWa1nk9CBLi11_Ip1K-bRX6xZGA7QM4DfnjW8bk1o5T2vw88oJguNX2DNRev8DhjCQU8wdRnV_AlJ-yNo9v1zrrlopNcUVrppefqReAr800TlwBHoybo9zWp1TcWnvvioQoIv2QsjaZ16g)Picture Core 2 (4 Hexagon socket countersunk head M3 screws)\
![](https://lh7-us.googleusercontent.com/05p-KbK2gdMs5I72-Pc_mEpNV6sAjpD8t8OSjD1XfMmI-8YbrMILjva-avnEoz53XurhJarYbQoKI4qLgakKNWNKGpxyx9YyAdEW7jUYC2PeOPeIPpx0L421UXFoZWiXKG2MuV3XOTDh3jFTOHeeXQ)Picture Core AWS (4 Hexagon socket countersunk head M3 screws)

- Turn M5Stack upside down.

![](https://lh7-us.googleusercontent.com/58PhwjxExkdkA14-PNYuuM95YaSPX_5b4j1EEDL2iUkUEcBooMg2kMYQ-VyaKzMCfcYrYie-3l8Ik0LQLvbfrVsQweviShp6USp_PFetRPKLJj6sJybxfkPX-24qeC63VM4iC473tSi8j3kz4bKmNA)

Loosen the  hex screws with the hex key.

Locate the “screwdriver hole”![](https://lh7-us.googleusercontent.com/4dIXILUqa7C9QNRaACTdqGMXwiS4VKrBtEGKu5AS01qyKW7Hr1PE9D6Pr3jabVk38gQPwQOsOcIocLzTZcmizUL_uZjaJwtetvOeBrImQSV7m4QHcar_TvbPzlxLDMEmv4rMbqYu8I-fer4jW_qMEA)

Put flat head screwdriver in the hole and rotate the screwdriver. The M5Stack will split.

![](https://lh7-us.googleusercontent.com/CnHDcI0m1IT4w1YXCoqTNiwojC9wQp2IKvggO6SArmlDdkGrKRnuoj_46WPXP-8Xn8yQX_P12JAg1SmGyfW05o1rEJgHHbu3eo5TxwG3KKVLUe7G091Ycq2Fczh_-TT9_LOYEb5Hee1VJCLi8g16mQ)

Remove the backplate.

![](https://lh7-us.googleusercontent.com/owMMOSyhbLHhSVQ5dI7GYsEwQx3Rl3732yFNkIjfaIsSNRBQ1QxYrH54HGIOTJbOXk3P1YP3WIpwvyfLzCMwJ7xP-YnCHQ3dQn5Osfmc-JYtbQGLB-3aWEaAHTX0J1DiYQWNKVavep0QJS0A8-am3Q)

Note: the backplate and the hex-screws won't be needed for this project.

- ### **Basic solder instructions:**

- Solder instructions video link.

- First one pin align correct and then the rest of the pins.

- Ground pins require longer heating to let the solder flow correctly.

- First solder on the tip, then touch the pin and area.

- Then add more solder till correct shape of the solder and pin (pictures)

* ### **Solder the board with pins only.** 

  - Start with 2×15 pin connector

    - Place board with top up. 

    - Place the 2×15 pin connector in the holes. 

    - Turn the board around while holding the 2×15 pin header. 

    - Solder only one corner pin.![](https://lh7-us.googleusercontent.com/FiaTXmYrevuJxIf4X3Y3i3JaOwasbCqGvWBEXF_UX5gsaMEcVzOrRYzCI8K0xkdTVXSmi9gCu25KUl8Jh-OwkJSmzlbuQp3-BKe0FQzbuIkMc_WodSgw_tV0w8o9Kg3zHjTZ1-NO1uxV-bsi9YuHiA)

    - Check if alignment is correct. Solder last pin.

    - ![](https://lh7-us.googleusercontent.com/lZoXxGQztIfoUi1u7ctJPaiDNourkXh2bvzJbmREaNS1exuZSd4Lvq-vjR6ltkgDri9tew6a4Fp9xBPJWTdLuJ4pTPu7o_ed6wdO_Qqq6TrFg_v1lS1aPANBoEV2jM7kOS3A4n-vwox1Ur4ks6OMBA)

    - Solder the between pins one by one.

    - Split the 40pin 2.54 pitch pin header into smaller parts. See picture below:![](https://lh7-us.googleusercontent.com/LRwobt5NspjwOREhZAgr79dZz3zPnLa5ZAoWP8j_c1ORWOJi1882ues4UcCZzVrUuR1Y9be3ZR47vuW3cULagohVtl_gtCy2VHbHsIn1ujotwbdmMDF03qH-vH-mOOH2ByxQK1y1o9Hl_rIjOKc2KQ)

- Keep the board with the bottom up. 

- Place the 1×3 pin header in the safepulse or the Irover holes. Hold the board and turn it over. Solder one pin. 

- ![](https://lh7-us.googleusercontent.com/fHH5wMrYssnodYwT0qYzHzF5h_D4MOAO_7ZOG0-VpkF7DtOoRvSQ-Qdmg-39pCbKJIo1vgNpPIgBqoX9aZvZshJWq7Kt7-JlJ7rw3V9086F0WNdOTDK_yLcQrHRFZsqzuLtV_n63IA0kZOF0fP7zGg)

- Check alignment (needs to be 90 degree with the board). Picture needed. If alignment is good, solder the rest of the pins.

-

- Turn the board with the bottom up again. Place the 1×2 pin header for the safepulse (not for the Irover):![](https://lh7-us.googleusercontent.com/00Ydy5mzID6dWL0GmF-QjangA3-u0ZeAdRgquwB03Tvy9acKyLft3rljyiiLM1HWqb4KltYX4flFF40YdwQKy3-EHtHxFe8PYK3WPebW-ZgRCU5SpE4Xb6kQ2KCmkBsaEOnORr3wF2l9ojLhFvPBDA)

- Turn the board with the top-up.

- Place the 6 pins pin header for the GPS

- Flip the board while holding the pin header for the GPS

- Solder one pin of the 6 pin header.![](https://lh7-us.googleusercontent.com/wujdGH2YCVgXB-88KPJBUE3_E6ZJblmF52f4SJ9qBnsKFFOvNmHS5L3ekuS3CkUJcPUaKAHOgqCo14rbwEGcYOCjRVbhNOvv9F10iR8krZyGvAMEAWiMkoCsHcvESAfN7NOfVCPVOjDziT87cHOV-w)

- Check if the header is placed correctly.

- ![](https://lh7-us.googleusercontent.com/qSa79t01QyBn3sFSgZN2zPQCwmBtZdcagXN01uX21PffLHrh2v_3TNsznFfAJRhC5464WPOQML90ndjw2rYoS9JnX5JIqfPwNjAReQUuyi8qgfvpDfsP0veb8h7gt16KX6jFYNndIec-k6XzYclTrw)

- Solder the rest of the pins

- After soldering the pins, flip to board to the top side up.

- Insert the single pins (6) for the 4056 charger in the holes (do not solder yet)

- ![](https://lh7-us.googleusercontent.com/kw85QNbcL3cjWV0R20Xj-JcCEy2YkoAbMoXtxC8Gq9qGcGOfOzuLvmLFe0YngTtPSO9AsdwEGEwoUBGfUCRM_CXj1FusA921pKyfps8TE2rEiupswsLX_2W3CSyFvh8O6m01HJe9rRejEuGzKueQSg)

* Place the 4056 charger on the pins

* ![](https://lh7-us.googleusercontent.com/1l58gzBpkXM3s2WTqCZjboig3Fj1X1OdSbgLcBBBLa5kLnIhNHv4h-EYP8U9m9l9pWZveclVcUltEgU3X2nQjezWJJOlHtBTL0ZY2SlRG5mlKRIGUE6nJzQpqG9BoQcHfrwyeajxG7gGY68xixIPSg)

* Solder 6 pins of the 4056  

* ![](https://lh7-us.googleusercontent.com/qHazGGM1NlkHPcXgMjWM4sYeazmBprbG6Mj7UmhXQFdx2qEETOStP_42U-6kNUS9KZhoMuPtl6l33rAFjLwG1efd0nm2YussoUn9BxQrvqFDRkf82b9onzVjyQv1PfJ43YmYpG7IxFNRU4p5e86-4Q)

* Hold the 4056 board and the main board and flip it bottom side up

* Solder the bottom pins of the 4056

![](https://lh7-us.googleusercontent.com/frE-u_TRSyXffjZ1pzkcqoUV_76BLcZXg5Ohmau5-viXD1xq0bn_CFtQ6xBV9QxboB0TFE_229vLmT3lFOd-HC9QD3_K8uQUpbA0TC61lFZsKZf621DhshdeVX1KOJ64XE1QXP5nsAJ6WtYDdYkkHw)

- ### **Prepare the next group of parts to be soldered (see picture below for the parts):**

- ![](https://lh7-us.googleusercontent.com/BBCGmjkAu6vigJMM3aTNaZMyo_aY5E-1j0m2BUSaErhlU4aepDhsiyg8v91kMJwlTb-WBjr4yre4KPi2ZrYybNmkoQmmcDrpUcyEgd31PcCkLirTS_GHqE7xtk6JEWwb9R1YPmLFgzvfpVmQo-DY8Q)

* Install the Safepulse![](https://lh7-us.googleusercontent.com/n_1zsi6aJFD1xeeBSVFWSnWNsj8luYqhfcRK5M3t2mnCHJXfITgUgtuHVZvkbVpQ1m8a7VAxJGUqrHNRhrF3PpaOgvO0RGkeTwtedaSv8ZoD9pMjp7AgIyud6kux-Il5Pt4UZlXeEv8mhyWdQI6mIQ)

* Solder the pins of the Safepulse![](https://lh7-us.googleusercontent.com/ETM268gwh6pl3LcTKusGSo9YQNE-_jdBsir50100ZnnKxjKE0tVXRUeBwPKNqpN-BsE5z4mBeUYCantPNQBaLKRxiKXLbH63e6VOK2spuGFullghXMC06L4bZrmnZO_TMJbi2kF8Y_s88C2XYMG2Kg)

* Solder  the wire for the connector of the anode (red). First strip, then put though the hole and then solder.

![](https://lh7-us.googleusercontent.com/qK3ZxHH20IMrrTdyge9Rq-d2AehKXWgm2b2_xmpGIYwy3HkmaKffUu_TnEhakWRIPmhrml43mdMOV4f1zdp2es96AEpxwVG7A6P55rJ3wUKjtgIUJ808irkXlKqCZLbQho6Cp_HP3J2QxII49Ed10g)

- Put the board with the top side up.

- Cut the square white 3M double-sided tape in half.![](https://lh7-us.googleusercontent.com/jmN9mamTmEeAQ6L2NhEBHt4o9PktGTd7h1rYuKdX588Zzj0P29hd7NXvQf8QGU23KsNbdvs7X62O9WjGbcq7PSQGH6o7xHginBqRhgzQOrhMaGwTGyKixZEc87hrjya9kRrr6Nixa0RUSBwbAAhsjQ)

- Remove two sides of the protection of the tape and stick in side on the GPS module.

![](https://lh7-us.googleusercontent.com/VHCCZEufdGP_OUJZsD6snx8UR2gpol61081mGQMQlwiydKweKzuJzPHA0XYG7x_UP9njSV1BYcFXfqklTr1GOHRoRMnQH38ztcwZ0ey60UnRjQtZ8SidH_DQdKr_dCdMmqPfZZxk-Lgysely6tI7yQ)

- Remove from the other part of the double-sided tape, only one side, and stick that on the sticky part of the first part of the tape. That way, the height of the double-sided tape is “perfect”.![](https://lh7-us.googleusercontent.com/ffwSqA_-24VuF5MfV0RZ_KHPUl0QYCamqrc5CVxtszvT6ScfWbqCLv7BDr5gae01_OFSkCcrAFkmYI0pKZ_nwQE-4dQcE61joveD0Nbni34Hs7HxQXm4SOm82uPaQARSQkcbrOO3URm1WyTt2nDBEg)

* Place the GPS module over the pin header and check the alignment. 

![](https://lh7-us.googleusercontent.com/-yplZiZRtOr85z2BAYqW2J8a2TzZjroTZUKOjXWXIKVU0hB-a8yayCucD6egcsK_bBaB3MVEpjmNnJqi8i-a6UC29HHNR12HsEhLQqbKhyRR9-ypNnqG4UU1izQ2rtttjleW7pq9j1u9cDVUU0d4fw)

- Heat up the pins and the GPS module pads very well. The pads on the GPS module do not easily flow the solder with flux.

![](https://lh7-us.googleusercontent.com/D6vIDrgt4G6wdrzROsUzxlFf_CIERe-mEL_dSrfsQnFfft3U2hP2w0-oeSlWIXEcfrvna7KL_Ug8aWfzlDAT7wBEJcNySm1LBJCiqN48vaSw3JXAZNq-SZJUpNRyv_1luPvxxqyR_YPtfXxldPU8Fg)

- Solder the pins well. And check thoroughly if all are well done.!!

![](https://lh7-us.googleusercontent.com/7z8pLWiIOK8jUZ6DGh3sjJ6l4T7v9CcVMhWJrLHYdTX9mzWjuZzcjEzjqg8-cySgMFKgdzpkdRJVcn_vG3oiAA333-QthJUtUorg7UosxCR4aOESCSP2CbAx7zR2s58I1b299S1yy35xa9VcV-aADg)

- Install the switch on the top of the board:

- ![](https://lh7-us.googleusercontent.com/i533pjMJz7P-48Jg7qTY6yMdrNLy4Ah9EipCBRA1L1P5DDiTDZzjky8cBf-VXKnmmXggTSd-FmtuJz51XlqiV4LtJR0gI1BTpLbHwrOlszqQFi36jb8REdy2PFRK4rTEBhVwfiG2fOv8MfrWbROIBg)

- Flip the board over and solder one pin for the 3 smaller pins first. Check the alignment of the switch

- Solder the remaining two small pins. Then solder the two big outer pins (they need a lot of heating time and a lot of solder) **BE CAREFUL, THE METAL PART OF THE SWITCH WILL BE VERY HOT!!**.

- ![](https://lh7-us.googleusercontent.com/LBvvUEPOqHFB42qMxAVSVI2ni_WIjrHOVPDHdbSM7irAAcxDLx0SF3p_LcpqHpV9IE5cIK2mWBcTFTPdaHhN5N7Lxo5ckwSkKENcZLgDPaAxP2qk_Psyru5mB5fKwLp2xehpzNudS-_s-R90Y8RMAg)

- ![](https://lh7-us.googleusercontent.com/DG8RPQMlgrT73nBDLdgFIEqwu1vyaJxDMQOpbd860i9hKDFF7j7HL6E1ckfd_G2UIaRhH5WlHvcJt9RUG6i8VANgxfzGk94CdRXyaRlAHJguEv0BHw3QtSGJCdotTN2R7KeR-dEwzoVK48oKMmNwEQ)

- Set the switch in the OFF position

- ![](https://lh7-us.googleusercontent.com/uLkVtEir-DZzgQ1owPTPOblPXuKI7M9EOVa8dSY0rfnN9cF6W6QqwQufifP2aANgiv25FpEfkVTbCLHVqJ9_tKthKyhJWL2OeMp-XLEeZc5LH0l_CWnMx05Q6R-teD8BrMRfcDlqHgdKSYKOlQwcXA)

- Place the battery holder clip in the holes. With protected batteries, use the left holes. With unprotected (not advisable but up to you to use them) use the right holes. See picture below. 

- Solder one pin (of the three pins) only and check alignment of the battery holder on the top side of the board. You need a lot of heat to get a good solder connection and  **BE CAREFUL, THE BATTER HOLDER WILL BE VERY HOT!!**.

- ![](https://lh7-us.googleusercontent.com/aYGWLu6wth1hcU7kbselZva36kc3DBsn3XT843CbKhyZwJDgahHb_L5qyvKevPWtEl0ZgDMLsZXk7aVUpbGXuQZA-ZKPc-J0h4VayVABfx0zIEeWBNW23LBvFVR2gshOFgGzW7mhwX9FGyn53xmoZA)

- The flat bottom of the holder should be touching the board.

- ![](https://lh7-us.googleusercontent.com/VnOqK2eRn7p_7-4-sC7xmMfaXfU2vu6aX40mmulr2i6Hum-S1lxWzQxx8uUtL9KZP2vOfPGxmCrsnt3BR4P1FZCKtI42ggDi04S4eXbT5LF02PuvL99qnvMt75vwGDYjSwXzpCfl0G9XrTcbeCNHCg)

- solder the other pins of the battery holder,

- Solder other battery holder. Again, one pin first and check alignment, then solder the other two pins to the board.

- ![](https://lh7-us.googleusercontent.com/dSkLMNR6FMYnUV4OLENsCpYKzSbzXWbO_yduWUFL8wi6v-JY734o1cT1XfoSQCuCeyoFjQOQyu2IOlYRkCvsWQ4Qn4VmH4TG8CEmHl2Rj_J7M6ShIOg1V7ORqnGjbUpG0m_WKX1bThvHxkVv7YZxYw)

* Place the grove (white) connector and solder it in place after checking the alignment.

* ![](https://lh7-us.googleusercontent.com/R9bIhnHzqnIISUy8Pbm_50NsQiYkGnAykrA46EJNvmDfc5rjNnq8rn1NxVN5pHLj2FZDW33tH8kAQsxRM5DJWIR2rnWI5HDlVo7DtQ6VuuP46gFIA1Yx_8QIVCJ4SRIgU2fgijX1N-pGbuyOXsKjCg)

- ### **Prepare tube:**

- **BE ALWAYS CAREFUL WHERE YOU PLACE THE TUBE WHEN THE GRID TOUCHES SOMETHING THE MIRA IS VERY FRAGILE AND CAN EASILY BE PUNCTURE**

- Remove yellow part from round 3M sticker.

![](https://lh7-us.googleusercontent.com/eUZwKQxXazjsB0fXlU9j4MOeTEuhxONm9tTUw3uLt7BQrmneuVUEa1gXQMXLbxYP81jfYT3vQwz6c1A_7HnaJacKai4c9LMk9sOpW7R5ltekY0GSQvvyEtKaru86pmu9zLkfYs5YZxVwtvLW33Q0wQ)

- Place and press firmly on the backside of the tube.

![](https://lh7-us.googleusercontent.com/KL52R55Pktw3aU_YUUilX1nu8Otglmu3Vc3448GrpgFvsbp1YTjZl5xsOxEkn95Qepm7VOlgiFpdQLyC6967wlCr1dXiHAjlxo8TvyBamTi0UIvgqTpOOgeAYCZoxxuklMt0uMqLSEB7-2N9iT6GTg)

- Remove the backside of the protected gray rubber/foam for the tube. And wrap it around the tube according to the pictures below. Leave the edge about 2 mm from the tube, so when the tube is placed into the black or yellow rubber lining, the rubber will be flushed against the gray proceed foam.

![](https://lh7-us.googleusercontent.com/mjjPj0JAiANoAG61rn03E_uLpMxr967LGHdsc2LEKNiSHVFTrHj6dgSmx85ufKcTLMuuYWwB83125BOl3CS3gtA-e4U2oiLl_x_wb7jmNcOUlFSFo5kLgShN1i8S3dPLmq0XWU-bUaPRP5Qb0m1wyQ)

- Remove yellow part from rectangle 3M sticker.

![](https://lh7-us.googleusercontent.com/wuZdfu4F6qkjkCO8mr_ZIsdDZRrypkpSWAHf_UBYJlDEF7nKEW9dnk5Kn7AZoQDvifQm_Q15UWsLItERq5xr6FJris2jOOpuk72OJyOGJ_VPXAeFUUeGBvoRSgEVotpRzmFg7xQeKsp99MjIVK6l-Q)

- Place and press firmly on the place in the picture below. Be sure the two holes on the board are not covered.

****![](https://lh7-us.googleusercontent.com/LAn7hsgDGkTrp-rN2oM4BTcx6RF_16-EBLdfdBoMu04TlRkccDuKN-5U00isAYW8zeoCSUUyydYTretg3edqNNaiDaQqksInZZu4VfNBJJkfMU6KsxWhD3DnSESnrI7jw9p4WdN1yxaxppVsPBUaxQ)****

**DO NOT TAKE THE RED PARTS OF THE STICKER OFF YET** (that will be later when the tube in placed correctly.)

- Place the tube with the grid down into the case.

![](https://lh7-us.googleusercontent.com/ldMiltPDHYO2V2GWrBvRugjGmVxHtSmawCEKTHImIKmuIxqG9yegcn4Wft0rf-SvlTrgKO6voaEGdeZi6Sr8OTreEJw3EfUjpt-9YYQfSNbPaJs9YOI3XH9lrx0ifHi-hhEQNvMHKBOJ0aLuf_LEoQ)

- Confirm the placement is correct.

![](https://lh7-us.googleusercontent.com/zxHoHW8oR47IfFQGd4m8K3NHM8EjZRvVZZFbbrEj9zVu6_F0LcZWwul9ZRC-USPRrW2sKgB0-RxuuqlEDzaNyxV3mOBqUKxBpN-o6hr8Rhit0DFm1qPq0kzpE7D_OgWAfWQOZAAMXCx_lzQfamsRPQ)

- Put the M3 15 mm screws for mounting the M5StackCore module (display and MPU) in the holes and tighten them. **DO NOT TIGHTEN THEM TOO MUCH. THE DISPLAY CAN BREAK IF THE SCREWS ARE PUNCTURING THE DISPLAY!!**

![](https://lh7-us.googleusercontent.com/WP2d8qJVn8npDUBdEzS8zonZDszNNllnNXvJkG1Xygxikd1LklHv6-1kYGQEZLZBEyC797dWa-82aubf5xvPPlPHS2ncymJ3ntgrKjHEyRvrEUvUpcywA4P01GuR1WNOtru38kQvX7rG3I5dP-AN1Q)

- Remove the rounded and rectangular red protected tape from the tube and the board.

![](https://lh7-us.googleusercontent.com/tAK9qbu4vTl_6KCxLbJu9_AANUIv3DeRWeVOrxRfH7h9aJ5P6FKonqMPMY-88JpDOuCYKPYZWiGyWLNShashFfgQjTBOiqe6wLwtY_jvZM8IowfoPixESyP7Us1-VNumkrm0Q2x7ORUKt7uI9GNLVQ)

![](https://lh7-us.googleusercontent.com/SeLXZUTQzjMs7smVBz3Az5jQDWGq75y_BH8EjuYFZ4GQYIbLuS31pnlkzQyVp699nUJLmytXjcTAP_dOzsDQNG-cOc7h0LXzB6m0nMr2PYjzasrOHloMIIUzigYBqqEGbLl7YQf5xy345hkBQtodSw)

- Without moving the tube i the case, place the board in the case and press firmly.

![](https://lh7-us.googleusercontent.com/G66MVgr6tBkYeWhDtExyTI_L4F9WMSn640mJmD7ZAaIlbnbtqZ4Vf7Qztuv1qmLghT5n9heGG3fPgJpnkV4iSTNxBhA8g_ddotIqES7zzv95IV7D42pt10uyHH2jGdg6_CFXBwQ35yYs3S45UwpaXw)

- Confirm that the top of the rubber liner is 2 mm above the board.

![](https://lh7-us.googleusercontent.com/C3TSucTJMQ4HlVzKCvCAo1qTm1jFV6st0OQtBdpIO0KqM_XzPXgDkOO-MejxJfN_PiPxOHiKHkOXZoHE0XAxawhLGCFdxxEhH9MN-JUoMH48WtsMhXuRgKelymnwl2deVPF26PJTE2La2-iZ-_HKqQ)

- The bottom of the case should like this.

![](https://lh7-us.googleusercontent.com/5i5UaE38h7uqoGZR7-8WeKyI7hSdiszNKt5b5nk4e9-QEvsCA7DLfIcluM2Bm1PSf5m0Ba22l_JJizO78lWG5EJ4smL2d7xZk1a2eB99OsB6PohLIxMdTNaZsWuBjs1YkWvYmF8RaTW-1_QoRqe1yQ)

- ### **Connecting the cathode of the tube to the safepulse.**

- Prepare the “ground” cathode wire of the tube.

![](https://lh7-us.googleusercontent.com/dSrNaahtTEcIaUVLM7e4PtXXUWcn4yqpejqNBlqIMnINke7sCNFoZ_u3o4VJSgCccIOKeYnD7u_qb44_jBXy0xWhPAIhk0tSTabQd506M00430oBmsL2MRiEuL6WXOFkeTm5Q3iirQ1AAkh-kxFF9g)

![](https://lh7-us.googleusercontent.com/Qx-NYOYzUTjiBxPsFBwtldMroVoB0zTcgwp2Pj7duYDvjqQ31VOGTm2LgiP-zMbpdwXArbtpjo-vcH6d7RrslUE2jBL0perz988NsMOjI233syj19JFL6r90or3PSjdSKNylt0eZz2p1ewOcRXbX6w)

Add the yellow high voltage warning sticker

![](https://lh7-us.googleusercontent.com/dcfpAnBP0_6gOm_ukZz8d--FOu938t-U-5R2EmP0FxAqP22I5DZCgDiT276_5eMOnFBr1k3IrVYHTMIdTRTPx1wmHac-jl18PKUG3jp9MDTwt6G9cx7neRGgxvu6S7ea3-Tthf39uravIFxX-1zxFQ)

- Connect the anode connector (red wire) with the anode of the tube

* SD Card insert

![](https://lh7-us.googleusercontent.com/DEd1tWdPIOHC2NSWz8bpzvE9feTtaatE_CJsFZ3hWOQ3dnmYWR_rgXxEZO7ai_vGW3qLD-B41ljvY9bXllcCtYGu4QyK9qHKIeFcBuqFzWcAVmp8q7yP4ipDt8MnAEpOQ59uBL0OyExRJNumK6N1WA) ![](https://lh7-us.googleusercontent.com/oiPRgGzCrvgJcgamQc7RBprQxTF5I3TD9Q4KAvhZb3JDuN-yn8Ba513tBPLScTcbQDHukfuyrQbmaNin6x-Srxs_H_0kXM9C3_ja9PJFFHwMjTPRgDe6noPpDQHeMPOBA3rZsU0jCOIafKGWV-WZ9A)

- ### **Case Preparation:**

  - Cut a small hole for USB-C connector of the QI receiver to go through.

  - Take backside of Safecast black sticker off and place it over the bottom top part of the QI changer (see Picture)

  - ![](https://lh7-us.googleusercontent.com/7UV220VwYtFNVrKsDG7HlcDmUwgAouxT1XZXPd-Ud_usqiLWQnwBe0loQIUCsci5bDJnEvuIaqxyizXgfduEIqhJb_G3ZzdCMwl43J0L2iEdwnsSxPevZcHiB8c3nPqAzNi-sAN_SL9IyW94Hyof-Q)

  - ![](https://lh7-us.googleusercontent.com/tY7HLtk1d3LKT38c7fVM2fHufwAhXuCyVQu6Mw97ZKyvST8RQZZpWxjn-c9lQMFd8pqgiaKMVhZF3d2tWNC6o5EZLZ5wYokXlOoUgT6-tcTFIxuMy1PNkqIvCnUmFaR2j51zIRybgB4xS--c8OfN0A)

  - ![](https://lh7-us.googleusercontent.com/ThdNlTc8v1cUeZot9peaZEA_veSymrr9F8yclE-9tEq2yd1_c6UhLffTY9ewKfgJOS8kbN9OO5wCpiOmZgwlHAicrIVO0ZpPJrQiutwlrh4Lvv6oE9OOlyPm-jjhqRHAqsn53kaJx2YKc5vS81N3tg)

  - Add a protected piece of tape on the + side of the battery holder. To prevent a short if the bGeigieZen is placed on it’s side on a metal conducting surface.

![](https://lh7-us.googleusercontent.com/CI3YJyhNhkylBNKWt4SCNbHY0O08z4fVxnmdtLI3vm-pvKs_WfSQwuf6rrsZzGZcvCTc9CrN_aBuU8R_Sh8q3wQUwjcWvLZMHVPS85m6j5X0rKYqaz_fsQ-JhOcPYEuvxmXZEV9s7yEwdE15b8Hajw)

- ### **Case closure checks:**

  - Test closing the case. If proper made, you should not hear a “hard” click (when the M5StackCore 2 hits the upper part of the Pelican 1015 case. The sound should be a soft “rubber touching the case” sound.


## Software install/M5Burner

- Download the Burning tool from following website:\
  <https://docs.m5stack.com/en/download>

- Choose your operating system and download the “UIFLOW FIRMWARE BURNING TOOL”\
  ![](https://lh7-us.googleusercontent.com/ImSR48gydjMnswCMTAr6_DMHp122Efvvd95kS7Xe1o2SvICJaAMRXKfD3MnHtlHq8xuiyZuTScdKEJrHnpGIhmTVp19B1xQ8LcutoQaFlQxfzoe48jRwD7vJ2EyMQXvd4v3FZEieUiNIwccWaTXvcA)

* For Windows users, unpack the .zip Folder and open the M5Burner.exe 

* ![](https://lh7-us.googleusercontent.com/7ARZjlPUei9DpQG3v4ZTHEzvj57tky3YTfwOCzsO_fRgtIYO5HwB7X7pqVSCkSHckkDDrRGNyP49RLzCTru6qCk56S18UbG1Co657NS0TeGsIm9n6bGRLOb15rkX2AKw5ghW-dCnFzjxJ0tdzoAKKQ)

* For Linux users, unzip and double-click on the M5burner.

* ![](https://lh7-us.googleusercontent.com/3RurGNMsYa9Gtyx9fLU4oKvmBc0FWz8oYtIXbK1LlxA_rA-iC0CVXJvIqmdjLgA1LdyNwIg3HM52jPC9cyMpRFOCNtRfrLl_tdHorOKXJNMcshgOsR4L35MycKx9nkhMl3b2duPWBVIHSQp-7frMiQ)

* If you have a M5StackCore Gray with 3 hardware buttons (not M5StackCore2 or AWS) select Core otherwise select Core2 or Tough (software touchscreen buttons)

* Use the search-function and search for “Zen”\
  ![](https://lh7-us.googleusercontent.com/wa59x51kinrFnhKB6IzpjDjHX0UCs1jGcuV4-4P4HCjPK3T-nKlblWrO11fS93Y1zzV9z-R9MBrlvA65txF8ulLpnwL21JUEDzyBotq-moyTDfQCFR0Qz3PPpB3zxQE1YEWtUp6b5A8pvEYjgdxhbw)

* Select the latest version (the highest number) for your board (V3.x.x board run V3.x.x firmware). 

* Hit the Download-Button

* Connect the M5Stack with a USB-C cable (not the charging port of the blue PCB). The M5Stack should switch on and the Burning-Software should detect the M5Stack and display a message (PICTURE?)

* Press the Burn-Button

* Wait till flashing is finished

* Update should be complete now
