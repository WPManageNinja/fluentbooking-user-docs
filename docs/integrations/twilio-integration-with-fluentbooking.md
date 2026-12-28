---
title: Twilio SMS & WhatsApp Integration with FluentBooking
description: Send booking notifications via SMS and WhatsApp with Twilio. Connect Twilio and configure messaging in FluentBooking.
---

# Twilio/SMS/WhatsApp Integration with FluentBooking

[Twilio](https://www.twilio.com/en-us) is a powerful communication platform that allows messaging and other communication methods into their systems and applications. FluentBooking integrates with Twilio to send notifications via SMS/WhatsApp for booking events.


This guide explains how to integrate **Twilio with FluentBooking** to send event notifications via SMS and WhatsApp.

> [!Note]
> The Twilio SMS/WhatsApp integration is only available in FluentBooking Pro. You will need the [FluentBooking Pro](https://fluentbooking.com/pricing/) plugin to access this feature.

::: tip Important
You need a Twilio account with a verified phone number and at least one [host](/how-to-create-a-new-host) configured in FluentBooking before sending SMS or WhatsApp notifications.
:::


## Configure FluentBooking Integration with Twilio/SMS


To begin integrating Twilio with FluentBooking, follow these steps:


Start by navigating to the FluentBooking **Settings** and look for the **SMS** by Twilio where you can configure Twilio integration.


![Configure FluentBooking](/images/integrations/twilio-integration-with-fluentbooking/new-1.webp)


## Retrieve Twilio Credentials


To obtain the necessary credentials from Twilio, go to your [Twilio account](https://www.twilio.com/login).


On your Twilio account's homepage, you will find the Twilio Number and the credentials you need. Copy the following information from the **Account Info** section: **Account SID**, **Auth Token**, and **My Twilio phone number**.

![Twilio Credentials](/images/integrations/twilio-integration-with-fluentbooking/credential-1.webp)


**Paste** the copied credentials into the designated fields **SMS Number**, **WhatsApp Number (Optional)**, **Account SID**, and **Auth Token** on the FluentBooking Twilio configuration page. 

Afterward, click the **Save Settings** button to store this information. Once saved, you will see a confirmation message that your Twilio API integration is up and running.

![Twilio Credentials](/images/integrations/twilio-integration-with-fluentbooking/credential-2.webp)


## Setting Up WhatsApp Sandbox for FluentBooking

To receive notifications via WhatsApp you have set up WhatsApp sandbox in Twilio. Follow the below steps to complete the process.

### Connect to Sandbox

In the left-hand sidebar of the Twilio Console, click on **Messaging**. Select **Send a WhatsApp Message** to access the WhatsApp Sandbox setup.

Twilio will provide you with a **WhatsApp number and a code**. These are necessary for sandbox activation.


![Connect to Sansbox](/images/integrations/twilio-integration-with-fluentbooking/1-6.webp)

Create a new contact on your personal WhatsApp account using the provided WhatsApp number and send the code you got from Twilio.

![Connect to Sandbox](/images/integrations/twilio-integration-with-fluentbooking/2-6.webp)

### Business Initiated Message

Now you can send your business template notification message to your WhatsApp number here.


![Business Initiated Message](/images/integrations/twilio-integration-with-fluentbooking/3-7.webp)


### User-Initiated Conversation


In this step, reply to the notification from Twilio, which will appear as another **Message** notification in the Twilio WhatsApp Sandbox.

![User-Initiated Conversation](/images/integrations/twilio-integration-with-fluentbooking/4-5.webp)


### Wrapping Up

Once you have completed the previous steps, click **Next step**. You will be guided to a completion page, confirming that the configuration of your WhatsApp Sandbox is done.


![Wrapping Up](/images/integrations/twilio-integration-with-fluentbooking/5-3.webp)

By following these steps, you will have successfully set up the WhatsApp Sandbox.


## Setting Up SMS Notifications via Twilio

Now that you have integrated Twilio, you can set up SMS/WhatsApp notifications for your events. Visit the FluentBooking **Dashboard** and go to the **Calendars**.


You have the flexibility to change the SMS/WhatsApp notification settings for existing bookings or create new event types.


![SMS Notification](/images/integrations/twilio-integration-with-fluentbooking/3-6.webp)


You can personalize your SMS/WhatsApp notifications by specifying when to send them and editing the content.

![Notification](/images/integrations/twilio-integration-with-fluentbooking/4-4.webp)


If desired, you can select the default **Host Number** or you can give a **Custom Number** to receive notifications and create custom SMS messages. Also, you can include various shortcodes for additional customization, click on the three-dot button to get the shortcodes. Select the **Send** option that you want to receive notification via SMS or WhatsApp and then click the **Save SMS** button.


![Send Option](/images/integrations/twilio-integration-with-fluentbooking/new-3-1.webp)

## Send a Follow-up SMS After the Meeting

You can also send a follow-up by SMS once a meeting ends. In the **SMS Notification** settings of your event, you will find two follow-up templates:

- **Configure Follow-up SMS to Attendee:** Thanks the attendee and invites them to book again.
- **Configure Follow-up SMS to Organizer (You):** Tells you the meeting is complete.

Both are turned off by default. Click **Edit** on the one you want, write your message, and set the **Timing** in **Minutes After**, **Hours After**, or **Days After**. The time counts from the end of the meeting. Click **+ Add Another Follow-up** to send more than one, then click **Save SMS**.

Follow-up SMS works the same way as [follow-up emails](/email-notifications-for-events#sending-a-follow-up-after-the-meeting).

## Troubleshoot SMS Errors

If Twilio cannot send a message, the booking's activity log shows a **Twilio API Error** entry. The entry includes the reply from Twilio, so you can see why the message failed, such as an invalid number or wrong credentials.
