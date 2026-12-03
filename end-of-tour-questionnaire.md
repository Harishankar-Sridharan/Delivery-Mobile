# End-of-Tour Questionnaire

The **end-of-tour questionnaire** is a survey that the driver fills in on the **Nomadia Delivery** mobile app when they finish their route and return to the agency. It records the condition of the vehicle after the route, for example the fuel level, the odometer reading and any damage. Together with the questionnaire filled in at the start of the route, it gives dispatchers a before-and-after view of each vehicle: for example, an odometer reading of 100 km at the start and 150 km at the end shows that the driver travelled 50 km. The answers are sent to the back office, where they are available in the route.

## Before you begin

* Have an active account on the **Nomadia Delivery** mobile app, with a route published to you.
* Make sure your administrator has created an active survey of the **Route end** type in the back office, with **Store all responses** turned on, and assigned it to your agency or your subcontractor. For more information, see [Configuring Customized Surveys](https://nomadia-docs.gitbook.io/delivery/administrator-guide/15-13-configuring-customized-surveys).

## Feature overview

* **Route start and route end surveys**: The back office has two vehicle surveys for routes. The **Route start** survey, for example a **Vehicle Check-In Survey**, is filled in before the route starts. The **Route end** survey, for example a **Vehicle Check-Out Survey**, is the end-of-tour questionnaire.
* **Questions**: The administrator designs the questions in the back office, for example the driver name or ID, the vehicle type, the vehicle registration, a rating of the vehicle condition, the fuel level, the odometer reading and any damage to the vehicle.
* **Mandatory questions**: Questions marked as required must be answered before the driver can submit the questionnaire.
* **Vehicle photos**: If the survey has **Capture vehicle photos** turned on, the app opens the in-app camera after the questionnaire so that the driver can take photos of the vehicle. For more information, see [Vehicle Condition Photos](https://nomadia-docs.gitbook.io/delivery/administrator-guide/15-13-configuring-customized-surveys/vehicle-condition-photos).
* **Survey responses**: The answers are saved to the route. In the back office, they are displayed in the **Survey responses** tab of the route.

## Set up the end-of-tour questionnaire in the back office

The administrator sets up the questionnaire once. The driver doesn't need to do anything in the back office.

1. In the back office, go to **Configuration**, and then click **Configure the surveys**. The **Type** column shows the type of each survey.

<figure><img src=".gitbook/assets/EndOfTour_001.jpg" alt="Configure the surveys page with the Type column"><figcaption><p>The Configure the surveys page, with the type of each survey</p></figcaption></figure>

2. Click **Actions** > **Create**, enter an **Identifier** and a **Name**, and then in **Type**, select **Route end**.

<figure><img src=".gitbook/assets/EndOfTour_002.jpg" alt="Route end in the Type list of a new survey"><figcaption><p>Select Route end as the type of the survey</p></figcaption></figure>

3. Set **Status** to **Active**, and turn on **Store all responses** so that the answers are saved. To ask for vehicle photos after the questionnaire, turn on **Capture vehicle photos**.

<figure><img src=".gitbook/assets/EndOfTour_003.jpg" alt="Route end survey with Status, Store all responses and Capture vehicle photos"><figcaption><p>The settings of a Route end survey</p></figcaption></figure>

4. In the **Designer**, add the questions of the questionnaire, and then click **Save**.
5. Assign the survey to the agency or the subcontractor whose drivers must fill it in. For more information, see [Configuring Customized Surveys](https://nomadia-docs.gitbook.io/delivery/administrator-guide/15-13-configuring-customized-surveys).

### Result

The end-of-tour questionnaire is displayed to the drivers of the agency or the subcontractor when they finish their route.

## Fill in the end-of-tour questionnaire

1. When all the stops of your route are done, open the route and tap **Finish my route**.

<figure><img src=".gitbook/assets/OfflineMode_Mobile_006.jpg" alt="Finish my route button" width="300"><figcaption><p>The Finish my route button</p></figcaption></figure>

2. In **Finish the round**, tap **Finish**.

<figure><img src=".gitbook/assets/OfflineMode_Mobile_005.jpg" alt="Finish the round confirmation" width="300"><figcaption><p>Confirm that you want to finish the round</p></figcaption></figure>

3. The end-of-tour questionnaire opens. Answer the questions, for example the fuel level, the odometer reading and any damage to the vehicle. Answer all the questions marked as required.
4. Submit the questionnaire.
5. If the app opens the camera, take the requested photos of the vehicle.

### Result

Your route is finished, and your answers are sent to the back office with the route.

## View the answers in the back office

1. In the back office, go to the **Missions** page, and then open the route by clicking its **Edit** icon.
2. Click the **Survey responses** tab.
3. In **Surveys**, select the route end survey, and then click **Load**.

<figure><img src=".gitbook/assets/VehiclePhotos_007.jpg" alt="Survey responses tab of a route in the back office"><figcaption><p>The Survey responses tab of a route: select the survey and click Load</p></figcaption></figure>

### Result

The answers of the driver are displayed. Compare them with the answers of the route start survey to check the condition of the vehicle and the distance travelled during the route.

## Tips

{% hint style="info" %}
**Compare start and end**: Ask the same questions in the route start and route end surveys, such as the odometer reading and the fuel level, so that dispatchers can compare the vehicle before and after the route.
{% endhint %}

{% hint style="warning" %}
**Store all responses**: If **Store all responses** is turned off for the survey, the answers aren't saved and the **Survey responses** tab of the route stays empty.
{% endhint %}

{% hint style="info" %}
**Keep it short**: Ask only the questions you need, so that drivers can finish their day quickly.
{% endhint %}

## Related topics

* [Fullfilment - My Route](images/my_route.md)
* [Offline Mode](main_actions/offline-mode.md)
* [Configuring Customized Surveys](https://nomadia-docs.gitbook.io/delivery/administrator-guide/15-13-configuring-customized-surveys)
* [Vehicle Condition Photos](https://nomadia-docs.gitbook.io/delivery/administrator-guide/15-13-configuring-customized-surveys/vehicle-condition-photos)
