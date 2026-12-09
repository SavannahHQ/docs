# Calendar (iCal) Source

If your community's events live in a shared calendar, such as Google Calendar, Outlook or a conference platform, you can add that calendar as a source using its iCal link (an address that usually ends in `.ics`). Give the source a name and paste the link into the `iCal URL` field.

> In Google Calendar the link is under the calendar's settings, as `Public address in iCal format` or `Secret address in iCal format`. Use the secret address for a calendar that isn't public, and keep it to yourself, as anyone with it can read the calendar.

## Channels

The calendar is your only channel, named after the calendar itself.

Savannah imports each event in the calendar. The event's organizer is added as its host and given a `Hosted` contribution, and anyone invited is added as an attendee. People are identified by their email address, so Savannah can suggest merging them with their accounts on your other sources.
