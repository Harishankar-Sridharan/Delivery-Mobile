# Receipt

**Nomadia Delivery** Receipt is used to acknowledge parcels arriving at a hub, warehouse, airport, or agency. This feature ensures all incoming shipments are correctly logged and updated in the system. Users can quickly process large volumes of incoming freight through scanning or manual status updates.

## Before you begin

* A mobile device with the **Nomadia Delivery** app installed.
* Required back-office configurations for sub-statuses.
* Scroll down to the **Receipt** option in the main action menu.
* Tap on **Receipt**.

<img src="../../.gitbook/assets/mobile-receipt_timestamp_0_to_15.png" alt="" width="540">

## Feature overview

* **Multiple Receptions Page**: Displays the current list of receptions available for processing.
* **Barcode Scanner**: Uses the device camera to scan and identify parcels.
* **Sub Status**: Provides specific reasons for the receipt status based on company configuration.

## Scan a parcel for receipt

1. Tap the **Barcode Scanner**.
2. Scan the parcel barcode
3. Select the scanned parcel in the list.
4. Tap on the **Tick Mark**.

<img src="../../.gitbook/assets/mobile-receipt_timestamp_0_to_43.png" alt="" width="540">

6. Tap **Confirm** on the pop-up stating "Are you sure you want to finish...".

<img src="../../.gitbook/assets/mobile-receipt_timestamp_0_to_58.png" alt="" width="540">

7. Tap Confirm to acknowledge receipt of the package.
8. Once the package is scanned and confirmed, its status is updated to "**Received"** in the Back Office.

<figure><img src="../../.gitbook/assets/msedge_mDjrrnlMjh.png" alt="" width="563"><figcaption></figcaption></figure>

### Result

The package status is updated to **Received** in the back office.

## Update the status manually

1. Use this option when the physical barcode is unreadable or damaged.
2. Tap the **Barcode Scanner**.
3. Scan the parcel barcode.
4. Long press the parcel you wish to update.
5. Toggle the **Received** status.

<img src="../../.gitbook/assets/mobile-receipt_timestamp_1_to_31.png" alt="" width="540">

6. Toggle the specific **Sub Status** required (e.g., "Drop the hub").

<img src="../../.gitbook/assets/mobile-receipt_timestamp_1_to_40.png" alt="" width="540">

7. Tap the **Tick Mark**.
8. Tap **Confirm** on the confirmation pop-up.

<img src="../../.gitbook/assets/mobile-receipt_timestamp_2_to_14.png" alt="" width="540">

9. The scanned package status is updated to **Received** in the Back Office when the **Manual Scan** sub-status is set to **Yes**.

<figure><img src="../../.gitbook/assets/image (16).png" alt="" width="563"><figcaption></figcaption></figure>

### Result

The package status is updated to **Received** in the back office, with the **Manual Scan** sub-status.

## Record damaged parcels

1. Long press the target parcel.
2. Tap on **Not Received**.
3. Toggle a reason such as **Box Damaged** or **Product Damaged**.

<img src="../../.gitbook/assets/mobile-receipt_timestamp_2_to_35.png" alt="" width="540">

4. Tap the **Tick Mark**.

<img src="../../.gitbook/assets/mobile-receipt_timestamp_2_to_43.png" alt="" width="540">

5. Tap **Confirm** to finish the process.
6. The scanned package status is updated to **Not Received** in the Back Office.

<figure><img src="../../.gitbook/assets/msedge_iLQHrviUmS.png" alt="" width="563"><figcaption></figcaption></figure>

### Result

The package status is updated to **Not Received** in the back office.

## Scan and receive containers in the mobile application

1. Open the mobile application on your field device.
2. Open the Reception module.&#x20;
3. Click the **+** icon at the bottom
4. Enter the **Reception name** and **Reception ID** when prompted and click **validate**

<figure><img src="../../.gitbook/assets/image (17).png" alt="" width="540"><figcaption></figcaption></figure>

4. Scan the **Parent container form**.

![](../../.gitbook/assets/receptionmanagement-receptionmanagement_timestamp_2_to_11.png)

5. Tap the Tick mark at the bottom.&#x20;
6. You will get a pop up stating "Are you sure you want to finish receiving scanned messages"
7. Click **confirm**

<figure><img src="../../.gitbook/assets/shared image (2) (1).jpg" alt="" width="540"><figcaption></figcaption></figure>

### Result

The scanned containers are received.

## Tips

{% hint style="info" %}
**Back Office Monitoring**: View all reception updates and machine logs in the back office immediately after confirmation.
{% endhint %}

{% hint style="warning" %}
**Configuration Limits**: Sub-statuses are limited to what has been defined in your back-office configuration.
{% endhint %}

{% hint style="warning" %}
**Mandatory Proof Collection**: Ensure all mandatory proof, such as customer signatures or photos, is captured according to the Back Office sub-status configuration.
{% endhint %}

## Related topics

* [Deposit](README.md)
* [Group Management](../../images/group_management.md)
