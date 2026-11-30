# Shuttle Management - Negative Scenario

Manage shuttle operations and parcel scanning effectively within the mobile application. This feature ensures parcels are processed at the correct locations, preventing logistics errors, use this guide to handle scanning and resolve location-based errors.

## Before you begin

* Mobile application installed and updated.
* Valid user login credentials.&#x20;
* Active shuttle assignments for the current site.

<img src="../.gitbook/assets/shuttlemanagement-shuttlemanagement_timestamp_0_to_10.png" alt="" width="360">

## Feature overview

* **Shuttle Selection**: Choose the specific shuttle assigned to your current task,.
* **Apply Button**: Confirms the selection of the highlighted shuttle.
* **Start Button**: Activates the scanning interface for the selected shuttle,.

## Manage shuttle scanning and errors

1. Tap on **Shuttle**.

<img src="../.gitbook/assets/shuttlemanagement-shuttlemanagement_timestamp_0_to_10_to_0_to_18.gif" alt="" width="360">

2. Select the required shuttle from the list.
3. Tap **Apply**.

<img src="../.gitbook/assets/shuttlemanagement-shuttlemanagement_timestamp_0_to_23.png" alt="" width="360">



4. Tap **Start** to begin the process.&#x20;

<img src="../.gitbook/assets/shuttlemanagement-shuttlemanagement_timestamp_0_to_32.png" alt="" width="360">

5. Scan the **parcel** barcode.&#x20;

<img src="../.gitbook/assets/shuttlemanagement-shuttlemanagement_timestamp_0_to_36_to_0_to_43.gif" alt="" width="360">

**Troubleshooting**

If the scanned parcel is not assigned to your current site, a pop-up appears, The message states the package is not expected at the current site.&#x20;

<img src="../.gitbook/assets/shuttlemanagement-shuttlemanagement_timestamp_0_to_56.png" alt="" width="360">

### Result

The parcel is scanned for the selected shuttle. If the parcel isn’t expected at this site, a warning pop-up is displayed.

## Tips

{% hint style="warning" %}
**Incorrect Site Scanning**: Scanning a parcel at a site where it is not expected triggers a warning pop-up,.
{% endhint %}

## Related topics

* [No Route Mode](../no-route-mode/README.md)
* [Status change](images/statuschange.md)
