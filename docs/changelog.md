---
title: Changelog
description: Latest FluentBooking updates—new features, bug fixes, and improvements. Stay up to date with the changelog.
---

# Changelog

Stay updated with the latest improvements, new features, bug fixes, and performance enhancements in FluentBooking.

## FluentBooking v2.7.0

*Released on December 9, 2026*

::: code-group

```markdown [✨ Newly Added]
• Introduced: Follow-up Email and SMS After the Meeting
• Added: Booking Page Address Chosen in Onboarding and Changeable Later
• Added: Availability Setup on First Use and on New Events
• Added: Per-Guest Complete and No-Show in Group Bookings
• Added: One-URL MCP Connection Through FluentHub
• Added: Late Payment Notices for Cart and Fluent Forms Bookings
```

```markdown [🚀 Improvements]
• Improved: MCP Server and Tools Follow the Fluent MCP Standard
• Improved: Real Provider Error Codes in Conferencing and SMS Logs
• Improved: Payment Timeout and Link Options Hidden When Unavailable
• Improved: Minimum WordPress Version Raised to 6.5
```

```markdown [🔒 Security]
• Security: Guest Hash Hidden From Exports, Titles and Non-Host Users
• Security: Role Checks on Team Calendars, Exports, Imports and Feeds
• Security: Hardened Payments, Refunds and Gateway Webhooks
• Security: Stored XSS and Shortcode Injection in Blocks, Logs and Emails
• Security: Hardened Public Form Rate Limits, Uploads, IDs and REST Routes
```

```markdown [🐞 Bug fixes]
• Fixed: Calendar Import Losing Schedules, Timezones and Event Settings
• Fixed: One-Off and Team Calendars Skipped on Import
• Fixed: FluentCart Short Payments, Offline Bookings and Redirects
• Fixed: Late Payment Not Reviving Rejected and Recurring Bookings
• Fixed: Stripe Checkout Expiry and Per-Payment Confirm Limits
• Fixed: Pending PayPal IPN Blocking Later Payment and Repeating Emails
• Fixed: Coupon Codes Lost, Double-Counted or Checked Out of Order
• Fixed: Remote Busy Times Cached as Free Slots or Across Date Ranges
• Fixed: Outlook Token Loss, Open Busy Slots and Wrong Lookup URL
• Fixed: Apple and Nextcloud Decrypt Failure, 404 and Group Reschedule
• Fixed: Zoom Meeting Kept After a Round Robin Host Change
• Fixed: Stored Secrets Encrypted Twice
• Fixed: Overlapping Group Slots Bookable and Spots Shared Across Midnight
• Fixed: Full Group Event Staying Closed After a Delete or Auto-Cancel
• Fixed: Deleted Host Schedule Blocking Availability Saves
• Fixed: Manual WordPress UTC Offset Read as UTC in Dashboards and MCP
• Fixed: Admin Reschedule Replacing the Guest's Timezone and Host Record
• Fixed: Booking Forms Clashing on Multi-Widget and Conversational Pages
• Fixed: Silent Upload Errors and Missing Size Limit in the Public Form
• Fixed: File Field Links and Saved Defaults in Booking Questions
• Fixed: Date Picker Cut Off or Opening Off-Screen
• Fixed: Admin Language Ignored by Element Plus, Date Pickers and Week Start
• Fixed: Missing Availability Icons and Shortcode Chip in Dark Mode
• Fixed: Recurring Occurrences Out of Order and Runaway Repeat Rules
• Fixed: Backslashes Lost From Cancel Reasons
• Fixed: Hidden Events Showing in the Elementor Widget and Picker
• Fixed: Unparsable Dates, Null Bytes and Duplicate Times Accepted
• Fixed: FluentCRM Resubscribing Contacts and Dropping Tags
• Fixed: MCP Abilities Route Crash and Notices on Object Input
• Fixed: Transaction Edits Breaking Refunds and Losing the Gateway ID
• Fixed: Broken Booking Pages, Portal Errors and PHP Deprecations
• Fixed: RTL Date Order in the Booking Summary
• Fixed: Admin Calendars Ignoring the Calendar Start Day
• Fixed: Fluent Forms Calendars Hitting the Rate Limit
• Fixed: Co-Hosts Missing From Their Own Bookings List
• Fixed: Coordinator Blocked From Admin Bookings on Paid Events
• Fixed: Unknown Event Type Saved and Schedule Title Lost on Rename
• Fixed: Twilio Shown as Connected Without Credentials
• Fixed: SMS Reminders Stacking or Skipped After a Reschedule
• Fixed: GET Webhook Payload Clashing With the URL Query
• Fixed: SmartCode Values Not Encoded in Redirect URLs
• Fixed: Guests Shortcode Missing on Group Events
• Fixed: Offline Bookings Skipping the Confirmation Flow
• Fixed: Duplicate Location Types in Admin Booking
```

:::

## FluentBooking v2.6.0

*Released on November 4, 2026*

::: code-group

```markdown [✨ Newly Added]
• Introduced: Booking Spam Protection With reCAPTCHA and Turnstile
• Added: List View on the Calendars Page
• Added: Upcoming Booking Count per Event Type and Calendar Name Search
• Added: Booking Logo in FluentCRM Automation Categories
• Added: Developer Hooks for Emails, Public Booking URLs and Permissions
• Added: System Option in the Dark Mode Switcher
```

```markdown [🚀 Improvements]
• Improved: Your Own Calendar Listed First With a "You" Badge
• Improved: Quicker Share, Settings and On/Off Actions for Event Types
• Improved: Bookings List Layout, Filters and Status Chips
• Improved: Booking Detail Header With Status, Payment and Source Chips
• Improved: Admin Contrast, Focus Rings and Dark Mode Colors
```

```markdown [🔒 Security]
• Security: Meeting Link Hidden Until the Booking Is Paid
• Security: Hardened Access Checks, Integration Feeds, Payments and Input Handling
```

```markdown [🐞 Bug fixes]
• Fixed: Smartcodes and Relative URLs Dropped From Custom Redirects
• Fixed: Booking Smartcodes Missing in the Reschedule Trigger
• Fixed: Reschedule Checking the Wrong Meeting Length
• Fixed: Full Group Event Not Reopening After a Cancellation
• Fixed: Group Booking Delete Leaving Attendee Data
• Fixed: Guests Accepted When the Guests Field Is Disabled
• Fixed: Paid Events With an Empty Price Failing to Save or List
• Fixed: Expired One-Off Events Hidden From the Admin
• Fixed: Unreadable Booking Links on Sites Without Pretty Permalinks
• Fixed: Native Input Showing Through Disabled Radio, Checkbox and Switch
• Fixed: PHP Warnings on Logged-Out Visits to the Frontend Portal
```

:::

## FluentBooking v2.5.0

*Released on September 24, 2026*

::: code-group

```markdown [✨ Newly Added]
• Introduced: Host-Only Notes on Bookings
• Added: Reschedule Bookings Without Leaving the Admin
• Added: Map Fluent Forms Fields to Booking Questions
• Added: Opt In to Product Updates and Usage Sharing
• Added: Reschedule Restriction for One-Off Events
• Added: Retry When Location Options Fail to Load
```

```markdown [🚀 Improvements]
• Improved: Enable the Landing Page From the Share Modal
• Improved: Faster Host Lookup on Large Sites
• Improved: Batched Conferencing Connection Checks
```

```markdown [🔒 Security]
• Security: Hardened Host Data Exposure, Access Gates and File Uploads
```

```markdown [🐞 Bug fixes]
• Fixed: Recurring Occurrences Missing From Emails, ICS and Google Calendar
• Fixed: Dark Mode Contrast Across Modals, Forms and Notices
• Fixed: DST Double Booking and Wrong Repeated-Hour Handling
• Fixed: Coupon Usage Limits Exceeded Under Concurrent Bookings
• Fixed: Refunds Lost or Reversed by Concurrent Payment Events
• Fixed: FluentCart Checkout Order Bumps, Titles and Images
• Fixed: Fluent Forms Bookings Confirmed Before Payment
• Fixed: Calendar Delete Wiping Team Bookings
• Fixed: Lost and Duplicated Booking Reminders
• Fixed: Date Overrides Lost on the Default Schedule
• Fixed: Conferencing Status and Zoom Payload Errors on New Events
• Fixed: Apple and Nextcloud Fatal Error on Bad Credentials
• Fixed: Google Calendar Cache Expiring Within Seconds
• Fixed: Upload Size Limit Ignored on Public Uploads
• Fixed: General Settings Save Resetting the Theme
• Fixed: Clone Event List Empty With an Eventless Host
```

:::

## FluentBooking v2.4.0

*Released on September 9, 2026*

::: code-group

```markdown [✨ Newly Added]
• Introduced: MCP Server for AI Agents to Manage Bookings
• Added: Dependency Rule for Payment Settings Fields
• Added: Currency Sign for the Salvadoran Colon
```

```markdown [🚀 Improvements]
• Improved: Overall Admin Responsiveness on Mobile and Tablet
• Improved: Consistent Section Headers Across Admin Settings
• Improved: Live PayPal IPN Skip Removed From UI, Still Available via Filter
```

```markdown [🔒 Security]
• Security: Hardened Input Sanitization, Access Control and Merge Tag Handling
```

```markdown [🐞 Bug fixes]
• Fixed: Admin Layout Breaking at Narrow and Mobile Widths
• Fixed: Cart Bookings Stuck Pending After Payment
• Fixed: Duplicate Booking Request Notifications
• Fixed: Report Metrics, Filters and Date Range Validation
• Fixed: Reschedule Writing Partial Data When a Step Failed
• Fixed: Database Version Recorded Before the Migration Completed
• Fixed: Fatal Error When an Integration Feed Is Missing
• Fixed: Recurring Series Shifting an Hour at DST
• Fixed: Refund Totals and PayPal Payment Amount Checks
• Fixed: Twilio SMS Ignoring the Notification Toggle
• Fixed: Standalone Portal Layout, Login Styles and Asset Loading
• Fixed: Order Payment List Matching the Wrong Transaction Type
• Fixed: Undefined Version Notice on Plugin Details
```

:::

## FluentBooking v2.3.0

*Released on August 28, 2026*

::: code-group

```markdown [✨ Newly Added]
• Introduced: Fully Redesigned Admin Interface
• Added: Next Meetings Grouped by Today, Tomorrow and Later
```

```markdown [🚀 Improvements]
• Improved: Stacked Layout for Integration and Payment Settings
```

```markdown [🔒 Security]
• Security: Hardened Ownership Checks and Merge Tag Evaluation
```

```markdown [🐞 Bug fixes]
• Fixed: Availability Save Blocked for Team Members
• Fixed: Phone Field Sometimes Rendering Blank on Booking Form
• Fixed: Prefilled Phone Number Cleared on Booking Form
• Fixed: Stripe Card Field Failing to Load on Onsite Payment
• Fixed: Fatal Error When Calendar Event Missing in Payment Update
• Fixed: Light-Only Colors Leaking Into Dark Mode
```

:::

## FluentBooking v2.2.5

*Released on August 21, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added: Days Unit for Booking Cutoff Limits
• Added: Cart Profile Widget in Booking Details Sidebar
• Added: Inline Tag and List Creation in CRM Feed Editor
• Added: Collapsible Booking Activity and Sidebar Widgets
• Added: Event Types Tab in Host and Team Settings
• Added: Help Tooltips for Event Limit Settings
```

```markdown [🚀 Improvements]
• Improved: License Management Screen and Keyboard Access
• Improved: Dark and Light Mode Color Palette and Contrast
• Improved: Distinct Status Badge Colors in Bookings
• Improved: Booking and Host Queries Batched to Remove N+1 Lookups
• Improved: Bounded Auto-Expire and Reservation Cleanup Batches
```

```markdown [🔒 Security]
• Security: Hardened Access Control, Payment Webhooks and Verification
```

```markdown [🐞 Bug fixes]
• Fixed: Availability Endpoint Returning a Fatal Error
• Fixed: Negative Minimum Notice Opening Past Slots
• Fixed: Meeting Time Shown in UTC on CRM Card
• Fixed: Booking Form Auto-Focus Scroll Jump on Load
• Fixed: Keyboard Access and Screen Reader Names on Booking Form
• Fixed: FluentBooking Blocks Missing Styles in the Editor
• Fixed: Duplicate Event API Call in Editor Block
• Fixed: Dark Mode Contrast Across Modals, Badges and Notices
• Fixed: Bookings Toolbar Overflow on Tablet Widths
• Fixed: Export Button Stretching to Page Height on iOS
• Fixed: Escaped Literals in Date Format Conversion
• Fixed: Phone Number Validation and New Area Codes
• Fixed: Deactivation Error Cleared by the Refresh Behind It
• Fixed: User Not Found Warning in Availability Service
• Fixed: Stale Editor State and Provider Mismatch on History Navigation
• Fixed: Empty Slug Accepted When Creating CRM Tag or List
• Fixed: Duplicate Payment Settings Route When Pro Is Active
• Fixed: Booking Eligibility Re-Applied on Scheduler Mutations
• Fixed: Location and Extra Info Accessors on Non-Array Input
• Fixed: Microsoft Teams Join Link Missing in Booking Notifications
• Fixed: Meeting URL Stripped From Twilio SMS
• Fixed: Twilio Reschedule SMS Recipient Mapping
• Fixed: Reversed Outlook Activity Log Types
• Fixed: Integration Feed Routes Fatal Error on Load and Disconnect
• Fixed: Recurring Config Lost When Disabling Multiple-Booking
• Fixed: Webhook Feed Save Warning and Transport Error Logging
```

:::

## FluentBooking v2.2.1

*Released on June 26, 2026*

::: code-group

```markdown [🔒 Security]
• Security: Gate CRM Profile Endpoints On FluentCRM Capabilities
```

:::

## FluentBooking v2.2.0

*Released on June 25, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added: CRM Contact Search and Prefill in Admin Booking
• Added: Book Appointment for a FluentCRM Contact
• Added: Manage CRM Tags and Lists From Booking Details
• Added: Question Delete Confirmation
```

```markdown [🚀 Improvements]
• Improved: CRM Picker Empty State and Search
• Improved: Mobile Toolbar Button and Scheduler Backgrounds
```

```markdown [🔒 Security]
• Security: Hardened Booking Reschedule Against Mismatched Event Requests
```

```markdown [🐞 Bug fixes]
• Fixed: ICS Description Formatting Issue
• Fixed: Add-to-Calendar Reliability for Google Calendar
• Fixed: Shared Calendar Events Not Showing for Limited Users
• Fixed: Team-Member Hosts Blocked From Their Own Bookings
• Fixed: CRM Profile Card Overflow in Booking Details
• Fixed: Admin Dark Mode Footer Background Color
```

:::

## FluentBooking v2.1.2

*Released on June 5, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added: Placeholder Option for Multi-Select Field
```

```markdown [🚀 Improvements]
• Improved: WordPress 7.0 Compatibility
```

```markdown [🔒 Security]
• Security: Gated Group Attendee Export by Booking Access
```

```markdown [🐞 Bug fixes]
• Fixed: Bookings Block Not Showing Any Bookings
• Fixed: Phone Location Field Allowed Empty Submission
• Fixed: Duplicate Argument in Custom Field Data Filter
```

:::

## FluentBooking v2.1.1

*Released on May 20, 2026*

::: code-group

```markdown [🔒 Security]
• Security: Tightened Permission Checks Across Booking APIs
• Security: Hardened Block Editor Against CSS Injection
```

```markdown [🐞 Bug fixes]
• Fixed: Multiple Calendar Creation Issue
• Fixed: WordPress Plugin Directory Compliance
```

:::

## FluentBooking v2.1.0

*Released on May 12, 2026*

::: code-group

```markdown [✨ Newly Added]
• Introduced: Bookings CSV Export with Filter Hooks
• Added: Persist Author and Status Filters in Local Storage
• Added: FluentCart Slot Icon and Unified Event Price Source
• Added: Uploaded File Cleanup on Booking Deletion
• Added: Recurring Default Occurrence Filter
• Added: No-Show Option to FluentCRM Event Trigger Feed
• Added: Disable Start Date Option in Fluent Boards Integration
• Added: PHP 8.4 Compatibility Support
```

```markdown [🚀 Improvements]
• Improved: Scheduler Performance with Batched Writes and Bounded Sweeps
• Improved: Aggregate SQL for Report Stats and Widget Numbers
• Improved: Batched User Lookups in Team and Zoom Listings
• Improved: Calendar Deeplink Body Renders with Proper Line Breaks
```

```markdown [🔒 Security]
• Security: Authorization Hardened Across Calendars, Events and Integrations
• Security: OAuth State Validated Against Current User
• Security: Ownership Proof for File Delete
• Security: ICS Description and Location Output Escaped Against Injection
```

```markdown [🐞 Bug fixes]
• Fixed: Host CSV Export Column Mismatch and Null Transaction Crash
• Fixed: Apple Calendar Event Renders with Host Timezone
• Fixed: Outlook Add-to-Calendar Wrong Time and Missing Details
• Fixed: FluentCart Checkout Split First/Last Name Prefill
• Fixed: FluentCart Checkout Conflict with Woo Flow
• Fixed: Stripe Sub-cent Truncation and Coupon Amount Conversion
• Fixed: Date Field Not Selectable on iPhone
• Fixed: Webhook Selected Fields Missing Source URL Option
• Fixed: System-Expired Pending Bookings Fire auto_cancelled Hook
• Fixed: Report Next-Meetings Ordering and Per-Group Identity
• Fixed: No-Availability Flash on Auto-Advancing to Next Month
• Fixed: Slot Booking View Fallthrough to Host Page
• Fixed: Multi-Time, Multi-Guest, Cart and Calendar Null Safety
• Fixed: Imported Calendar Required Fields Validation
• Fixed: Integration Enabled Flag Preserved on Save
• Fixed: Minor Dark Mode and Responsive Issue
```

:::


## FluentBooking v2.0.05

*Released on February 17, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added: File Upload Option in Admin Booking
• Added: Rate Limit in Meeting Scheduling
```

```markdown [🐞 Bug fixes]
• Fixed: Data Import/Export Security Vulnerability
• Fixed: User Phone and Address Security Vulnerability
• Fixed: Multi-field Not Showing in Manual Booking
• Fixed: Coupon Issue with Multi-Duration Events
• Fixed: Event Time Not Showing in One-off Event Landing
• Fixed: Cancelled Booking Report
```

```markdown [🚀 Improvements]
• Improved: Minor UI-UX and Dark Mode
```

:::


## FluentBooking v2.0.01

*Released on January 12, 2026*

::: code-group

```markdown [✨ Newly Added]
• Added: All Bookings Shortcode
• Added: Recurring Booking Support in Admin Booking
```

```markdown [🚀 Improvements]
• Improved: Dark Mode and Overall Responsiveness
```

```markdown [🐞 Bug fixes]
• Fixed: Calendar Shortcode Showing Disabled Events
• Fixed: Paid Events Not Working in Admin Booking
• Fixed: Recurring Booking Issue with Group Events
• Fixed: Group Booking Status not Updating
• Fixed: Date Field Formatting Issue
```

:::


## FluentBooking v2.0.0

*Released on January 1, 2026*

::: code-group

```markdown [✨ Newly Added]
• Introduced: Recurring Event
• Introduced: Admin Panel Dark Mode
• Added: Super Admin User Capability
• Added: Require All Occurrence Feature
• Added: Support for Paid Bookings as Free Using 100% Coupon
```

```markdown [🚀 Improvements]
• Improved: Overall UI/UX and Responsiveness
```

```markdown [🐞 Bug fixes]
• Fixed: Issue Selecting FluentCart Private Products
• Fixed: Florida's New Phone Area Code Validation Issue
• Fixed: Custom Date Formatting Issue
• Fixed: Order Item Details not Showing in Confirmation
```

:::


## FluentBooking v1.10.01

*Released on November 28, 2025*

::: code-group

```markdown [🐞 Bug fixes]
• Hotfix: UTM Content Not Found Issue
```

:::


## FluentBooking v1.10.0

*Released on November 27, 2025*

::: code-group

```markdown [✨ Newly Added]
• Introduced: Monetize Bookings with FluentCart
• Introduced: Embed Calendar Feature
• Added: Host Calendar Share Option
• Added: Internal Note in Group Meetings
• Added: Missing Translation Strings
• Added: Stripe Refund Option in Calendar View
• Added: IP Address in Booking Details
• Added: Onboarding with Recommended Features
• Added: Hook to Add Booking Column in CRM Contact
• Added: FluentCart and SMTP in Global Modules
```

```markdown [🐞 Bug fixes]
• Fixed: Issue with Advanced Date Format
• Fixed: Advanced Settings Not Saving in Import Calendar
• Fixed: Calendar Import Permission Check Security Issue
• Fixed: Offline Payment Auto Cancellation Issue with Requires Confirmation
```

:::


## FluentBooking v1.9.11

*Released on September 8, 2025*

::: code-group

```markdown [🐞 Bug fixes]
• Hotfix: Fixed Issue with UTM Content
```

:::


## FluentBooking v1.9.10

*Released on September 4, 2025*

::: code-group

```markdown [✨ Newly Added]
• Added: Option to Delete Completed Bookings
• Added: UTM Content Support in Booking Params
• Added: UTM Tracking Fields Mapping with CRM
• Added: Auto-Skip to Next Month if No Availability
```

```markdown [🐞 Bug fixes]
• Fixed: One-off Event UI Issue
• Fixed: Availability Sorting Issue
• Fixed: Deleted User Not Removed from Team
• Fixed: Missing First Slot in First Month (New York)
• Fixed: Coupon Usage Not Updating on Auto-Cancelled Bookings
• Fixed: Custom Field Issue with Special Characters in Labels
```

:::


## FluentBooking v1.9.0

*Released on August 28, 2025*

::: code-group

```markdown [✨ Newly Added]
• Introduced Coupon Module
• Introduced UTM Tracking for Bookings
• Redesigned Payment Configuration
• Added: Currency Format and Position Settings
• Added: Total Guest Count Shortcode
• Added: Previous Booking Time Shortcode for Rescheduled Booking
• Added: Reschedule & Rejected Event Triggers for CRM Integration
• Added: Support for Multiple Calendar Blocks on Same Page
• Added: Multiple Team Blocks Support on Same Page
• Added: Hook for Paginations
• Added: Default Booking Filter Hook
• Added: Spanish Language Files for FluentBookingPro
• Added: Missing Translations
• Applied Time Format in Manual Booking
```

```markdown [🐞 Bug fixes]
• Resolved: Multi Booking Issue with Remote Calendars
• Fixed: Temp File for ICS Attachment Not Deleting
• Fixed: Some Country Flags Not Displaying in Phone Field
• Fixed: Issue with Missing Slots for Certain Availability Periods
• Fixed: Issue with Stripe Refund
• Fixed: Multiple Reminder Email for Group Event
• Fixed: Date Format Issue with Shortcode
• Fixed: Custom Date Field Format Issue
• Fixed: Email Summary Sending Twice Issue
```

:::


## FluentBooking v1.8.0

*Released on April 24, 2025*

::: code-group

```markdown [✨ Newly Added]
• New: Introduced Calendar View
```

```markdown [🚀 Improvements]
• Resolved Text Domain Warning
• Resolved Issue with FluentForm Field Mapping
```

```markdown [🐞 Bug fixes]
• Fixed: Last Day of the Month Not Displaying Issue
• Fixed: Outlook Holiday Not Syncing Issue
• Fixed: Delete Calendar/Event Permission Issue
• Fixed: Last Name Not Generating for Additional Guests in Group Events
• Fixed: Offline Payment Not Displaying When Stripe or PayPal Are Disabled
```

:::


## FluentBooking v1.7.2

*Released on April 9, 2025*

::: code-group

```markdown [🚀 Improvements]
• Security: Updated Framework Library
```

```markdown [🐞 Bug fixes]
• Fixed: Offline Payment Status Not Updating Issue
```

:::


## FluentBooking v1.7.0

*Released on April 8, 2025*

::: code-group

```markdown [✨ Newly Added]
• Added: Offline Payment Option
• Added: Team Event Filter in All Meetings
• Added: Remove Calendar and Feature Image Buttons
• Added: Support for Other Languages in Add Question
• Added: Hooks to Update Location Details and Event Title Heading Tag
• Added: Missing Translations
• Sync Apple Calendar Event Travel Time
• Updated Host for Round Robin Meeting Rescheduling
```

```markdown [🐞 Bug fixes]
• Fixed: Online Meeting URL Not Showing in Manual Bookings
• Fixed: Add Calendar UI Issue for RTL Layouts
• Fixed: Fluent Forms Calendar UI Issue with Conditional Logic
• Fixed: Calendar UI Issue in Conversational Forms
• Fixed: Wrong Admin URL in Shortcode Issue
• Resolved: Multi-Booking Issue with WooCommerce
• Resolved: Melbourne Timezone Offset Issue
• Resolved: Payment Not Paid Issue for Decimal Amounts
• Resolved: Duplicate Event Creation Issue with Google Calendar
```

:::


## FluentBooking v1.6.0

*Released on January 1, 2025*

::: code-group

```markdown [✨ Newly Added]
• Collective Event Type enabling many-to-one meetings
• New Terms & Conditions field for better compliance
• Enhanced calendar features with HTML support in event descriptions
• Flexible date field controls with min/max date options
• Hidden fields now available in link generation
• Custom event time formats
• New hook for back button customization
• Additional translation strings
• Manual booking intervals updated to 5-minute increments
```

```markdown [🚀 Improvements]
• Improved guest booking information capture
• All booking times now display in the local timezone
• Improved Outlook calendar syncing
• Enhanced booking activity descriptions
• Smarter sorting for completed and cancelled bookings
• Improved mobile rendering for conversational forms
• Better UI/UX across the platform
```

```markdown [🐞 Bug fixes]
• Resolved: Rescheduling and Twilio connection issues
• Fixed: NextCloud calendar event creation
• Resolved: DST checking for Dublin timezone
• Fixed: Various calendar permission and display issues
• Addressed: ICS file attachment problems
```

:::


## FluentBooking v1.5.25

*Released on October 22, 2024*

::: code-group

```markdown [✨ Newly Added]
• Added: Italian and German Language
• Added: Missing Translations
```

```markdown [🐞 Bug fixes]
• Resolved: Response Not Valid Error
• Fixed: Reply To Email Not Pulling Issue
• Fixed: Manual Booking Issue with Number Field
• Fixed: Selected Events Not Displaying in Elementor Settings
• Fixed: Calendar Block Not Scrolling to Event
```

:::


## FluentBooking v1.5.24

*Released on October 4, 2024*

::: code-group

```markdown [🐞 Bug fixes]
• Hotfix: Resolved Issue with Multiple Bookings Across Different Months
```

:::


## FluentBooking v1.5.23

*Released on October 4, 2024*

::: code-group

```markdown [🐞 Bug fixes]
• Hotfix: Resolved Minor UI Styling Glitches
```

:::


## FluentBooking v1.5.22

*Released on October 3, 2024*

::: code-group

```markdown [✨ Newly Added]
• Elementor Integration Available for Free Version
• Added: File Input Field in Booking Question
• Added: Hidden Input Field in Booking Question
• Updated: Checkbox Field Value to Yes/No
• Updated: Heading h1, h2 to h3, h4 for Fluent Form
```

```markdown [🐞 Bug fixes]
• Fixed: About Field Always Showing in Manual Booking
• Fixed: Empty Title Rendering in Booking Lists
• Fixed: Slot Overlap Issue When using Custom Duration
• Fixed: Integration Not Checking Event Trigger Issue
• Fixed: Expired Calendar Showing Issue in Elementor
```

:::


## FluentBooking v1.5.20

*Released on August 23, 2024*

::: code-group

```markdown [✨ Newly Added]
• New: Multiple Bookings at Once
• New: Submit Button Text Changing Option
• Added: Duration in Zoom Meeting
• Added: Payment Info In Calendar Event Lists
• Added: Location and Description in Calendar Block
• New: Reorder Calendar Event
• New: Calendar Import/Export
• New: Book Multiple Spots at Once
• New: Generate Booking Link
• Added: Fluent Board Task to CRM Contact
• Formatted: Custom Duration
```

```markdown [🚀 Improvements]
• Improved: Lots of UI/UX
```

```markdown [🐞 Bug fixes]
• Fixed: Nextcloud Calendar Sync Issue
• Fixed: Group Booking Cancellation Issue with Google Calendar
• Fixed: SVG Not Showing in Email
• Fixed: Deleted Event's Calendar Not Appearing Issue
```

:::


## FluentBooking v1.5.11

*Released on August 2, 2024*

::: code-group

```markdown [✨ Newly Added]
• Added: Location Info in Host View
• Added: Description in One-off Group Event
• Improved: Conference Location Selection
• Updated: Payment Methods UI
```

```markdown [🐞 Bug fixes]
• Fixed: Holiday Not Syncing Issue
• Fixed: Booked Group Slot Not Disappearing on Unavailable Dates
```

:::


## FluentBooking v1.5.0

*Released on July 16, 2024*

::: code-group

```markdown [✨ Newly Added]
• New: Implemented Single Event Feature (One-to-One/Group)
• New: Front-end Panel
• Added: Clone Option of Email, SMS, Webhook and Integration Settings
• Added: Fluent Board Due Date based Meeting Date Option
• Added: Filter by Calendar Types
• Added: Calendar Query Parameter - Time
• Added: Duration Labels According to the Duration Hook
```

```markdown [🚀 Improvements]
• Improved: Round Robin Scheduling
• Lots of UI-UX Improvements
```

```markdown [🐞 Bug fixes]
• Fixed: Round Robin Day Light Saving Issue
• Fixed: Issue with Elementor Integration
```

:::


## FluentBooking v1.4.3

*Released on June 16, 2024*

::: code-group

```markdown [✨ Newly Added]
• Assign: Other Team Members to Team Events
```

```markdown [🐞 Bug fixes]
• Fixed: Conflict With WP Fusion
```

:::


## FluentBooking v1.4.2

*Released on June 14, 2024*

::: code-group

```markdown [✨ Newly Added]
• New: FluentBoards Integration
• New: Elementor Integration
• New: Fluent Booking Calendar Shortcode
• New: Reschedule and Cancel Event Triggers in Webhook Feeds
• Assign: Team Member Option When Creating Team Meeting
• Added: Calendar Event Search Option
• Added: Full RTL Support
• Applied: Redirection Url in Woo Booking
• Applied: Jump to the Next Available Slot Within Date Ranges
```

```markdown [🐞 Bug fixes]
• Fixed: Round Robin Issue with Unavailable Date
• Fixed: Question Fields Not Moving Issue
• Fixed: Require Confirmation Not Working With Fluent Forms
```

:::


## FluentBooking v1.4.1

*Released on May 28, 2024*

::: code-group

```markdown [✨ Newly Added]
• Added: Attendees can not cancel/reschedule before the meeting starts
• Added: New field - Booking Title with smartcodes option
• Added: Permission denied message input field
• Added: Cancellation and reschedule input fields
• Added: Missing textarea field in manual booking
• Added: Default duration of multi-duration event in URL parameters
```

```markdown [🚀 Improvements]
• Improved: Logged-in user bookings responsiveness
```

```markdown [🐞 Bug fixes]
• Fixed: Pending bookings not showing for admins
• Fixed: Approval email sending issue with WooCommerce
• Fixed: Summary report day not showing
• Fixed: Team block missing description issue
```

:::


## FluentBooking v1.4.0

*Released on May 20, 2024*

::: code-group

```markdown [✨ Newly Added]
• New: Gutenberg Block - Logged-in user bookings
• New: Smartcode - Add booking to calendar
• Implemented: Booking confirmation requires a feature
• Google Calendar additional settings
• Clone meetings from other hosts
• New: Smartcode - ability to format date field
• Added: ICS file attachment option
• Added: Invitee email edit option for admin
• Added: Option to use custom phone field for sending SMS
• Added: Help message field in custom fields
• Added: Format field for date
• Updated: Group event title for remote group events
• Added: Missing translation strings to improve UI
```

```markdown [🐞 Bug fixes]
• Resolved: Nextcloud Calendar sync issue
• Fixed: Issue with event details for long descriptions
• Fixed: Email sent from Fluent SMTP instead of the default From address of FluentBooking
• Fixed: Meeting rescheduled permission issue for admin
• Corrected: Display of available days for rescheduled group events syncing with Google Calendar
• Fixed: Stripe payment issue when the event was set in other languages
• Resolved: Availability issues for the booking calendar
• Fixed: Gutenberg block's primary color not reflecting across the booking calendar
```

:::


## FluentBooking v1.3.1

*Released on April 10, 2024*

::: code-group

```markdown [✨ Newly Added]
• Displayed: Woo product price on the booking page
```

```markdown [🐞 Bug fixes]
• Fixed: Stripe payment issue with shortcode
• Fixed: Gutenberg block's back-to-team button issue
• Fixed: Minor typo
```

:::


## FluentBooking v1.3.0

*Released on April 3, 2024*

::: code-group

```markdown [✨ Newly Added]
• New: Gutenberg Block - FluentBooking Calendar
• Added: Multi-payment Option Based on Meeting Duration
• Implemented: PayPal Integration
• Added: Stripe Refund Option for Admin
• Mark as Paid Option for Admin
• Custom Redirect URL on Paid Bookings
• Catching Time in Apple Calendar & NextCloud Calendar
• Added: New Shortcode - Full Start and End Date Time
• Added: Booking Rescheduled Trigger
```

```markdown [🚀 Improvements]
• Resolved: Daylight Saving Time Issue with Europe Timezones
• Improved: UI
```

```markdown [🐞 Bug fixes]
• Fixed: Group Event Double Slot Appears Issue
• Fixed: Availability Permission Issue
```

:::


## FluentBooking v1.2.63

*Released on February 26, 2024*

::: code-group

```markdown [🐞 Bug fixes]
• Daylight saving time fix
• Fixed: Issues with multi-hour slot availability
• Resolved: Minor UI issues
```

:::


## FluentBooking v1.2.62

*Released on February 10, 2024*

::: code-group

```markdown [🐞 Bug fixes]
• Reverting: Daylight Saving Time Fix
```

:::


## FluentBooking v1.2.61

*Released on February 9, 2024*

::: code-group

```markdown [✨ Newly Added]
• Implemented: Timezone Lock Feature
```

```markdown [🐞 Bug fixes]
• Fixed: Issue With Daylight Saving Time
• Fixed: Booking Summary Email Issue
```

:::


## FluentBooking v1.2.60

*Released on February 6, 2024*

::: code-group

```markdown [✨ Newly Added]
• Added: Booking type filter in booking listing
• Allow: Author to update timezone
• Added: Event slug update ability
• Added: No availability behavior on schedule meeting
• Displayed: Error messages on the booking form
```

```markdown [🚀 Improvements]
• Improved: Frontend accessibility - achieve 100% score in lighthouse report
• RTL support
• Improved: All cleanups
• Improved: UI-UX
```

```markdown [🐞 Bug fixes]
• Fixed: Booking date mismatch issue
• Fixed: Cutout time issue of availabilities
```

:::


## FluentBooking v1.2.52

*Released on January 26, 2024*

::: code-group

```markdown [✨ Newly Added]
• Added: Calendar Avatar on Round Robin
• Added: A few missing translation
• Updated: Buffer Time by host
```

```markdown [🐞 Bug fixes]
• Fixed: Fluent booking menu not showing issue
• Improved: Host/Team Member Searching
• Fixed: Date Override issue
• Fixed: Conference options not coming in new event location issue
• Fixed: Issue with deleted Availability
• Fixed: Issue with deleted Calendar Event
• Fixed: Double event created issue
```

:::


## FluentBooking v1.2.51

*Released on January 17, 2024*

::: code-group

```markdown [🐞 Bug fixes]
• Fixed: Manual Booking Issue with Google Calendar
• Fixed: Calendar Event Permission Issue
```

:::


## FluentBooking v1.2.50

*Released on January 15, 2024*

::: code-group

```markdown [✨ Newly Added]
• Arrange: Round Robin Meetings
• Invite: Additional Guests Field
• Multi-select Field Form Field
• Custom Date Field in Form Builder
```

```markdown [🚀 Improvements]
• Internal Improvements & Bug Fixes
```

:::


## FluentBooking v1.2.41

*Released on December 14, 2023*

::: code-group

```markdown [✨ Newly Added]
• Nextcloud Calendar Integration
• Redirection Option After Booking
• New: Custom Field Types in Question Settings
• Multiple Meeting Duration
• Manual Booking Add from Admin Panel
```

```markdown [🐞 Bug fixes]
• Fixed: Issues with Fluent Forms Integration
• Other Improvements & Bug Fixes
```

:::


## FluentBooking v1.2.3

*Released on November 24, 2023*

::: code-group

```markdown [✨ Newly Added]
• Added: Privacy Flag for Google Calendar Integration
• Added: Padding to Fluent Forms Block
```

```markdown [🐞 Bug fixes]
• Fixed: Integration Settings
• Fix: Apple Calendar Integration Issue
```

:::


## FluentBooking v1.2.2

*Released on November 24, 2023*

::: code-group

```markdown [✨ Newly Added]
• Apple Calendar Integration
• Microsoft Teams Support
• One-click Google Calendar Integration
• Dark Mode
• Control: Booking Frequency and Duration
• Reschedule or Cancel Group Meeting
• Added: Default Country for Phone Field
```

```markdown [🐞 Bug fixes]
• Improvements and Bug Fixes
```

:::


## FluentBooking v1.2.1

*Released on November 14, 2023*

::: code-group

```markdown [✨ Newly Added]
• Added: Validation for Location Fields
```

```markdown [🐞 Bug fixes]
• Fixed: Location issue for Google Meet
```

:::


## FluentBooking v1.2.0

*Released on November 14, 2023*

::: code-group

```markdown [✨ Newly Added]
• Added: Outlook integration
• Added: Team Block
• Ajax-based Landing Page
• More translation strings added
• Added: Pretty URL for Landing Pages
```

```markdown [🐞 Bug fixes]
• Fixed: All day and recurring events for Google Calendar sync issue
```

:::


## FluentBooking v1.1.0

*Released on November 2, 2023*

::: code-group

```markdown [✨ Newly Added]
• Added: WooCommerce Checkout Integration
• Added: Deep integration with FluentCRM
• Personalization shortcodes for FluentCRM Automation
• Fluent Forms Conversational Form support
• One-Click Clone Calendar Events
• Added: Missing translation strings
```

```markdown [🐞 Bug fixes]
• All reported bugs were fixed & other improvements
```

:::


## FluentBooking v1.0.7

*Released on October 31, 2023*

::: code-group

```markdown [✨ Newly Added]
• Added: Missing Translation Strings
• Added: French Translation File (Thanks to Ricardo Da Silva) - 85% Coverage
```

```markdown [🐞 Bug fixes]
• Fixed: Timezone issue for end of the month/year
• Responsive Issue fixed
```

:::


## FluentBooking v1.0.6

*Released on October 26, 2023*

::: code-group

```markdown [✨ Newly Added]
• Twilio Integration for SMS & WhatsApp Notification
• Added: Buffer Time before & after the booking slots
• Translation-Ready - 100% string coverage for translation
• Added: Booking delete option for Admin
• Added: Booking Reschedule option for Admin
• Show message if Google Calendar API got disconnected
• Added: Support for past recurring events for Google Calendars Sync
```

```markdown [🚀 Improvements]
• Fluent Forms Integration Improved
• UI Improvements
```

:::


## FluentBooking v1.0.5

*Released on October 22, 2023*

::: code-group

```markdown [🐞 Bug fixes]
• Fix: Google Access Token issue
```

:::


## FluentBooking v1.0.3

*Released on October 20, 2023*

::: code-group

```markdown [✨ Newly Added]
• Added: Email Notification on Booking Reschedule
• Added: Time Format Pre-Selected based on settings
• Added: Current date highlighted on the calendar
```

```markdown [🚀 Improvements]
• Minor UI Improvements
```

```markdown [🐞 Bug fixes]
• Fixed: Zoom Link issue with Google Calendar
```

:::


## FluentBooking v1.0.1

*Released on October 19, 2023*

::: code-group

```markdown [✨ Newly Added]
• Added: External Location details like Zoom / Custom Address / Phone Number to Google Calendar
• Added: Caching time settings for Google Calendar event conflict check
• Added: Block Options to customize the calendar & booking form
• Set default 12h / 24h time format from settings
```

```markdown [🐞 Bug fixes]
• Fixed: Multiple Locations selection issue
• Fixed: Timezone issue on Availability
• Fixed: Reminder Email Notification
```

:::


## FluentBooking v1.0.0

*Released on October 18, 2023*

::: code-group

```markdown [✨ Newly Added]
• Initial release
```

:::
