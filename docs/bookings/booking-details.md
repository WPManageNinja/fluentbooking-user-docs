---
title: View All Bookings
description: View and manage all your FluentBooking reservations. List view, calendar view, upcoming and completed bookings, and booking details.
---

# View All Bookings

The Booking section in FluentBooking contains all the information about your reservations. You can also sort the bookings by host. Let's take a closer look at the Booking section to see how each option works.

## Bookings

When you click on the **Booking** tab from the top navigation bar, you’ll see a full list of your bookings.

## Booking View

You can see your bookings in two different ways: **List** and **Calendar**. If you prefer to see your bookings in a simple list format, select the **List** option. To see your bookings laid out by date, choose **Calendar** from the top-right corner.

### List View

By default, the system will show your bookings in **List** view first. Bookings are grouped by date, and every booking carries a status chip. Each status uses its own color, so you can tell **Pending**, **Completed**, and **Cancelled** bookings apart at a glance without reading each label.

Use the tabs on the left to switch between **Upcoming**, **Completed**, **Cancelled**, **All**, and **Recently Booked** bookings. The **Cancelled** tab shows a count of cancelled bookings. On the right, you can search by name or email, filter by **Event Types** or **Events**, and pick whose bookings to show.

**Upcoming Bookings:** This is where you can find information about your upcoming meetings. To see more details about a particular booking, just click on its row.

![List View](/images/bookings/booking-details/upcoming-booking-scaled.webp)

**Completed Bookings:** If you need a quick overview of your past reservations, visit the **Completed** section. It’s like an archive of your finished bookings. For more detailed information about completed bookings, click the row of the booking you want to see.

![Complete Bookings](/images/bookings/booking-details/completed-bookings-scaled.webp)

After opening a booking, you can easily delete completed bookings. Simply click the three-dots menu and then select the **Delete** button.

![Delete Button](/images/bookings/booking-details/complete-bookings-delete-scaled.webp)

**Recently Booked:** To check out your most recent reservations, go to the **Recently Booked** tab. This list is sorted by the date and time each booking was made, so the newest bookings appear first.

![Latest Bookings](/images/bookings/booking-details/latest-bookings-scaled.webp)

**Cancelled Bookings:** If a meeting is revoked by either the host or the guest, it will be moved to the **Cancelled** section. You can view the meeting time, participant names, and even payment statuses for these events. To review the reason for cancellation or additional participant notes, simply click the booking row.

![Cancelled](/images/bookings/booking-details/cancelled.webp)

**All Bookings:** For a comprehensive view of your booking details, the **All** section is where you'll find everything neatly organized.

![All Bookings](/images/bookings/booking-details/all--scaled.webp)

### Calendar View

> [!Note]
> Calendar View is only available in FluentBooking Pro.

Want to see all your bookings in one place? Just choose the **Calendar** option. You can look at your schedule by day, week, or month. Click on any booking to see the details or make quick changes.

**Day View:** Click on **Day** to see all your bookings for one day, hour by hour. It’s great if you have a busy schedule and want to stay on top of things.

![Calendar View](/images/bookings/booking-details/day-view-scaled.webp)

**Week View:** Select the **Week** view to see your bookings for the whole week. It helps you plan ahead and manage your time better.

![Week View](/images/bookings/booking-details/week-view-scaled.webp)


**Month View:** With the **Month** view, you can see everything you’ve booked for the month in one big calendar. It’s a clear way to track all your events and meetings.

If you need more details for specific events, just click on any day or event and you’re in.

**Exporting Bookings to CSV:** You can easily export your booking data for reporting or bookkeeping. Simply click the **Export CSV** icon located next to the search bar to download a full record of your filtered events directly to your device.

![Month View](/images/bookings/booking-details/monthly-booking-11.webp)

## View Specific Host's Bookings

If you'd like to focus on a particular host's bookings, open the host dropdown in the top-right corner and select their name. The dropdown starts on **My bookings**. Choose **All hosts** to see every host's bookings, or pick a single host. This provides a quick way to access all the bookings associated with that host.

![View Specific Host's Bookings](/images/bookings/booking-details/view-specific-host-scaled.webp)

## Booking Details: 360 view

At the top of every booking, a row of chips tells you where the booking stands. The status chip shows whether it is **Completed**, **Cancelled**, or another state. The payment chip, such as **Payment: Pending**, shows the payment status. A source chip, such as **FluentCart**, shows where the booking came from.

![Booking detail header with status, payment and source chips](/images/bookings/booking-details/booking-detail-header-chips.webp)

Along with the **Invitee** and **Meeting** information, you will have 360-degree insights into the whole booking details, including **upcoming bookings** and 3rd party activities such as **Webhook,FluentCRM, Google Calendar,** and **Zoom**.

You will also find the source of the booking if it came from any of your **Fluent Form** entries. Also, if you have this contact in the **FluentCRM** contact list, it will show the contact information on the sidebar.

### CRM Tags and Lists

The FluentCRM sidebar card also allows you to manage the attendee's tags and lists without leaving FluentBooking. Click the tag or list picker to add or remove items. Changes sync to FluentCRM instantly. This requires FluentCRM to be installed and the [FluentCRM integration](/fluentcrm-integration-with-fluentbooking) to be active for the event.

![Bookings In Details](/images/bookings/booking-details/booking-in-details-.webp)

### FluentCart Cart Profile

If FluentCart is active on your site, a **Cart Profile** widget appears in the sidebar with the attendee's purchase history — lifetime value, order count, average order value, and last purchase. This tells you whether you are speaking to a first-time enquiry or a returning customer before the meeting starts.

![Cart Profile Widget](/images/bookings/booking-details/cart-profile-widget.webp)

To set the connection up, see the [FluentCart integration](/fluentcart-integration-with-fluentbooking).

### Collapsing the Activity Log and Widgets

A long booking record can get busy. Click the header of the booking activity log or any sidebar widget to collapse it, and click it again to expand. Collapse the parts you do not need so the details you care about stay in view.

### Private Notes

> [!Note]
> Private notes are only available in FluentBooking Pro.

Private Notes allow you to save internal information related to a booking without showing it to the attendee. These notes are visible only to your team and are kept separate from the booking activity timeline.

To add a private note, enter a **Title** (optional) and your note in the **Write a note field**. By default, the note is kept private and visible only to your team.

You can also **enable Also add to [Contact Name]'s** **[FluentCRM](/fluentcrm-integration-with-fluentbooking) profile** to save the note to the attendee's FluentCRM contact profile. Click Add note to save the note.

After adding a note, you can use the **Edit** icon to update it or the **Delete** icon to remove it.

Private Notes are useful for keeping internal booking details, such as discussion topics, documents the attendee should bring, or other information your team needs to remember.

Notes can also be read and written by a connected AI client through [FluentBooking's MCP tools](/mcp-for-ai-agents).


![Private Note](/images/bookings/booking-details/private-note-3.webp)


## Manual Confirmation Email Sending

If a confirmation email didn’t reach the attendee, the admin can manually resend it without any hassle.

To do this, go to the **Bookings** section from the top navigation bar. Look for the booking you want to check and see if the email was sent. If it wasn’t, click on the **three-dot icon** next to that booking.

From the dropdown menu, click on **Send Confirmation Email**. Once you click it, the email will be sent again to the attendee automatically. You’ll also see a message confirming that the email was successfully sent.

![Manual Confirmation ](/images/bookings/booking-details/manual-confirmation.webp)

## Mark as Completed

If you want to manually mark a booking as completed, simply click on the **Mark As Completed** option for that booking. Once selected, the status will update, and the booking will appear under the **Completed** Bookings section.

![Mark as Completed](/images/bookings/booking-details/mark-as-complete-12.webp)

### Complete or Mark No Show for Each Guest in a Group Booking

In a group booking, you can update each guest on their own. Open the group booking, find the guest in the guest list, and click the three-dot (**⋯**) menu on that guest's row. Along with options like **Send Confirmation Email**, **Reschedule**, and **Cancel**, you will see:

- **Mark As Completed:** Marks only this guest as completed.
- **No Show:** Marks only this guest as a no-show.

Each option changes only the guest you picked. The other guests in the group stay as they are. These options appear only for guests who are scheduled or approved.

If you click **Mark As Completed** at the top of the booking details instead, FluentBooking marks the whole group. It completes only the guests who are still scheduled and leaves pending guests alone. If the booking you opened is still pending, confirm it first, then mark the group.

::: tip Important
Group bookings need [FluentBooking Pro](https://fluentbooking.com/pricing/).
:::

## Appointment Rebook

You can easily rebook an appointment for an attendee, and all the information fields will be filled in automatically.

To do this, go to the **Bookings** section and select the meeting you want to rebook. You’ll see the **Rebook** option. Just click on it, and the rebooking form will open with the previous details already filled in.

![Appointment Rebook](/images/bookings/booking-details/revoke-13.webp)

## Reschedule the Booking

If you need to reschedule a booking for an attendee, go to the **Bookings** section and click the **three-dot** icon next to the booking you want to change. Then, select the **Reschedule** option.

A reschedule window opens right there in the admin, letting you pick a new timezone, date, and time slot without leaving the page. See [Reschedule a Booking](/how-to-reschedule-a-booking) for the full walkthrough, including how to add a reason and override availability for an exception.

![Reschedule the Booking](/images/bookings/booking-details/reshedule-14.webp)

## Cancel or Delete a Booking

If you want to delete an attendee’s booking, click on the **Delete** option.

![Cancel or Delete a Booking](/images/bookings/booking-details/cancel-or-delete-15.webp)

A confirmation pop-up will appear. Just click **Yes, Delete** button to confirm and remove the booking.

![Delete Button](/images/bookings/booking-details/delete-button-16.webp)

To cancel a booking instead, click on the **Cancel** option. This will mark the booking as canceled without deleting it. For more details on how to cancel a booking, be sure to check out the related [article](/how-to-cancel-a-booking).

In FluentBookings, we've designed it to be easy for you to manage your booking details. Enjoy the simplicity!
