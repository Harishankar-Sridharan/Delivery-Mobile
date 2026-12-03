# End-of-Tour Questionnaire

The **end-of-tour questionnaire** is a survey that the driver fills in on the **Nomadia Delivery** mobile app when they finish their route and return to the agency. It records the condition of the vehicle after the route, for example the odometer reading, the fuel level and any new damage, and it can ask for photos of the vehicle. Together with the questionnaire filled in at the start of the route, it gives dispatchers a before-and-after view of each vehicle: for example, an odometer reading of 100 km at the start and 150 km at the end shows that the driver travelled 50 km. The answers and the photos are sent to the back office, where they are available in the route.

## Before you begin

* Have an active account on the **Nomadia Delivery** mobile app, with a route published to you.
* Make sure your administrator has created an active survey of the **Route end** type in the back office, with **Store all responses** turned on, and set it as the **After route survey** of your agency. For more information, see [Set up the end-of-tour questionnaire in the back office](#set-up-the-end-of-tour-questionnaire-in-the-back-office).

## Feature overview

* **Route start and route end surveys**: The back office has two vehicle surveys for routes. The **Route start** survey, for example a **Vehicle Check-In Survey**, is filled in before the route starts. The **Route end** survey, for example a **Vehicle Check-Out Survey**, is the end-of-tour questionnaire.
* **Before route survey and After route survey**: The agency settings in the back office define which survey is displayed at the start and at the end of the route.
* **Questions**: The administrator designs the questions in the back office, for example the driver name or ID, the vehicle type, the vehicle registration, a rating of the vehicle condition, the odometer reading, the fuel level and any new damage. Questions marked with a red asterisk (**\***) are required.
* **Conditional questions**: A question can be displayed only for some answers, for example **Describe the damage** only when the driver answers **Yes** to **Is there any new damage to the vehicle?**.
* **Two steps**: On the app, the questionnaire has two steps: **1 Questionnaire** and, if the survey asks for vehicle photos, **2 Photos**.
* **Survey responses and Photos**: In the back office, the answers are displayed in the **Survey responses** tab of the route, and the vehicle photos in the **Photos** tab, under **Route end**.

## Set up the end-of-tour questionnaire in the back office

The administrator sets up the questionnaire once. The driver doesn't need to do anything in the back office.

1. In the back office, go to **Configuration**, and then click **Configure the surveys**. The **Type** column shows the type of each survey.

<figure><img src=".gitbook/assets/EndOfTour_001.jpg" alt="Configure the surveys page with the Type column"><figcaption><p>The Configure the surveys page, with the type of each survey</p></figcaption></figure>

2. Click **Actions** > **Create**, enter an **Identifier** and a **Name**, and then in **Type**, select **Route end**.

<figure><img src=".gitbook/assets/EndOfTour_002.jpg" alt="Route end in the Type list of a new survey"><figcaption><p>Select Route end as the type of the survey</p></figcaption></figure>

3. Set **Status** to **Active**, and turn on **Store all responses** so that the answers are saved. To ask for vehicle photos after the questionnaire, turn on **Capture vehicle photos**, and then enter the **Number of pictures**.

<figure><img src=".gitbook/assets/EndOfTour_003.jpg" alt="Route end survey with Status, Store all responses and Capture vehicle photos"><figcaption><p>The settings of a Route end survey</p></figcaption></figure>

4. In the **Designer**, add the questions of the questionnaire, and then click **Save**.
5. Go to **Configuration** > **Manage agencies**, and then click the **Edit** icon of the agency.
6. In **Configuration**, in **After route survey**, select the survey, and then click **Save**. The **After route survey** field is displayed once a survey of the **Route end** type exists.

<figure><img src=".gitbook/assets/EndOfTour_004.jpg" alt="Before route survey and After route survey of an agency"><figcaption><p>The Before route survey and After route survey of an agency</p></figcaption></figure>

### Result

The end-of-tour questionnaire is displayed to the drivers of the agency when they finish their route.

## Fill in the end-of-tour questionnaire

1. When all the stops of your route are done, open the route and tap **Finish my route**.

<figure><img src=".gitbook/assets/OfflineMode_Mobile_006.jpg" alt="Finish my route button" width="300"><figcaption><p>The Finish my route button</p></figcaption></figure>

2. In **Finish the round**, tap **Finish**.

<figure><img src=".gitbook/assets/OfflineMode_Mobile_005.jpg" alt="Finish the round confirmation" width="300"><figcaption><p>Confirm that you want to finish the round</p></figcaption></figure>

3. The questionnaire opens straight away. The header shows **Route end** and the name of the survey, for example **Vehicle Check-Out Survey**, with the steps **1 Questionnaire** and **2 Photos**.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_001.jpg" alt="End-of-tour questionnaire opened after the end of the route" width="300"><figcaption><p>The end-of-tour questionnaire opens after you finish the round</p></figcaption></figure>

4. Answer the questions, for example the **Odometer reading (km)**, the **Fuel level** and **Is there any new damage to the vehicle?**. If you answer **Yes**, describe the damage in the field that is displayed. Answer all the questions marked with a red asterisk (**\***).
5. Tap **Complete**.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_002.jpg" alt="Questionnaire answered with the damage description and the Complete button" width="300"><figcaption><p>Answer the questions, and then tap Complete</p></figcaption></figure>

6. If the survey asks for vehicle photos, the **Vehicle photos** step opens. It shows how many photos to take, for example **0 / 1 photos**. Tap **Take a photo**.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_003.jpg" alt="Vehicle photos step with the Take a photo button" width="300"><figcaption><p>The Vehicle photos step</p></figcaption></figure>

7. Take the photo of the vehicle, and then tap the **check mark** to keep it. Tap **X** to take it again.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_004.jpg" alt="Camera with the check mark to keep the photo" width="300"><figcaption><p>Keep the photo with the check mark</p></figcaption></figure>

8. When all the photos are taken, for example **1 / 1 photos**, tap **Next**. To delete a photo, tap the **X** on its thumbnail.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_005.jpg" alt="Vehicle photos step with one photo and the Next button" width="300"><figcaption><p>The photo is added, and Next is available</p></figcaption></figure>

### Result

Your route is finished, and the app returns to the **Dashboard**. Your answers and your photos are sent to the back office, and the synchronization bar shows **Synced just now**.

<figure><img src=".gitbook/assets/EndOfTour_Mobile_006.jpg" alt="Dashboard after the end-of-tour questionnaire" width="300"><figcaption><p>The dashboard after the questionnaire is sent</p></figcaption></figure>

## View the answers and the photos in the back office

1. In the back office, go to the **Missions** page, and then open the route by clicking its **Edit** icon.
2. Click the **Survey responses** tab.
3. In **Surveys**, select the route end survey, for example **Vehicle Check-Out Survey**, and then click **Load**. The answers of the driver are displayed.

<figure><img src=".gitbook/assets/EndOfTour_005.jpg" alt="Survey responses tab with the answers of the Vehicle Check-Out Survey"><figcaption><p>The answers of the end-of-tour questionnaire in the Survey responses tab</p></figcaption></figure>

4. Click the **Photos** tab. The vehicle photos are listed under **Route end**, with their date and time. To save them, click **Download**.

<figure><img src=".gitbook/assets/EndOfTour_006.jpg" alt="Photos tab with the Route end photo"><figcaption><p>The vehicle photo under Route end in the Photos tab</p></figcaption></figure>

### Result

You see the condition of the vehicle at the end of the route. Compare the answers with those of the route start survey to check the condition of the vehicle and the distance travelled during the route.

## Tips

{% hint style="info" %}
**Photos come after Complete**: The **Photos** step opens only after you tap **Complete** in the questionnaire. Tapping **Photos** at the top of the screen before that does nothing.
{% endhint %}

{% hint style="info" %}
**No questionnaire set**: If the agency has no **After route survey**, no questionnaire is displayed: when the driver taps **Finish**, the app returns straight to the **Dashboard**.
{% endhint %}

{% hint style="info" %}
**Compare start and end**: Ask the same questions in the route start and route end surveys, such as the odometer reading and the fuel level, so that dispatchers can compare the vehicle before and after the route.
{% endhint %}

{% hint style="warning" %}
**Store all responses**: If **Store all responses** is turned off for the survey, the answers aren't saved and the **Survey responses** tab of the route stays empty.
{% endhint %}

{% hint style="info" %}
**Keep it short**: Ask only the questions and the photos you need, so that drivers can finish their day quickly.
{% endhint %}

## Related topics

* [Fullfilment - My Route](images/my_route.md)
* [Offline Mode](main_actions/offline-mode.md)
* [Configuring Customized Surveys](https://nomadia-docs.gitbook.io/delivery/administrator-guide/15-13-configuring-customized-surveys)
* [Vehicle Condition Photos](https://nomadia-docs.gitbook.io/delivery/administrator-guide/15-13-configuring-customized-surveys/vehicle-condition-photos)
