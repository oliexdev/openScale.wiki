Adding support for a new Bluetooth scale in openScale is a two-part process: first, you need to reverse-engineer the scale's communication protocol, and then implement a new **handler** within the app to manage this protocol. This guide will walk you through creating a new `ScaleDeviceHandler` in openScale's modern Kotlin-based architecture.

> [!NOTE]
> **Prerequisites:** A foundational understanding of Android development with Kotlin and basics of Bluetooth Low Energy (GATT).

---

## Part 1: Analyzing the Bluetooth Protocol

Before writing code, you must understand how the scale communicates. The key is to capture the Bluetooth traffic between the scale and its official manufacturer's app. For a general introduction to Bluetooth reverse engineering, see the [Gadgetbridge Bluetooth Development Guide](https://gadgetbridge.org/internals/development/bluetooth/).

1. **Discover the Bluetooth services and characteristics**
   - **Enable file logging** in the openScale app: go to `Settings > General` and enable the `File logging` option.
   - **Add the scale as a debug device**: go to `Settings > Bluetooth` and find your scale in the list. Tap the three-dot menu to its right and select `Save as debug device`. This assigns the generic `Debug GATT` handler to it.
   - **Capture the services and characteristics**: return to the openScale `Overview` screen and tap the Bluetooth icon in the top bar to initiate a connection to your debug device.
   - **Export the log**: go back to `Settings > General` and tap the `Export log file` button. This will create a shareable `.txt` file.
   - Open this log file. It will contain a list of all discovered services and characteristics.


2. **Enable Bluetooth HCI Snoop Log**  
   - In Android Developer Options, enable **Bluetooth HCI snoop log**.  
   - Toggle Bluetooth off and on to start logging.

3. **Capture Traffic**  
   - Use the manufacturer's app to weigh yourself multiple times.  
   - Record the exact weight and any other metrics (e.g., body fat, water percentage) along with timestamps.  
   - Repeat this for several different measurements to capture varied data, along with the user information (age, activity level, height and so on).

4. **Extract the Log File**  
   - Disable the HCI snoop log.  
   - The `btsnoop_hci.log` file is usually located in `/data/misc/bluetooth/logs`.  
   - Use `adb bugreport` to extract it as a zip file.

5. **Analyze the Log**  
   - Open the `.log` file with Wireshark.  
   - Look for relevant Bluetooth packets:  
     - Search for recorded weight values (often hexadecimal, sometimes scaled by 10 or 100, e.g., 75.5 kg → 7550).  
     - Focus on **Write** and **Indication/Notification** packets.

**Questions to answer:**  
 - What are the key Service and Characteristic UUIDs? You'll need them for reading, writing, and subscribing to notifications.
 - What commands does the app send to the scale? Look for `Write` requests. What do their byte payloads mean (start measurement, sync user profile)?
 - In what format does the scale send its data? Look at the `Handle Value Notification` or `Indication` packets. Analyze the byte payload structure to decode weight, impedance, and other values.

---

## Part 2: Implementing the ScaleDeviceHandler

Once you have decoded the protocol, you can implement the handler. `ScaleDeviceHandler` encapsulates all device-specific logic.

## 0. Ground Rules

Please read these before you start writing code. They are what keeps ~40 drivers maintainable side by side, and they are the points that come up most often in review.

**Everything you add belongs to your scale.** A new device should be a new handler file, optionally one library file, one line in `ScaleFactory`, one fixture per model in `ScaleCatalog`, your model ids in the id list of `ScaleFactoryTest`, and your tests. Nothing else.

* **One library file per handler, not a package.** Put protocol parsing, decryption and body-composition math in a single `app/src/main/java/com/health/openscale/core/bluetooth/libs/MyScaleLib.kt` — not split across several files or a sub-package. Keep it free of Android dependencies so it can be unit-tested on the JVM, and leave the handler as the thin layer that moves bytes.
* **Do not change the shared Bluetooth infrastructure.** `ScaleDeviceHandler`, the adapters (`GattScaleAdapter`, `BroadcastScaleAdapter`, `SppScaleAdapter`), `ScaleCommunicator` and everything else under `core/bluetooth/` outside `scales/` and `libs/` is shared by every scale in the app — a change there can break devices nobody in the PR owns. If your scale genuinely needs something the base class cannot do, **open an issue first** and describe what the protocol requires and why the existing helpers are not enough. A pull request that quietly modifies the base class will be asked to split that part out.
* **Only decode what you have actually seen.** Decode a field only if a capture proves what it means. Fields you guessed at are written into people's measurement history, and plausibility checks do not save you — an unknown byte pair will pass a range check often enough to look right.
* **Do not compute what openScale already derives.** BMI, BMR, lean body mass and similar values come from the app's own derived-value system. Publish what the scale really sends — weight, fat, impedance, heart rate — and simply leave the rest unset. Absence means "not measured"; there is no zero sentinel.
* **`supportFor` only identifies.** It returns one of your declared models and stores nothing. Everything your protocol needs to know about the connected device comes from `model`, `address` and `advertisement` (see below).
* **Model ids are forever.** Saved scales and measurements store a model's `id`. Never rename, reuse or remove an id once it is released.
* **Secrets stay with the user.** If the scale needs a vendor key, offer an input for it via `DeviceConfigurationUi()` and store it in the per-driver settings. Do not add key-extraction tooling and never commit keys, MAC addresses or personal captures.

The usual project conventions apply on top of that: the GPLv3 header on every new file, logging through the handler's `logD`/`logI`/`logW` helpers (not `android.util.Log`), and user-facing text in `res/values/strings.xml`.

## 1. Create a New Handler File

In `app/src/main/java/com/health/openscale/core/bluetooth/scales/`, create a Kotlin file, e.g., `MyNewScaleHandler.kt`.

```kotlin
package com.health.openscale.core.bluetooth.scales

import com.health.openscale.core.bluetooth.data.ScaleMeasurement
import com.health.openscale.core.bluetooth.data.ScaleUser
import com.health.openscale.core.data.Kg
import com.health.openscale.core.data.MeasurementType
import com.health.openscale.core.data.Percent
import com.health.openscale.core.service.ScannedDeviceInfo
import java.util.Date
import java.util.UUID

class MyNewScaleHandler : ScaleDeviceHandler() {
    // Implementation will go here
}
```


## 2. Declare Your Models and Implement Discovery (`supportFor`)

First declare every product your handler supports as a fixed `DeviceSupport` constant and list them in `models`. Then implement `supportFor`: it is called for every scanned Bluetooth device and returns the matching model, or `null`. The decision is usually based on the device's advertised name or the service UUIDs it broadcasts.

```kotlin
class MyNewScaleHandler : ScaleDeviceHandler() {

    companion object {
        private val MY_SCALE = DeviceSupport(
            id = "myvendor.my_scale",       // stable forever, lowercase vendor.model
            displayName = "My Awesome Scale",
            capabilities = setOf(
                DeviceCapability.LIVE_WEIGHT_STREAM,
                DeviceCapability.BODY_COMPOSITION,
                DeviceCapability.HISTORY_READ
            ),
            implemented = setOf( // Be honest about what you have implemented so far.
                DeviceCapability.LIVE_WEIGHT_STREAM
            ),
            linkMode = LinkMode.CONNECT_GATT // Or BROADCAST_ONLY, CLASSIC_SPP
        )
    }

    override val models = listOf(MY_SCALE)

    override fun supportFor(device: ScannedDeviceInfo): DeviceSupport? =
        if (device.name.uppercase().startsWith("MY_SCALE_BT_NAME")) MY_SCALE else null
}
```
**Notes:**

- `id`: The scale's identity in openScale. The saved scale and every measurement store it, so the app finds your handler and model again without scanning. Never change it once released.
- `displayName`: The user-friendly name shown in the app. It is fixed per model; do not build it from the advertised name.
- `capabilities`: A Set of all features the scale hardware theoretically supports.
- `implemented`: A subset of capabilities that your handler _actually_ implements. This helps the UI show what's working.
- `linkMode`: Defines the communication type. Most modern scales use `CONNECT_GATT`.
- One handler can serve several products or protocol variants: declare one model per variant and return the right one from `supportFor`.
- `supportFor` must not store anything in your handler: it runs for every scan result. Each paired scale gets **its own instance** of your handler, created from its constructor, which learns the device only through:
  - `model` — the model `supportFor` returned when the scale was paired. Branch on it for variant-specific behaviour (`when (model) { ... }`).
  - `address` — the scale's MAC address, for protocols that use it (key derivation, frame validation).
  - `advertisement` — the scale's latest advertisement in this session (GATT and broadcast, `null` for classic SPP). It can lack scan-response fields, so whatever you read from it needs a fallback.

## 3. Implement Connection Logic (`onConnected`)

This method is called after a GATT connection is successfully established. Use it to send any initialization commands you identified in Part 1, such as setting the time, syncing the user, or—most commonly—enabling notifications on the characteristic that will deliver measurement data.

```kotlin
override fun onConnected(user: ScaleUser) {
    logI("Starting connection sequence for MyNewScale.")

    // Example: Enable notifications on the measurement characteristic.
    // Replace these UUIDs with the ones you found during your analysis.
    val serviceUUID = uuid16(0x181B) // e.g., Body Composition Service
    val measurementCharUUID = uuid16(0x2A9C) // e.g., Weight Measurement

    setNotifyOn(serviceUUID, measurementCharUUID)

    // Example: Send a command to the scale to prepare it for a measurement.
    // This is highly device-specific.
    val startCommand = byteArrayOf(0xDE.toByte(), 0xAD.toByte(), 0xBE.toByte(), 0xEF.toByte())
    val commandCharUUID = uuid16(0x1542) // A custom command characteristic

    writeTo(serviceUUID, commandCharUUID, startCommand)

    // Inform the user about the next step.
    userInfo(R.string.bt_info_waiting_for_measurement)
}
```

## 4. Implement Data Parsing (`onNotification`)

When the scale sends data (typically via GATT notifications), this method is invoked. Your job is to parse the `data` byte array according to the protocol you reverse-engineered and convert it into a `ScaleMeasurement`.

```kotlin
override fun onNotification(characteristic: UUID, data: ByteArray, user: ScaleUser) {
    val measurementCharUUID = uuid16(0x2A9C) // Same UUID as in onConnected

    if (characteristic == measurementCharUUID && data.isNotEmpty()) {
        logD("Measurement data received: ${data.toHexPreview(24)}")

        // -- This parsing logic is completely specific to your scale --
        // Assumption: Weight is a 16-bit little-endian value at byte 2, scaled by 100.
        // Consult the openScale source (e.g., RenphoES26BBHandler) for parsing examples.
        val weightRaw = (data[3].toInt() and 0xFF shl 8) or (data[2].toInt() and 0xFF)
        val weightKg = weightRaw / 100.0f

        // Values are set under a MeasurementType key, and the unit is part of the
        // value's type: WEIGHT takes Kg, BODY_FAT takes Percent — a bare number or
        // the wrong unit does not compile. If the scale sends a timestamp of its
        // own, decode it and use it for dateTime; otherwise fall back to now.
        val measurement = ScaleMeasurement()
        measurement[MeasurementType.WEIGHT] = Kg(weightKg)
        measurement.dateTime = Date()

        // The scale might send multiple "live" weight updates.
        // You need to identify when the measurement is final or "stable".
        // This flag is often a bit in the first byte of the payload.
        val isStable = (data[0].toInt() and 0x01) == 1

        if (isStable) {
            logI("Stable measurement received, publishing to app.")
            publish(measurement)

            // Optional: Disconnect after a successful measurement to save battery.
            requestDisconnect()
        }
    }
}
```

### Measurement values and units

Every quantity is written under a `MeasurementType` key, and each key's constant documents its delivery unit — hover it in the IDE. The value classes carry the common conversions, so the right way is also the discoverable way:

```kotlin
m[MeasurementType.WEIGHT] = Kg(raw / 100f)              // masses in kg
m[MeasurementType.WEIGHT] = Kg.from(native, user.scaleUnit) // scale reports lb/st natively
m[MeasurementType.BODY_FAT] = Percent(fatPct)           // composition in % of body weight
m[MeasurementType.IMPEDANCE] = Ohm(impedance)           // raw impedance, if the scale reports it
m[MeasurementType.HEART_RATE] = Bpm(bpm)
```

Set only what the scale really measured — a value that is not in the measurement simply counts as "not reported". Values outside the key's valid range are dropped automatically (by default anything not above zero, plus non-finite numbers), so you do not need `if (x > 0f)` guards around your writes.

### Contributing your own measurement types

If your scale reports a quantity openScale has no predefined type for (say, a segmental body-fat percentage), your handler can declare its own key in its companion object and list it on every model that reports it:

```kotlin
companion object {
    // Declare the keys before the models that list them.
    private val FAT_LEFT_ARM = MeasurementType.devicePercent(
        "segmental.fat.left_arm", R.string.measurement_type_segmental_fat_left_arm,
        icon = MeasurementTypeIcon.IC_BICEPS,
        color = 0xFFE57373.toInt(),
    )

    private val MY_SCALE = DeviceSupport(
        id = "myvendor.my_scale",
        // ...
        measurementTypes = listOf(FAT_LEFT_ARM)
    )
}
// ...
m[FAT_LEFT_ARM] = Percent(decoded.leftArm)
```

Listing the key on the model makes it known without the scale. `ScaleCatalogTest` fails if a handler declares a device type that none of its models lists.

Icon and color only seed the type on first use — the user may restyle it afterwards. Pick an icon from the `MeasurementTypeIcon` enum and an ARGB color that fits the quantity; a good scheme lets the icon say *where* and the color say *what* (the BF1000 driver uses one body-part icon per segment, with red shades for fat and green shades for muscle). Without the parameters the type starts with a neutral default icon and color.

The matching measurement type is created in the app on first use; the user can rename and restyle it afterwards. Use `devicePercent` / `deviceKg` for unit-bearing values, `deviceFloat` for dimensionless scores, `deviceInt` / `deviceText` for counts and text. Prefer a semantic path a second scale reporting the same quantity could reuse (`"segmental.fat.left_arm"`) over a vendor-bound one, so the user's history survives switching scales — and check the existing handlers first: if another driver already declares the same quantity, reuse its path.

### Valid ranges and normal ranges

Every key carries two definitions:

* a **valid range**: values outside it are implausible. A reading over Bluetooth drops them (with a log line), a CSV import keeps them but logs a warning, manual entry refuses them, and the app flags stored ones. It is given in the key's delivery unit and cannot be changed by the user.
* an **evaluation**: the normal range the value is judged against (the colors and gauge in the overview). It is either age bands (`bands`), a `formula`, or none.

The app has defaults for its predefined keys (e.g. body fat: valid 1–75 %, normal range by the Gallagher formula; see [Body metric evaluation](Body-metric-evaluation)). If your scale's manufacturer defines its own, refine the key for your model; values still land in the same measurement type:

```kotlin
companion object {
    private val FAT = MeasurementType.BODY_FAT.refine(
        validRange = validRange(3f..60f),
        evaluation = bands(UnitType.PERCENT) {
            male(20..39, 8f, 19.9f);  male(40..59, 11f, 21.9f);  male(60..120, 13f, 24.9f)
            female(20..39, 21f, 32.9f); female(40..59, 23f, 33.9f); female(60..120, 24f, 35.9f)
        },
    )

    // Your own key can declare both, too, e.g. a value that may be negative:
    private val HYDRATION_SHIFT = MeasurementType.devicePercent(
        "hydration_shift", R.string.measurement_type_hydration_shift,
        validRange = validRange(-20f..20f),
    )

    private val MY_SCALE = DeviceSupport(
        id = "myvendor.my_scale",
        // ...
        measurementTypes = listOf(FAT, HYDRATION_SHIFT)
    )
}
// ...
m[FAT] = Percent(decoded.fat)   // writing through MeasurementType.BODY_FAT works as well
```

A formula gets the person (age, sex, height) and every value of the same measurement in its key's delivery unit, so it can depend on other values:

```kotlin
evaluation = formula(UnitType.PERCENT, R.string.my_formula_label, R.string.my_formula_description) { s ->
    val bmi = s[MeasurementType.BMI] ?: return@formula null   // null = cannot be evaluated
    MyScaleLib.fatRange(bmi, s.ageYears, s.gender)
}
```

Put anything beyond a few lines into your lib in `libs/`, with a test.

Rules and behaviour:

* List the refined key on every model it applies to. Each model may list one key per measurement type. `ScaleCatalogTest` checks this.
* Bands are either all for both sexes (`any`) or all per sex (`male` / `female`), and per sex the ages follow each other without gaps. Gaps are only allowed before the first and after the last band. Ages are inclusive.
* Your definitions apply only to measurements your scale took. The order is: the user's own choice in the type editor, then the scale that took the measurement, then the app default.
* Everything stays in your handler (and its lib). You do not need to touch `MeasurementType.kt`, the app's reference tables or other handlers.

## 5. Register the Handler

To make openScale aware of your new handler, you must add it to the list of known handlers in `ScaleFactory.kt`.

Open `app/src/main/java/com/health/openscale/core/bluetooth/ScaleFactory.kt` and add the constructor of your new handler to the `HANDLERS` list. Your handler needs a constructor without arguments: openScale creates its own instance for every paired scale.

```kotlin
// In ScaleFactory.kt

private val HANDLERS: List<() -> ScaleDeviceHandler> = listOf(
    ::MyNewScaleHandler, // Add your handler here
    ::RenphoES26BBHandler,
    // ... other handlers
)
```

> [!IMPORTANT]
> The order matters: `ScaleFactory` picks the **first** handler whose `supportFor` returns a non-null result. A matcher that is too broad (for example one that matches on a very short name prefix) will steal devices from handlers further down the list.

## 6. Add Your Scale to the Catalog

This is the last required step. Open `app/src/test/java/com/health/openscale/core/bluetooth/ScaleCatalog.kt` and add your scale to the `fixtures` list: a synthetic advertisement your `supportFor` recognises, plus the handler that has to claim it.

```kotlin
// In ScaleCatalog.kt, in the fixtures list

device("MY_SCALE_BT_NAME") claimedBy MyNewScaleHandler::class.java,
```

If your scale advertises no name and is recognised by its manufacturer data or service UUIDs instead, describe it the same way you match it:

```kotlin
advertisement(
    services = listOf(uuid16(0xFFD0)),
    manufacturerData = listOf(0x06D0 to ByteArray(20)),
) claimedBy MyNewScaleHandler::class.java,
```

Add one fixture **per model** you declared. The fixtures do three jobs:

* **It proves your handler is reachable.** `ScaleFactoryTest` runs every fixture through the real registry and asserts that *your* handler wins — this is what catches an existing driver swallowing your device, or your matcher stealing someone else's.
* **It publishes your scale.** `ScaleCatalogTest` reads your declared `models` and generates the wiki page [Overview of supported scales](Supported-scales-in-openScale) from it. CI regenerates and pushes that page on every merge to `master`, so your scale appears in the table without anyone editing the wiki.
* **It keeps the table honest.** A declared model without a fixture, or a fixture that resolves to a model you did not declare, fails the build. That is what stopped the old hand-written table from drifting behind the code.

Finally, add your model ids to the id list in `ScaleFactoryTest` (`model ids are unique, well-formed and never change`). That list may only ever grow: it is what stops a released id from being renamed by accident.

> [!NOTE]
> Everything else in the published table — display name, connection type, capabilities — is read from your `models`, so there is nothing else to write down. Only a free-text note for the "Remarks" column is maintained by hand, in `app/src/test/resources/scale_catalog_remarks.txt`.

Beyond that one fixture, add a unit test in `app/src/test/` for your library file — feed it a payload you captured (with the byte layout written down in a comment) and assert the values it decodes. This is the part reviewers can actually check, because nobody else owns your scale.

Use [Truth](https://truth.dev) assertions (`assertThat(...)`) like the rest of the suite rather than `org.junit.Assert.*`, and only pull in Robolectric if your code touches Android classes.

Then run the tests:

```bash
./gradlew test
```

## 7. Compile and Test

Compile and run the app on your Android device.

1. Go to `Settings > Bluetooth` within openScale.
2. Tap the search button to scan for devices.
3. If your `supportFor` implementation is correct, your scale should appear in the list with the `displayName` you specified.
4. Select it, attempt to connect, and step on the scale.
5. Use Logcat in Android Studio to monitor the log messages (filtered by your handler's TAG), or use the in-app logging under `Settings > General > File logging`. This is essential for debugging your connection and parsing logic.

## 8. Contributing Your Handler

Once your handler is working reliably, sharing it with the openScale community is a fantastic way to give back.

1.  **Fork the Repository:** Create your own fork of the official [openScale repository](https://github.com/oliexdev/openScale) on GitHub.
2.  **Create a Branch:** In your fork, create a new branch for your changes (e.g., `feat/add-my-awesome-scale-handler`).
3.  **Commit Your Changes:** Commit the new `MyNewScaleHandler.kt` file (and your library file, if any), the modifications to `ScaleFactory.kt`, your fixtures in `ScaleCatalog.kt`, your model ids in `ScaleFactoryTest.kt` and your tests. Write a clear commit message, like `feat: Add support for My Awesome Scale`.
4.  **Open a Pull Request (PR):** Push your branch to your fork and open a new Pull Request against the `master` branch of the `oliexdev/openScale` repository.
5.  **Describe Your PR:** In the Pull Request description, provide the following information:
    *   The exact model name of the scale you added.
    *   A brief summary of what features are working (e.g., "Live weight and historical data import work. Body composition is not yet implemented.").
    *   If possible, attach the `btsnoop_hci.log` file you captured. This is incredibly valuable for the maintainers to verify the protocol and assist with debugging.

By contributing your handler, you help make openScale better for everyone.

## Conclusion

Adding a new scale handler is a methodical process. The reverse-engineering phase is often the most challenging. Once you understand the protocol, the `ScaleDeviceHandler` architecture in openScale provides a clean and robust framework for sending commands, receiving data, and integrating the device's functionality into the rest of the application.