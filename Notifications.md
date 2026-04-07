Sniffnet allows configuring **custom notifications** to warn you about specific network events. <br>
You can set up notifications from the _Notifications_ tab of the application's settings.

<div align="center">
<img alt="" width="80%" src="img/settings_notifications.png">
</div>

By default, all notifications are disabled. <br>
You can decide to enable notifications for the following events:
- **data threshold exceeded**
- **new data exchanged from favorites**
- **new data exchanged from a blacklisted IP**

For each of these events, you can choose an **alert sound** to play when a notification is received
and, in case of data threshold exceeded notifications, you can specify a **custom threshold value** (expressed as number of bits, bytes, or packets) to trigger the notification.

> [!NOTE]
> 
> Threshold values are referred to amounts of data exchanged **each second**, comprehending both incoming and outgoing traffic.

> [!TIP]
> 
> In case you prefer to receive alerts that don't emit any sound, you can set to null the application's volume via the dedicated slider,
> or you can disable sounds for specific notification kinds.

This settings page also includes a checkbox to enable remote notifications forwarding to a custom endpoint;
such feature is described in the dedicated [Remote notifications](https://github.com/GyulyVGC/sniffnet/wiki/Remote-notifications) Wiki page.

***

The notifications received during a monitoring session are visible in the _Notifications_ page of the app.

<div align="center">
<img alt="" width="80%" src="img/notifications_page.png">
</div>

Events are listed from the **most recent** to the oldest,
and each notification includes details about the type of event, the timestamp of occurrence,
and other information depending on the specific event.

> [!TIP]
> 
> Enabling notifications is particularly useful when paired with a custom [filters configuration](https://github.com/GyulyVGC/sniffnet/wiki/Filters-configuration),
> as you can set up alerts for specific network conditions that you want to monitor closely.
