# Use the Mattermost Google Calendar integration

The Mattermost Google Calendar plugin enables you to manage events using a two-way integration between Mattermost and Google Calendar without leaving Mattermost.

## Connect your Google Calendar account to Mattermost

To use the Mattermost Google Calendar plugin, you must connect your Google Calendar account to Mattermost. You only need to complete this step once.

1. Log into Mattermost using your credentials.
2. Enter the Mattermost slash command `/gcal connect` in the message text field, and select **Send**.
3. When prompted, select the link to open a new browser window and connect your Google Calendar account to Mattermost.
4. Choose your Google account and enter your Google credentials if you’re not already logged in.
5. Select **Allow**.

Mattermost confirms when you’ve successfully connected your account. You can close the browser window and return to Mattermost.

## Customize your Google Calendar plugin

Mattermost prompts you to configure the plugin when you connect your account. You can change these settings at any time with `/gcal settings`.

- **Update Status**: Whether the plugin updates your [Mattermost availability](https://docs.mattermost.com/preferences/set-your-status-availability.html#set-your-availability) during events. See [Which events change your status](#which-events-change-your-status).
    - **Away**: Set to Away during meetings and during events matched by a status rule. You’ll continue to receive desktop, email, and push notifications based on your Mattermost notification preferences.
    - **Do Not Disturb**: Set to Do Not Disturb during meetings and during events matched by a status rule. This disables all desktop, email, and push notifications.
    - **Only for status rules**: Change your availability only during events whose status rule sets one, such as out of office. Meetings don't change it. This is the default if you never chose an option.
    - **Don't set status for me**: Never change your availability.
- **Get Confirmation**: You can manually confirm every availability change, or the plugin can update your availability automatically.
    - If you select Yes, the plugin asks you in a direct message before it changes your availability when an event starts, and again before it changes it back when the event ends.
    - Select No to enable the plugin to update your availability automatically.
- **Set Custom Status**: The plugin can set your Mattermost [custom status](https://docs.mattermost.com/preferences/set-your-status-availability.html#set-a-custom-status) while an event is in progress and clear it when the event ends. By default it shows :calendar: and the event title; events matched by a status rule show the rule's emoji and text.
- **Receive Reminders**: You can choose to receive an event reminder 5 minutes before a meeting in a direct message. Out of office and focus time events don't send reminders.
- **Daily Summary**: You can get a daily summary of your events delivered in a direct message.

### Which events change your status

The plugin checks your calendar every 5 minutes and looks 10 minutes ahead, so your status is typically updated 5 to 10 minutes before an event starts rather than at its start time.

**Meetings.** An event is a meeting if all of the following are true in Google Calendar:

1. The event's **Busy/Free** setting is **Busy**. New Google Calendar events default to **Busy**.
2. The event has **at least one guest**. Events without guests are unlikely to be meetings.
3. The event hasn't been **cancelled**.

**Events matched by a status rule.** Your system admin can set [status rules](configuration.md#status-rules) that match events by their Google Calendar type (**Out of office**, **Focus time**) or by a word in the title, such as "Отпуск". Rules only match your own events: events without guests, or events you organize, so an invitation to someone else's vacation doesn't change your status. These events count even without guests and even if marked **Free**. While one is in progress, its rule decides your availability and custom status, and it takes priority over a meeting at the same time.

**Notes**:

- If you change your availability manually during an event, the plugin leaves it as it is until the event ends.
- When the event ends, the plugin restores the availability you had before it, as long as you haven't changed it in the meantime.
- The custom status expires when the event ends. For overlapping or back-to-back events with the same rule, it stays set until the last of them ends.
- If you already have a custom status set manually, the plugin doesn't replace it.

## Create a calendar event

1. Using a web browser or the desktop app, select a channel name to access additional channel options.
2. Select **Create calendar event**.
3. Specify a subject, date, start time, and end time for the event. You can optionally specify additional event details, including location, guest invitations, description, and a channel where event reminders will be posted.
4. Select **Create**.

**Notes**:

- You can invite guests to the event by username if they’ve already connected their Google Calendar account to the Mattermost server, or alternatively by their email address.
- Once you’ve invited guests to an event, guests must accept the event invitation to receive event reminders based on how they’ve customized their Google Calendar plugin preferences.
- When you create an event, it’s based on your timezone. Guests see event details based on their timezone in direct message reminders, but channel reminders display using the event creator’s timezone.

## Review your upcoming events

You can use the following Mattermost slash commands to review your upcoming Google Calendar events without leaving Mattermost.
- See a summary of today’s events by entering the slash command `/gcal today` in the message text field.
- See a summary of tomorrow’s events by entering the slash command `/gcal tomorrow` in the message text field.
- See a summary of the week’s events by entering the slash command `/gcal viewcal` in the message text field.
- Update your plugin preferences any time by entering the Mattermost slash command `/gcal settings` in the message text field.
