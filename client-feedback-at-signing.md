# Client Feedback at Signing

**Client feedback at signing** lets the customer leave a note or a comment, called a **reserve**, when they receive a delivery and sign for it on the driver's phone. The customer uses it to record remarks about the delivery, for example a damaged box, a missing item or a late arrival, before they sign. The reserve is saved with the proof of delivery, together with the signatures and the photos, so that the planners can follow up on it in the back office.

## Before you begin

* Have an active account on the **Nomadia Delivery** mobile app, with a route published to you.
* Make sure your administrator has set the **Reserve** of the sub-status that you use to deliver, for example **Dropped at the doorstep**, to **Visible** or **Mandatory** in the back office. When it is set to **Hidden**, the app doesn't ask for a reserve. For more information, see [Set up the client feedback in the back office](#set-up-the-client-feedback-in-the-back-office).

## Feature overview

* **Reserve**: The customer's note or comment about the delivery, typed on the driver's phone before the signature.
* **Proof of Delivery settings**: In the back office, each sub-status has a **Proof of Delivery** section that sets what the app asks for when the driver uses this sub-status: **Receiver's name**, **Signature**, **Worker signature**, **Picture**, **Delivery notice**, **Reserve** and **Floor**.
* **Hidden, Visible or Mandatory**: Each setting is **Hidden** (the app doesn't show it), **Visible** (the app shows it) or **Mandatory** (the delivery can't be confirmed until it is filled in).
* **Customer signature**: After the reserve, the customer signs in **Signature of recipient**. Depending on the settings of the sub-status, the driver then signs in **Signature of delivery man**.
* **Logs**: In the back office, the reserve is shown in the **Logs** of the mission, with the sub-status, the signatures and the photos of the delivery.

## Set up the client feedback in the back office

The administrator sets up the client feedback once for each sub-status. The driver doesn't need to do anything in the back office.

1. In the back office, go to **Configuration**, and then under **Customization**, click **Sub-statuses**.
2. Click the **Edit** icon of the sub-status that drivers use to deliver, for example **Dropped at the doorstep**.

<figure><img src=".gitbook/assets/ClientFeedback_001.jpg" alt="Sub-statuses page with the Edit icon of a sub-status"><figcaption><p>The Sub-statuses page</p></figcaption></figure>

3. In **Proof of Delivery**, set **Reserve** to **Visible** or **Mandatory**.
4. Check the other settings of the proof of delivery, for example set **Signature** to **Mandatory** so that the customer signs after the reserve.

<figure><img src=".gitbook/assets/ClientFeedback_002.jpg" alt="Proof of Delivery settings of a sub-status with the Reserve setting"><figcaption><p>The Reserve setting in the Proof of Delivery section of the sub-status</p></figcaption></figure>

5. Click **Save**.

### Result

When a driver delivers with this sub-status, the app asks the customer for a reserve before the signature.

## Enter the client feedback when delivering

1. Open the stop and scan the parcel. You can also tap the **keyboard** icon and type the barcode of the parcel. For more information, see [Fullfilment - My Route](images/my_route.md).
2. Swipe **Now delivers** to the right.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_001.jpg" alt="Now delivers and Do not deliver options after scanning a parcel" width="300"><figcaption><p>Swipe Now delivers to deliver the parcel</p></figcaption></figure>

3. On the **Reason** screen, swipe the sub-status where the reserve is set, for example **Dropped at the doorstep**.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_002.jpg" alt="Reason screen with the Dropped at the doorstep sub-status" width="300"><figcaption><p>The Reason screen</p></figcaption></figure>

4. If the **Other actions** screen opens, tap the **right arrow**.
5. Take the photos of the delivery if they are requested, and then tap **Next**.
6. When the reserve screen opens, hand the phone to the customer. The customer types their note or comment about the delivery in the text field, for example **Box slightly damaged on one corner**.
7. Tap the **right arrow** to continue.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_003.jpg" alt="Reserve screen with the customer's note and the right arrow" width="300"><figcaption><p>The reserve screen, where the customer types their feedback</p></figcaption></figure>

8. On the **Customer signature** screen, the customer signs in **Signature of recipient**, and then taps the **right arrow**.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_004.jpg" alt="Customer signature screen with the signature of the recipient" width="300"><figcaption><p>The Customer signature screen</p></figcaption></figure>

9. If **Signature of delivery man** is requested, sign in the box, and then tap the **check mark**.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_005.jpg" alt="Signature of delivery man screen with the check mark" width="300"><figcaption><p>The driver signs after the customer</p></figcaption></figure>

10. Tap **Confirm** to validate the delivery.

<figure><img src=".gitbook/assets/ClientFeedback_Mobile_006.jpg" alt="Validate delivery confirmation with the Confirm button" width="300"><figcaption><p>Confirm the delivery</p></figcaption></figure>

### Result

The delivery is confirmed. The reserve of the customer is saved with the proof of delivery, together with the signatures and the photos, and it is sent to the back office.

## View the client feedback in the back office

1. In the back office, go to **Missions**, and then click the **Edit** icon of the delivered mission.
2. Click **Logs**.
3. In the **Delivered** event, click **Learn more**.

<figure><img src=".gitbook/assets/ClientFeedback_003.jpg" alt="Logs of a delivered mission with the Reserve of the customer"><figcaption><p>The reserve in the Logs of the mission</p></figcaption></figure>

### Result

The **Reserve** line shows the customer's note, together with the sub-status, the signature of the recipient, the signature of the driver and the photos of the delivery. For more information, see [Mission Logs](https://nomadia-docs.gitbook.io/delivery/operations-guide/8-6-missions/mission-logs).

## Tips

{% hint style="info" %}
**Let the customer write it**: Hand the phone to the customer for the reserve and the signature, so that the feedback is in their own words.
{% endhint %}

{% hint style="info" %}
**Visible or Mandatory**: Choose **Visible** to let customers leave feedback when they want, and **Mandatory** only for the deliveries where you always need a remark from the customer.
{% endhint %}

{% hint style="info" %}
**Take clear photos**: The app refuses photos that are too dark and shows **Insufficient quality**. Turn on the torch in the camera screen if needed.
{% endhint %}

{% hint style="warning" %}
**Reserve is set per sub-status**: The reserve is asked only for the sub-statuses where it is set to **Visible** or **Mandatory**. Check each sub-status that your drivers use to deliver.
{% endhint %}

## Related topics

* [Fullfilment - My Route](images/my_route.md)
* [Status change](images/images/statuschange.md)
* [Opening Navigation Apps](opening-navigation-apps.md)
* [End-of-Tour Questionnaire](end-of-tour-questionnaire.md)
