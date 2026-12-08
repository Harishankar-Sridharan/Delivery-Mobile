# Client Feedback at Signing

**Client feedback at signing** lets the customer leave a note or a comment, called a **reserve**, when they receive a delivery and sign for it on the driver's phone. The customer uses it to record remarks about the delivery, for example a damaged box, a missing item or a late arrival, before they sign. The reserve is saved with the proof of delivery, together with the signature, the name of the signatory and the photos, so that the planners can follow up on it in the back office.

## Before you begin

* Have an active account on the **Nomadia Delivery** mobile app, with a route published to you.
* Make sure your administrator has set the **Reserve** of the sub-status that you use to deliver, for example **Dropped at the doorstep**, to **Optional** or **Mandatory** in the back office. When it is set to **Hidden**, the app doesn't ask for a reserve. For more information, see [Set up the client feedback in the back office](#set-up-the-client-feedback-in-the-back-office).

## Feature overview

* **Reserve**: The customer's note or comment about the delivery, typed on the driver's phone before the signature.
* **Proof of Delivery settings**: In the back office, each sub-status has a **Proof of Delivery** section that sets what the app asks for when the driver uses this sub-status: **Receiver's name**, **Signature**, **Worker signature**, **Picture**, **Delivery notice**, **Reserve** and **Floor**.
* **Hidden, Optional or Mandatory**: Each setting is **Hidden** (the app doesn't show it), **Optional** (the app shows it, and the customer can leave it empty) or **Mandatory** (the delivery can't be confirmed until it is filled in).
* **Customer signature**: After the reserve, the customer enters the **Name of the signatory** and signs in **Signature of recipient**.

## Set up the client feedback in the back office

The administrator sets up the client feedback once for each sub-status. The driver doesn't need to do anything in the back office.

1. In the back office, go to **Configuration**, and then under **Customization**, click **Sub-statuses**.
2. Click the **Edit** icon of the sub-status that drivers use to deliver, for example **Dropped at the doorstep**.

<figure><img src=".gitbook/assets/ClientFeedback_001.jpg" alt="Sub-statuses page with the Edit icon of a sub-status"><figcaption><p>The Sub-statuses page</p></figcaption></figure>

3. In **Proof of Delivery**, set **Reserve** to **Optional** or **Mandatory**.
4. Check the other settings of the proof of delivery, for example set **Signature** to **Mandatory** so that the customer signs after the reserve.

<figure><img src=".gitbook/assets/ClientFeedback_002.jpg" alt="Proof of Delivery settings of a sub-status with the Reserve setting"><figcaption><p>The Reserve setting in the Proof of Delivery section of the sub-status</p></figcaption></figure>

5. Click **Save**.

### Result

When a driver delivers with this sub-status, the app asks the customer for a reserve before the signature.

## Enter the client feedback when delivering

1. Open the stop and deliver the parcels as usual: scan the parcels, and then take the photos if they are requested. For more information, see [Fullfilment - My Route](images/my_route.md).
2. When the reserve screen opens, hand the phone to the customer. The customer types their note or comment about the delivery in the text field. If the **Reserve** is **Mandatory**, the screen shows **You must enter a reserve**, and the delivery can't continue until the field is filled in.

<figure><img src=".gitbook/assets/statuschange-statuschange_timestamp_1_to_24.png" alt="Reserve screen with the text field" width="300"><figcaption><p>The reserve screen, where the customer types their feedback</p></figcaption></figure>

3. Tap the **right arrow** to continue.
4. On the **Customer signature** screen, the customer enters the **Name of the signatory** and signs in **Signature of recipient**.

<figure><img src=".gitbook/assets/statuschange-statuschange_timestamp_3_to_45.png" alt="Customer signature screen with the name of the signatory and the signature" width="300"><figcaption><p>The Customer signature screen</p></figcaption></figure>

5. Tap the **check mark**, and then tap **Confirm** to validate the delivery.

### Result

The delivery is confirmed. The reserve of the customer is saved with the proof of delivery, together with the signature, the name of the signatory and the photos, and it is sent to the back office.

## Tips

{% hint style="info" %}
**Let the customer write it**: Hand the phone to the customer for the reserve and the signature, so that the feedback is in their own words.
{% endhint %}

{% hint style="info" %}
**Optional or Mandatory**: Choose **Optional** to let customers leave feedback when they want, and **Mandatory** only for the deliveries where you always need a remark from the customer.
{% endhint %}

{% hint style="warning" %}
**Reserve is set per sub-status**: The reserve is asked only for the sub-statuses where it is set to **Optional** or **Mandatory**. Check each sub-status that your drivers use to deliver.
{% endhint %}

## Related topics

* [Fullfilment - My Route](images/my_route.md)
* [Status change](images/images/statuschange.md)
* [Opening Navigation Apps](opening-navigation-apps.md)
* [End-of-Tour Questionnaire](end-of-tour-questionnaire.md)
