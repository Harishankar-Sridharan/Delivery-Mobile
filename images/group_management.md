# Group Management

Group management allows multiple processes or missions to be grouped together inside a container, pallet, or transport unit. This feature helps dispatchers organize items into single entities for easier transport tracking. Users can complete the grouping process quickly by scanning items and assigning them to specific containers.

## Before you begin

* Prerequisites: Ensure the **can aggregate several missions** setting is enabled for your container types.
* System Requirements: Access to the **Main actions** menu in the mobile application.
* From the **Main actions** screen, scroll down to find the management options.
* Tap on **Group Management** to open the feature.

<figure><img src="../.gitbook/assets/Group Management 1.jpg" alt="" width="540"><figcaption></figcaption></figure>

## Feature overview

* **Barcode Scanner**: Use this tool at the bottom of the screen to identify machines.
* **Set an Address**: This field allows you to assign a destination to the container.
* **Type of Container**: This dropdown menu provides options like **Pallet**, **Parcel**, or **Parts**.

## Create a machine group

1. Open the **Group Management** page from the main menu.
2. Tap the scan icon to scan the first missions.

<img src="../.gitbook/assets/mobile-group_management_timestamp_0_to_27.png" alt="" width="540">

3. Tap and scan additional machines to add them to the same group.

<figure><img src="../.gitbook/assets/mobile-group_management_timestamp_1_to_03_to_1_to_16.gif" alt="" width="540"><figcaption></figcaption></figure>

4. Tap the tick mark once all missions are scanned.
5. **Optional:** Set an address if you want to assign a different address to the container..

<img src="../.gitbook/assets/mobile-group_management_timestamp_1_to_24.png" alt="" width="540">

6. Search for an address from the global address list.

<img src="../.gitbook/assets/mobile-group_management_timestamp_1_to_29_to_1_to_36.gif" alt="" width="540">

7. Tap **Type of Container** and select the appropriate unit from the menu.
8. Scan the container **Barcode** or tap the tick mark to proceed.

<img src="../.gitbook/assets/mobile-group_management_timestamp_1_to_43_to_1_to_54.gif" alt="" width="540">

6. Tap **Confirm** to complete the grouping.

If you see a "No address selected" popup, the system will use the **Agency of Address** by default.

<img src="../.gitbook/assets/mobile-group_management_timestamp_2_to_32.png" alt="" width="540">

7. The selected missions are grouped into a container in the Back Office.

<figure><img src="../.gitbook/assets/msedge_M9O9i0qlrG.png" alt="" width="563"><figcaption></figcaption></figure>

### Result

The selected missions are grouped into one container, and the group is visible in the back office.

## Ungroup a child mission

1. On the **Ungroup** page, tap the **Scan** icon for the container.

<figure><img src="../.gitbook/assets/Ungroup 1.jpg" alt="" width="563"><figcaption></figcaption></figure>

2. Select the child mission(s) to be ungrouped and tap the **Tick** icon.

<figure><img src="../.gitbook/assets/Un group 2.jpg" alt="" width="563"><figcaption></figcaption></figure>

3. Tap **Confirm** to proceed with the ungroup operation.
4. The selected mission(s) will be successfully removed from the group.
5. The updated mission status can be viewed in the Back Office.

<figure><img src="../.gitbook/assets/msedge_vemy1ZWtAv.png" alt="" width="563"><figcaption></figcaption></figure>

### Result

The selected missions are removed from the group, and their updated status is visible in the back office.

## Tips

{% hint style="info" %}
**Quick Location**: Use **Around Me** to filter addresses near your current GPS location.
{% endhint %}

{% hint style="warning" %}
**Prerequisite Configuration**: Ensure that the **Can Aggregate Several Missions** option is enabled before creating child missions. This setting allows multiple missions to be grouped and managed as child missions within a single container.
{% endhint %}

## Related topics

* [Deposit](../main_actions/deposit/README.md)
* [Receipt](../main_actions/deposit/receipt.md)
* [Docking](docking.md)
