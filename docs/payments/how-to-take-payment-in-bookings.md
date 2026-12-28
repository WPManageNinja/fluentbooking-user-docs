---
title: Set Up Payments
description: Enable payments for your events—Stripe, PayPal, WooCommerce, or offline. Setup and configure your first paid booking in FluentBooking.
---

# Set Up Payments

FluentBooking provides a complete solution to accept payments for your services. You can connect popular gateways like Stripe and PayPal, use WooCommerce, or even accept offline payments. This guide will walk you through the entire process, from initial setup to configuring your first paid event.

>[!Note]
>Native payment methods (Stripe, PayPal, and Offline Payment), WooCommerce checkout, and coupons are only available in **FluentBooking Pro**. In the free version, you can still take payments through [FluentCart](/fluentcart-integration-with-fluentbooking).

## Enable the Global Payment Module

Before you can use the native payment methods (Stripe, PayPal, or Offline Payment), you must first activate the main payment module. [FluentCart checkout](#use-fluentcart-checkout-recommended) does not need it.

Start by going to the **Settings** menu at the top of your dashboard. In the left sidebar, click on **Payment**, then select **Payment Settings**. Now, switch on the **Enable Payment Module** option.

After that, configure the global currency settings:

- **Currency:** Select your business currency.
- **Number Format:** Choose the style for displaying prices.
- **Currency Position:** Select where the currency symbol appears (Left, Right, Left Space, and Right Space).

Once that’s done, click the **Save Settings** button.

![Configure the Global Currency Settings](/images/payments/how-to-take-payment-in-bookings/payment-settings-1-scaled.webp)

## Set Up a Payment Gateway

After enabling the module, you must connect at least one payment method to process transactions.

While in the **Payment** settings, click on the **Payment Methods** sub-menu. Select the tab for the payment gateway you want to configure: **Stripe**, **PayPal**, or **Offline Payment**.

Fill in the required details for your chosen gateway. For example, to use PayPal, you will need to enable it, set the payment mode, and enter your PayPal email address. Click the **Save Settings** button.

For detailed instructions on each gateway, please see our guides:

- [How to set up Stripe Payment with FluentBooking](/stripe-integration-with-fluent-booking)
- [How to set up PayPal Payment with FluentBooking](/paypal-integration-with-fluentbooking)
- [How to set up Offline Payment with FluentBooking](/offline-payment-for-booking)
- [How to use Multiple Payment Methods in one Booking](/take-multi-payments)

![Payment Method](/images/payments/how-to-take-payment-in-bookings/payment-methods-02-1-scaled.webp)

## Configure Payments for an Event

To set up payments for a specific booking, click the **Calendars** section in your FluentBooking dashboard. Find the booking you want to update, then click the **Edit** button.

![Configure Payments for an Event](/images/payments/how-to-take-payment-in-bookings/edit-events-02-scaled.webp)

Now, select the **Payment Settings** option and choose the checkbox that says **Enable this event as Paid and collect payment on booking**. If you price the event by duration, you can also turn on **Enable Multiple Payment Options Based on Duration**—see [Multiple Pricing Options](/take-multi-payments) for details.

After that, you will see three payment **Checkout Methods**. Choose one option for your event Booking.

### Use Native Payment Methods by FluentBooking

FluentBooking lets you accept payments using built-in options like **Stripe**, **PayPal**, or even **Offline** payments. Turn on the **Enable Stripe Payment Method**, **Enable PayPal Payment Method**, and **Enable Offline Payment Method** checkboxes for whichever gateways you want to offer guests.

Once you’ve selected your preferred payment method(s), head to the **Booking Payment Items** section. Here, you can enter the name of your service or items and set the price.

If you need to add more services or items, click the **Add More Item** button and fill in the details. After setting everything up, click the **Save Changes** button to save your settings.

![Payment Settings](/images/payments/how-to-take-payment-in-bookings/payment-settings-03-scaled.webp)

## When a Payment Arrives Late

If a guest pays after a pending booking has already been cancelled or rejected and its time slot released, FluentBooking records the payment on the booking, adds a note to the activity log, and emails the hosts. The booking stays cancelled, so you can decide whether to rebook the guest or refund the payment. This works for Stripe and PayPal, which need [FluentBooking Pro](https://fluentbooking.com/pricing/), as well as [FluentCart](/fluentcart-integration-with-fluentbooking#when-a-payment-arrives-late) and [Fluent Forms](/fluent-form-integration-with-fluentbooking#when-a-payment-arrives-late) bookings.

A failed payment holds the time slot the same way an unpaid one does. Once the auto-cancel time passes, the booking is cancelled and the slot opens up for other people.

## Set How Long an Unpaid Booking Is Held

FluentBooking holds the time slot while a guest completes the payment. If the guest does not pay in time, the booking is cancelled and the slot opens up again. 

To choose how long the slot is held, go to **Settings → General** and set **Mark booking as cancelled automatically after**. The default is **10 Minutes**.

This option only appears when at least one payment method is active on your site. If you do not see it, enable a payment method first. Click **Save Settings** to apply your change.

For Stripe, the checkout page also expires shortly after this time, so a guest cannot pay on a stale page.

![Mark booking as cancelled automatically after setting in General Settings](/images/payments/how-to-take-payment-in-bookings/auto-cancel-unpaid-bookings.webp)



## Use FluentCart Checkout (Recommended)

If you want a modern, high-converting checkout experience, use the **FluentCart** integration. You must have the **FluentCart plugin installed and activated** to use this feature.

If it is not installed yet, go to **Settings → Advanced Features & Addons**, and click **Install FluentCart** under **Recommended Plugins and Addons**.

![FluentCart Plugin Install](/images/payments/how-to-take-payment-in-bookings/fluentcart-payment.webp)

Now, select Use **FluentCart Checkout** from the **Checkout Method** options. Choose from your existing **FluentCart Products**. The booking price will automatically sync with the product price set in FluentCart.

This method lets you use FluentCart features such as Coupons and Order Bumps (Order Bumps require FluentCart Pro). You can also create a new product by clicking the **+ New** button.

After that, click **Save Changes** button to finalize.

![FluentCart Product](/images/payments/how-to-take-payment-in-bookings/add-fluentcart-products.webp)

### Use WooCommerce Checkout

If you’d like to use **WooCommerce Checkout** to accept payments for your bookings, you’ll first need to enable the **WooCommerce Addon**.

To do this, go to **Settings** from the top menu, then click on **Advanced Features & Addons** in the left sidebar. Under **Recommended Plugins and Addons**, find **WooCommerce** and turn on its toggle switch.

![Enable the WooCommerce Addon](/images/payments/how-to-take-payment-in-bookings/woocommerce-04-scaled.webp)

Now, go back to your booking event and select **Use WooCommerce Checkout**. You can only choose from existing products in your WooCommerce store. The booking price will match the product price in your store.

When all is done, click the **Save Changes** button.

![Use WooCommerce Checkout](/images/payments/how-to-take-payment-in-bookings/use-woocommerce-checkout-05-scaled.webp)
