---
title: Set Email Notifications for a Booking
description: Configure FluentBooking event email templates, toggles, shortcodes, and CC routing for notifications.
---

# Email Notifications 

FluentBooking allows you to send automatic email notifications for various actions like booking confirmation, reminders, follow-ups after the meeting, rescheduling, and cancellations. These notifications keep both you and your attendees updated throughout the booking lifecycle.

In this guide, you learn how to configure and customize these email notification settings for your specific booking events.

::: tip Important
You need at least one booking calendar and event before you edit notification templates—see [Create New Events](/how-to-create-new-events) if you have not set one up yet.
:::

## Accessing Email Notification Settings

1. Open your FluentBooking **dashboard**.
2. From the top navigation bar, click **Calendars** to view your booking events.
3. Find the event you want to manage (for example, **Growth Strategy Discovery Call**) and open its settings.
4. In the left sidebar, click **Email Notification**.

Here you see a list of pre-configured notification templates grouped into two main categories: **Notification Settings** and **Other Notifications**.

![Email notification settings](/images/host-events/email-notifications-for-events/email-notification-02-scaled.webp)

## Managing and Toggling Notifications

Each notification template can be turned on or off using its row controls.

- **To turn a notification on or off:** Use the blue toggle on the far right of any notification row.
- **Disabled notifications:** When a notification is disabled, its toggle turns gray, the row text fades, and a red **Disabled** badge appears next to the action button (as on the **Configure Meeting Reminder to Organizer** row).
- **To edit:** Click **Edit** next to any trigger to change its content and settings.

![Enable or disable notifications](/images/host-events/email-notifications-for-events/enable-notificstion-scaled.webp)

## Customizing a Notification Template

When you click **Edit** on a core template for example, **Booking Confirmation Email to Attendee** a dedicated editing modal opens.

![Customize a notification template](/images/host-events/email-notifications-for-events/email-notification-configuration-03.webp)

- **Subject:** Enter the subject line for the email. Click the three-dot (**...**) icon inside the field to open the shortcode selector and inject data such as <span v-pre>`{{host.name}}`</span> or <span v-pre>`{{guest.full_name}}`</span>.
- **Email body layout:** The body field includes an editor with **Visual** and **Code** tabs, plus **Add media**. You can place dynamic tags (for example, <span v-pre>`{{booking.event_name}}`</span>) directly in the message.
- **Add Shortcodes:** Use the **Add Shortcodes** drop-down above the formatting bar to browse and insert available data tags.
- **Status:** Ensure **Enable this notification email** at the bottom is checked.
- **Save:** Click the blue **Save Email** button to apply your updates.

![Customize a notification template](/images/host-events/email-notifications-for-events/booking-confirmation-email-notification-04.webp)

## Sending a Follow-up After the Meeting

Follow-up emails go out after a meeting ends. Use them to thank your attendee and invite them to book again, or to remind yourself to wrap up the booking. Both follow-ups are turned off by default.

You can find two follow-up templates in the **Notification Settings** list:

- **Configure Follow-up Email to Attendee:** Thanks the attendee for the meeting and links to book again.
- **Configure Follow-up Email to Organizer (You):** Tells you the meeting is complete and links to the booking.

![Follow-up email templates in the Notification Settings list](/images/host-events/email-notifications-for-events/follow-up-email-list.webp)

To set up a follow-up, click **Edit** on the follow-up you want to send. The editing modal works the same way as the other templates, with one extra **Timing** field.

![Follow-up email editor with the Timing field set to 1 Hours After](/images/host-events/email-notifications-for-events/follow-up-email-timing.webp)

- **Subject and Email Body:** Edit the default message or write your own. You can use the same shortcodes as the other templates.
- **Timing:** Enter a number and pick **Minutes After** (up to 59), **Hours After** (up to 24), or **Days After** (up to 99). The time counts from the end of the meeting, not the start. The default is 1 hour after.
- **+ Add Another Follow-up:** Click this to send more than one follow-up from the same template. For example, send a thank-you an hour later and a check-in a week later.
- **Status:** Check **Enable this notification email**, then click **Save Email**.

A few things to know about follow-ups:

- For group events, the organizer follow-up goes out once for the whole meeting, not once per attendee. It is only skipped if every attendee cancels.
- If a follow-up time has already passed when the booking is made, that follow-up is skipped.
- If a booking is rescheduled, the follow-up moves to the new meeting time instead of being sent twice.

::: tip Important
Want to send the same follow-up by SMS? Set it up under **SMS Notification** with the [Twilio integration](/twilio-integration-with-fluentbooking#send-a-follow-up-sms-after-the-meeting). SMS needs [FluentBooking Pro](https://fluentbooking.com/pricing/).
:::

## Customizing Other Notification Settings (with routing options)

The **Other Notifications** section covers transactional workflows such as manual scheduling approvals or rejections. When you customize admin-focused workflows—for example, **Booking Approval Request to Host**—the editing modal includes extra controls.

- **Subject and body:** Customize the approval subject and body. You can structure the message with headings, dividers, and time-specific tags such as <span v-pre>`{{booking.start_date_time_for_host}}`</span>.
- **Additional recipients:** Use the input box to enter email addresses separated by commas. Each address is copied (**CC**) on the notification so administrative teams or assistant hosts stay informed.
- **Status:** Confirm **Enable this notification email** is checked.
- **Save:** Click the blue **Save Email** button to update the workflow.

![Other notifications and routing](/images/host-events/email-notifications-for-events/other-email-noptification-scaled.webp)
