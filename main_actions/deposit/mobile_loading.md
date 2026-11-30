# Loading

The Nomadia Delivery mobile loading feature allows delivery users to manage parcel statuses and track loading activities. Users can verify parcels and missions before starting their routes to ensure efficient preparation. This workflow streamlines the transition from the warehouse to the vehicle.

## Before you begin

* ND mobile application installed on the device.
* An assigned route available in the application.
* Open the assigned route from the **Dashboard**.

<img src="../../.gitbook/assets/mobile-mobile_loading_timestamp_0_to_13_to_0_to_19.gif" alt="" width="540">

* Select **Load my vehicle** to start the process.

<figure><img src="../../.gitbook/assets/Media (18).jpg" alt="" width="563"><figcaption></figcaption></figure>

## Feature overview

* **To Load**: Displays all parcels and missions pending loading.
* **Not Loaded**: Lists parcels that are not yet inside the vehicle.
* **Loaded**: Shows parcels that are successfully loaded into the vehicle.
* **Sub-status Toggle**: Switches the view to verify loaded and pending parcels.

<img src="../../.gitbook/assets/mobile-mobile_loading_timestamp_0_to_33.png" alt="" width="540">

* **Ellipse Menu**: Opens additional operation options in the top right corner.
*   **Parameters**

    The **Parameters** screen allows you to perform package-related actions and customize how packages are displayed in the app.

    **Reset all packages**

    Use **Reset all packages** to restore all packages to their default state. This option clears the current package status and lets you restart the package handling process.

    **Note:** Resetting packages cannot be undone. Make sure you want to clear the current package status before proceeding.

    **Minimize package display**

    Enable **Minimize package display** to show packages in a compact view with fewer details, making it easier to navigate long package lists.

    * **Enabled:** Displays packages in a compact view with minimal details.
    * **Disabled:** Displays complete package information.

    **Tip:** Enable this option when working with a large number of packages to improve screen readability.

<img src="../../.gitbook/assets/mobile-mobile_loading_timestamp_1_to_36.png" alt="" width="540">

## Load parcels by scanning

1. Access the scan functionality to load parcels quickly.

<img src="../../.gitbook/assets/mobile-mobile_loading_timestamp_1_to_06.png" alt="" width="540">

2. Scan the parcel barcode to automatically update the loading status.

<img src="../../.gitbook/assets/mobile-mobile_loading_timestamp_1_to_06_to_1_to_11.gif" alt="" width="540">

### Result

The scanned parcels are marked as loaded.

## Load parcels manually if the physical barcode is unreadable or damaged

1. Identify the parcel entry in the list if a physical scan is unavailable.
2. Long press on the parcel entry to update the status manually.

<img src="../../.gitbook/assets/mobile-mobile_loading_timestamp_1_to_06_to_1_to_11.gif" alt="" width="540">

3. Use the toggle buttons at the bottom of the screen to manually indicate the parcel status. Tap _Load_ (green button) when loading a parcel, or tap _Not load_ (red button) when the parcel is not loaded. This action allows parcels to be processed manually without scanning.

<figure><img src="../../.gitbook/assets/Media (17).jpg" alt="" width="563"><figcaption></figcaption></figure>

4. The package status is updated to _Loaded_ in the Back Office

<figure><img src="../../.gitbook/assets/msedge_zoi63OgERg.png" alt="" width="563"><figcaption></figcaption></figure>

### Result

The package status is updated to **Loaded** in the back office.

## Finish the loading workflow

1. Verify all loaded parcels and machines in the list.
2. Select **Validate** to confirm loading completion.

<img src="../../.gitbook/assets/mobile-mobile_loading_timestamp_2_to_26.png" alt="" width="540">

3. Tap on **Confirm** when the pop-up asks to finish loading.

<img src="../../.gitbook/assets/mobile-mobile_loading_timestamp_2_to_36.png" alt="" width="540">

**Troubleshooting: Unexpected Machines**

If an unexpected parcel or mission is scanned, the application identifies it as an **Unexpected mission**.

<img src="../../.gitbook/assets/mobile-mobile_loading_timestamp_2_to_11_to_2_to_18.png" alt="" width="540">

### Result

The loading is complete, and you can start your route.

## Tips

{% hint style="info" %}
**Reset Progress**: Use **Reset all packages** in the ellipse menu to clear all statuses and restart.
{% endhint %}

{% hint style="info" %}
**Cleaner View**: Use the **Configuration** option to minimize operation panels for a cleaner interface.
{% endhint %}

{% hint style="warning" %}
**Scanning Issues**: Perform a manual scan via long press if the physical barcode scanner fails.
{% endhint %}

## Related topics

* [Deposit](README.md)
* [Unload](../../images/unload.md)
* [Transfer Missions](../../images/transfer_missions.md)
