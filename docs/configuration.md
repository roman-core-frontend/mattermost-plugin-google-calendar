# Configure the Mattermost Google Calendar integration

In Mattermost, configure [Mattermost Google Calendar integration](about.md) by going to **System Console > Plugin Management > Google Calendar**, entering the following values, and selecting **Save**.

- **Enable Plugin**: Select `true` to enable the plugin for your Mattermost instance. Default `false`.
- **Admin User IDs**: Specify the user IDs who are authorized to manage the plugin in addition to Mattermost system admins. Separate multiple user IDs with commas. Go to **System Console > User Management > Users** to obtain a user’s ID.
- **Copy plugin logs to admins, as bot messages**: The level of detail in log events for the plugin. Can be one of: **None**, **Debug**, **Info**, **Warning**, or **Error**.
- **Display full context for each admin log message**: Specify whether full context is displayed for log messages. 
- **Encryption key**: Generate an encryption key used to store data in the database. Regenerating this value forces users to re-link their Google Calendars in Mattermost.
- **Google Application Client ID**: Paste the **Client ID** value from the Google Cloud Console.
- **Google Client Secret**: Paste the **Client Secret** value from the Google Cloud Console.
- **Status rules**: A JSON array of rules applied while a calendar event is in progress. See [Status rules](#status-rules).

## Status rules

Status rules set users' availability and custom status during specific events, such as out of office, vacation or sick leave. Each rule has one condition and an action:

- Condition, exactly one of:
    - `event_type`: The Google Calendar event type: `outOfOffice`, `focusTime`, `workingLocation` or `birthday`.
    - `title_contains`: Text in the event title, case-insensitive. Matches regular, out of office and focus time events.
- Action:
    - `status`: `dnd` or `away` to set that availability, `none` to leave the availability unchanged. Without `status`, users get the availability from their own **Update Status** setting, so users with **Only for status rules** (the default) get no change.
    - `emoji`: The custom status emoji name, such as `palm_tree`. Without it, the custom status shows :calendar:.
    - `text`: The custom status text. `{title}` is replaced with the event title. Without it, the custom status shows the event title.

The first matching rule wins, so put `title_contains` rules before an `event_type` rule that also matches those events. Rules only apply to a user's own events: events without guests, or events the user organizes.

Example, matching the event titles that the vacation bot creates:

```json
[
  {"title_contains": "Отпуск", "status": "dnd", "emoji": "palm_tree", "text": "Отпуск"},
  {"title_contains": "Day-off", "status": "dnd", "emoji": "coffee", "text": "Day-off"},
  {"title_contains": "Праздник", "status": "dnd", "emoji": "tada", "text": "Праздник"},
  {"title_contains": "Больничный", "status": "dnd", "emoji": "face_with_thermometer", "text": "Больничный"},
  {"event_type": "outOfOffice", "status": "dnd", "emoji": "airplane", "text": "Out of office"}
]
```

**Notes**:

- Invalid rules are skipped and reported in the server log. If **Copy plugin logs to admins, as bot messages** is enabled, admins also get a direct message about them.
- Out of office and focus time events are fetched from Google Calendar only when at least one rule is set. Working location and birthday events are fetched only when a rule names their `event_type`.
- While the rules are empty or invalid, events they matched are treated as over, and the plugin restores the users' previous availability.

## Troubleshooting

If your Mattermost users encounter issues when connecting calendars, creating events, inviting guests to events, or linking channels, we recommend restarting the plugin as a Mattermost system admin.

1. Go to **System Console > Plugins > Plugin Management**.

2. Under **Installed Plugins**, scroll to the **Google Calendar** section, select **Disable**, then wait for the **State** to change to **Not running**.

3. Select **Enable** and wait for the **State** to change to **Running**.

See the [Mattermost Google Calendar integration usage](usage.md) documentation to learn how to use the Mattermost Google Calendar integration.
