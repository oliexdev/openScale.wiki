## Scale support overview

<!--
  GENERATED FILE — do not edit the table by hand.
  Produced by ScaleCatalogTest from the handler registry (ScaleFactory.createHandlers).
  CI regenerates it on every push to master; edits made here are overwritten.
  To change a row, change the handler's supportFor(); to change a remark or the
  photo gallery, edit android_app/app/src/test/resources/scale_catalog_remarks.txt
  or scale_catalog_gallery.md. To render it locally:
    SCALE_CATALOG_OUT=<wiki>/Supported-scales-in-openScale.md ./gradlew testDebugUnitTest --tests '*ScaleCatalogTest'
-->

> [!IMPORTANT]
> - I do **not own** every scale.
> - openScale is an **open-source, community-driven project**.
> - Some scales may be **incompatible**, and I cannot guarantee that all features will work.
> - Please understand that this project is maintained **voluntarily**, and there is **no official warranty or support**.
> - Users should have **realistic expectations**: not every scale will work perfectly, and encountering issues is normal.
> - Bluetooth protocols can **change at any time**, and some cheap scales are **poorly implemented by the manufacturer**.
> - openScale relies on user contributions. If you can help test scales, improve support, or fix issues, **pull requests are very welcome**.

> [!NOTE]
> If you want to help support your Bluetooth scale, please read [How to support a new scale](How-to-support-a-new-scale) for further information.

| Scale | Connection | Body metrics | History data | Live weight | Other capabilities | Remarks |
|---|---|---|---|---|---|---|
| 1BODY CONNECT | BLE (connect) | &#10003; | &#10003; | n/a | time sync, user sync (o) | - |
| 1byone (classic) | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, unit config | - |
| 1byone (new) | BLE (connect) | &#10003; | &#10003; | &#10003; | unit config | - |
| 1X-LINE | BLE (connect) | &#10003; | &#10003; | n/a | time sync, user sync (o) | - |
| AAA-series Broadcast Scale (AAA002) | BLE (broadcast) | n/a | n/a | &#10003; | - | - |
| Active Era BF-06 | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync | - |
| Belter / Ebelter Body Fat-B2 (EF-916B4) | BLE (connect) | &#10003; | n/a | &#10003; | - | - |
| Beurer BF105/720 | BLE (connect) | &#10003; | n/a | &#10003; | time sync, user sync, battery | - |
| Beurer BF450 | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync (o), user sync (o), unit config (o), battery (o) | - |
| Beurer BF500 | BLE (connect) | &#10003; | n/a | &#10003; | time sync, user sync, battery | - |
| Beurer BF600 | BLE (connect) | &#10003; | n/a | &#10003; | time sync, user sync, battery | - |
| Beurer BF700/800 / Runtastic Libra | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, user sync, unit config, battery | - |
| Beurer BF710 | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, user sync, unit config, battery | - |
| Beurer BF915 | BLE (connect) | &#10003; | n/a | n/a | time sync, user sync, battery | - |
| Beurer BF950 | BLE (connect) | &#10003; | n/a | &#10003; | time sync, user sync, battery | - |
| Cult Smart Scale Pro | BLE (connect) | &#10003; | n/a | &#10003; | battery (o) | - |
| Custom openScale | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync | See [here](Custom-Bluetooth-Scale) for a tutorial |
| Debug | BLE (connect) | n/a | n/a | n/a | - | Not a scale: assign it to a device to record its GATT services for reverse engineering |
| Digoo DG-SO38H (Mengii) | BLE (connect) | &#10003; | n/a | &#10003; | user sync, unit config | Initialisation process needs to be reverse engineered. Currently you have to use the vendor's app once to initialise the scale. |
| Dr. Trust SSW532 | BLE (connect) | &#10003; | n/a | &#10003; | user sync | - |
| EEBBL Body Fat Scale (P1) - 8-electrode | BLE (connect) | &#10003; | n/a | &#10003; | time sync, user sync, unit config | - |
| ES-CS20M / ES-32MD | BLE (connect) | &#10003; | n/a | &#10003; | - | Uses the Trisa Body Analyze body measurement library until the original [QN scale library](https://github.com/oliexdev/openScale/issues/373) is fully reverse engineered |
| Etekcity Fit 8S | BLE (broadcast) | &#10003; | n/a | &#10003; | - | - |
| Etekcity Smart Fitness Scale | BLE (connect) | &#10003; | n/a | &#10003; | unit config | - |
| Eufy A1 | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, unit config | - |
| Eufy C1 | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, unit config | - |
| Eufy C20 (T9130) | BLE (broadcast) | &#10003; | o | &#10003; | - | - |
| Eufy P1 | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, unit config | - |
| Eufy Smart Scale P2/P2 Pro | BLE (connect) | &#10003; | n/a | &#10003; | - | - |
| Excelvan CF36xBLE | BLE (connect) | &#10003; | n/a | &#10003; | user sync, unit config | - |
| Exingtech Y1 (VScale) | BLE (connect) | &#10003; | n/a | n/a | user sync | - |
| FitTrack Dara 2.0 | BLE (connect) | &#10003; | n/a | &#10003; | time sync (o), user sync (o), unit config (o) | - |
| Hesley (YunChen) | BLE (connect) | &#10003; | n/a | n/a | - | - |
| Hoffen BBS-8107 | BLE (connect) | &#10003; | n/a | n/a | user sync, unit config | - |
| Honor Smart Scale (CH100S) | BLE (connect) | &#10003; | &#10003; | n/a | time sync, user sync | - |
| Huawei AH100 | BLE (connect) | &#10003; | o | n/a | time sync, user sync | - |
| Huawei CH100 | BLE (connect) | &#10003; | o | n/a | time sync, user sync | - |
| HUAWEI Scale 2 Pro | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, user sync (o), unit config (o) | - |
| HUAWEI Scale 3 | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, user sync (o), unit config (o) | - |
| HUAWEI Scale 3 Pro | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, user sync (o), unit config (o) | - |
| iHealth HS3 | Bluetooth Classic | n/a | n/a | &#10003; | - | - |
| Inlife | BLE (connect) | &#10003; | n/a | &#10003; | user sync | - |
| Keep S3 | BLE (connect) | &#10003; | n/a | &#10003; | time sync, user sync, unit config, battery (o) | - |
| Medisana BS430 | BLE (connect) | &#10003; | n/a | &#10003; | time sync | - |
| Medisana BS444/BS440 | BLE (connect) | &#10003; | n/a | &#10003; | time sync | - |
| OKOK V11 | BLE (broadcast) | n/a | n/a | &#10003; | - | - |
| OKOK V20 | BLE (broadcast) | o | n/a | &#10003; | - | - |
| OKOK VF0 | BLE (broadcast) | n/a | n/a | &#10003; | - | - |
| Omron BCM-500 | BLE (connect) | &#10003; | &#10003; | n/a | - | - |
| Omron HBF-222T | BLE (connect) | &#10003; | &#10003; | n/a | - | - |
| Omron HBF-227T | BLE (connect) | &#10003; | &#10003; | n/a | - | - |
| Omron HBF-228T | BLE (connect) | &#10003; | &#10003; | n/a | - | - |
| Omron HBF-230T | BLE (connect) | &#10003; | &#10003; | n/a | - | - |
| Omron HBF-702T | BLE (connect) | &#10003; | &#10003; | n/a | - | - |
| Omron KRD-703T | BLE (connect) | &#10003; | &#10003; | n/a | - | - |
| Omron VIVA | BLE (connect) | &#10003; | &#10003; | n/a | - | - |
| QN Scale | BLE (connect) | &#10003; | n/a | &#10003; | time sync | - |
| QN Scale (Broadcast) | BLE (broadcast) | n/a | n/a | &#10003; | - | - |
| Realme Smart Scale | BLE (connect) | &#10003; | &#10003; | &#10003; | - | - |
| Relaxmedic | BLE (connect) | &#10003; | n/a | &#10003; | user sync | - |
| RENPHO ES-26BB-B | BLE (connect) | o | &#10003; | &#10003; | battery (o) | - |
| RENPHO ES-WBE28 | BLE (connect) | o | n/a | n/a | time sync, user sync | - |
| Robi S9 | BLE (connect) | n/a | n/a | &#10003; | - | - |
| Runstar R5 | BLE (connect) | o | n/a | &#10003; | time sync, user sync, unit config | - |
| Runstar R6 | BLE (connect) | o | &#10003; | &#10003; | - | - |
| RyFit (云悦) Smart Scale | BLE (connect) | &#10003; | n/a | &#10003; | time sync | - |
| Sanitas SBF70 / SilverCrest SBF75 / Crane | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, user sync, unit config, battery | The assigned user name on the scale and in openScale have to be the same, see [FAQ](Frequently-Asked-Questions-(FAQ)#how-do-i-get-the-body-metrics-water-muscle-fat-percentage-on-my-sbf70-scale) |
| Sanitas SBF72 | BLE (connect) | &#10003; | n/a | n/a | time sync, user sync, battery | - |
| Sanitas SBF73 | BLE (connect) | &#10003; | n/a | n/a | time sync, user sync, battery | - |
| Scale Up | BLE (broadcast) | n/a | n/a | &#10003; | - | - |
| Senssun Fat | BLE (connect) | &#10003; | n/a | n/a | time sync, user sync | - |
| Sinocare | BLE (broadcast) | n/a | n/a | n/a | - | - |
| Soehnle Scale | BLE (connect) | &#10003; | &#10003; | n/a | time sync, user sync, battery | - |
| SWAN / Icomon (MGB) | BLE (connect) | &#10003; | n/a | &#10003; | time sync, user sync, unit config | - |
| Taylor 5331891 BIA Scale | BLE (connect) | o | n/a | &#10003; | time sync (o), user sync (o), unit config (o) | - |
| Trisa Body Analyze 4.0 | BLE (connect) | &#10003; | n/a | n/a | time sync | See [Trisa Body Analyze](Trisa-Body-Analyze) for the protocol |
| Vitafit VT701 | BLE (connect) | &#10003; | n/a | &#10003; | - | - |
| Weight Gurus Smart Scale 0376 | BLE (connect) | &#10003; | &#10003; | n/a | time sync, user sync, battery (o) | - |
| Xiaomi Body Composition Scale S400 | BLE (broadcast) | &#10003; | n/a | &#10003; | - | See [#1297](https://github.com/oliexdev/openScale/pull/1297) for more details |
| Xiaomi Body Composition Scale S800 | BLE (broadcast) | n/a | n/a | &#10003; | - | - |
| Xiaomi Mi Scale v1 | BLE (connect) | n/a | &#10003; | &#10003; | time sync | No data on the scale is ever deleted |
| Xiaomi Mi Scale v2 | BLE (connect) | &#10003; | &#10003; | &#10003; | time sync, unit config | - |
| Yunmai Mini | BLE (connect) | &#10003; | o | n/a | time sync (o), user sync (o), unit config (o) | - |
| Yunmai SE | BLE (connect) | &#10003; | o | n/a | time sync (o), user sync (o), unit config (o) | - |
| Yunmai X | BLE (broadcast) | &#10003; | n/a | o | - | - |

&#10003; : supported in openScale <br>
o : supported by the scale but still needs to be reverse engineered<br>
n/a : not available on the scale

_85 scales, generated from 60 registered handlers._

## Detailed information

_Please select a scale for further information_

<table border="0" align="center">
  <tr>

<th>
<a href="Custom-Bluetooth-Scale">
<img src='../raw/master/docs/custom_scale/parts/scale_hacked_front.JPG' width='270px' alt='image missing' /> </a> <br>
<sub><a href="Custom-Bluetooth-Scale">Custom Bluetooth scale</a></sub>
</th>

<th>
<a href="Xiaomi-Bluetooth-Mi-Scale">
<img src='../raw/master/docs/scales/miscale.jpg' width='200px' alt='image missing' /> </a> <br>
<sub><a href="Xiaomi-Bluetooth-Mi-Scale">Xiaomi Mi scale v1</a></sub>
</th>

  </tr>

  <tr>

<th>
<a href="Medisana-BS444">
<img src='../raw/master/docs/scales/medisana_bs444.jpg' width='250px' alt='image missing' /> </a> <br>
<sub><a href="Medisana-BS444">Medisana BS444 scale</a></sub>
</th>

<th>
<a href="Beurer-Sanitas">
<img src='../raw/master/docs/scales/sanitas_sbf70.jpg' width='280px' alt='image missing' /></a> <br>
<sub><a href="Beurer-Sanitas">Sanitas SBF70</a></sub>
</th>

  </tr>

  <tr>

<th>
<img src='../raw/master/docs/scales/Digoo%20DG-S038H.jpeg' width='250px' alt='image missing' /> <br>
<sub>Digoo DG-S038H</sub>
</th>

<th>
<img src='../raw/master/docs/scales/yunmai_mini.jpg' width='250px' alt='image missing' /> <br>
<sub>Yunmai Mini</sub>
</th>
</tr>

<tr>
<th>
<img src='../raw/master/docs/scales/excelvan_cf369ble.jpg' width='250px' alt='image missing' /> <br>
<sub>Excelvan CF369BLE</sub>
</th>

<th>
<img src='../raw/master/docs/scales/yunmai_se.jpeg' width='250px' alt='image missing' /> <br>
<sub>Yunmai SE</sub>
</th>

  </tr>

<tr>
<th>
<img src='../raw/master/docs/scales/mgb.jpg' width='250px' alt='image missing' /> <br>
<sub>MGB</sub>
</th>

<th>
<br>
<img src='../raw/master/docs/scales/mi_scalev2.jpg' width='250px' alt='image missing' /> <br>
<sub>Xiaomi Mi Body Composition Scale 2</sub>
</th>

  </tr>
<tr>
<th>
<img src='../raw/master/docs/scales/exingtech_y1.jpg' width='250px' alt='image missing' /> <br>
<sub>Exingtech Y1</sub>
</th>

<th>
<a href="Beurer-Sanitas">
<img src='../raw/master/docs/scales/beurer_bf700.jpg' width='300px' alt='image missing' /></a> <br>
<sub><a href="Beurer-Sanitas">Beurer BF700/800</a></sub>
</th>

  </tr>

<tr>
<th>
<a href="Beurer-Sanitas">
<img src='../raw/master/docs/scales/silvercrest_sbf75.jpg' width='250px' alt='image missing' /></a> <br>
<sub><a href="Beurer-Sanitas">Silvercrest SBF75</a></sub>
</th>

<th>
<img src='../raw/master/docs/scales/runtastic.jpg' width='300px' alt='image missing' /> <br>
<sub>Runtastic Libra</sub>
</th>

  </tr>

<tr>
<th>
<img src='../raw/master/docs/scales/hesley.jpg' width='250px' alt='image missing' /> <br>
<sub>Hesley (Yunchen) scale</sub>
</th>

<th>
<img src='../raw/master/docs/scales/ihealth_hs3.jpg' width='300px' alt='image missing' /> <br>
<sub>iHealth HS3</sub>
</th>

  </tr>
<tr>
<th>
<img src='../raw/master/docs/scales/beurer_bf710.jpg' width='300px' alt='image missing' /> <br>
<sub>Beurer BF710</sub>
</th>

<th>
<img src='../raw/master/docs/scales/easy_home_64050.jpg' width='300px' alt='image missing' /> <br>
<sub>Easy Home 64050</sub>
</th>
  </tr>

<tr>
<th>
<img src='../raw/master/docs/scales/medisana_bs440.jpg' width='300px' alt='image missing' /> <br>
<sub>Medisana BS440</sub>
</th>

<th>
<img src='../raw/master/docs/scales/accuway.jpg' width='300px' alt='image missing' /> <br>
<sub>Accuway</sub>
</th>

</tr>

<tr>
<th>
<img src='../raw/master/docs/scales/excelvan_cf366ble.jpg' width='300px' alt='image missing' /> <br>
<sub>Excelvan CF366BLE</sub>
</th>

<th>
<a href="Trisa-Body-Analyze">
<img src='../raw/master/docs/scales/trisa_body_analyze.jpg' width='300px' alt='image missing' /></a><br>
<sub><a href="Trisa-Body-Analyze">Trisa Body Analyze 4.0</a></sub>
</th>

</tr>

<tr>

<th>
<img src='../raw/master/docs/scales/inlife.jpg' width='300px' alt='image missing' /> <br>
<sub>Inlife</sub>
</th>
<th>
<img src='../raw/master/docs/scales/fitindex_es26m.jpg' width='300px' alt='image missing' /> <br>
<sub>FitIndex ES-26M</sub>
</th>
</tr>

<tr>
<th>
<img src='../raw/master/docs/scales/elektra_care.jpg' width='300px' alt='image missing' /> <br>
<sub>Elektra Care</sub>
</th>
<th>
<img src='../raw/master/docs/scales/vigorun.jpg' width='300px' alt='image missing' /> <br>
<sub>Vigorun</sub>
</th>
</tr>

<tr>
<th>
<img src='../raw/master/docs/scales/quanta_qtbl10.jpeg' width='300px' alt='image missing' /> <br>
<sub>Quanta QTBL10</sub>
</th>
<th>
<img src='../raw/master/docs/scales/renpho_es-cs20m.jpg' width='300px' alt='image missing' /> <br>
<sub>Renpho ES-CS20M</sub>
</th>
</tr>

<tr>
<th>
<img src='../raw/master/docs/scales/kamtrom_cs20m.jpg' width='300px' alt='image missing' /> <br>
<sub>Kamtron CS20M</sub>
</th>
<th>
<img src='../raw/master/docs/scales/sanitas_sbf72.jpg' width='300px' alt='image missing' /> <br>
<sub>Sanitas SBF 72</sub>
</th>
</tr>

<tr>
<th>
<img src='../raw/master/docs/scales/beurer_bf500.jpg' width='300px' alt='image missing' /> <br>
<sub>Beurer BF500</sub>
</th>
<th>
-
</th>
</tr>

</table>
