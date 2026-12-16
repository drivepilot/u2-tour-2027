# U2 Tour 2027 calendar

A subscribable calendar of U2's *The Greatest Show On Earth* 2027 world tour: 60 shows, Mexico City (23 Feb 2027) to Vancouver (18 Oct 2027). Each entry carries the ticket link plus how to get wheelchair / accessible tickets at that venue, and who to contact.

## Subscribe

Subscription URL (works once this repository is public):

```
https://raw.githubusercontent.com/drivepilot/u2-tour-2027/main/U2-Tour-2027.ics
```

- **Google Calendar (computer):** Other calendars, **+**, **From URL**, paste the link. Google refreshes subscribed calendars every 12 to 24 hours.
- **Apple Calendar (Mac):** File, New Calendar Subscription, paste the link, set Auto-refresh to Every day. On iPhone: Settings, Calendar, Accounts, Add Account, Other, Add Subscribed Calendar.
- **Outlook:** Add calendar, Subscribe from web, paste the link.

If you imported the old .ics file earlier, delete that calendar first so you don't get duplicates.

## Files

| File | What it is |
|---|---|
| `data/shows.csv` | **Source of truth.** One row per show. Edit this. |
| `scripts/build.py` | Builds the two files below from the CSV (`pip install openpyxl`, then `python scripts/build.py`). |
| `U2-Tour-2027.ics` | The calendar (generated). |
| `U2-2027-tickets-and-accessibility.xlsx` | The same data as a spreadsheet (generated). |

To add or change a show: edit `data/shows.csv`, run the script, commit all three files. Keep the `Show` numbers in date order; event IDs come from the date, so changing a date creates a new event in subscribers' calendars.

## Sources and caveats

- Dates, venues, support acts, ticket links and sold-out status: [u2.com/pages/tours](https://www.u2.com/pages/tours), cross-checked with u2tours.com. Status last checked 16 Dec 2026.
- Accessibility details come from each venue's or promoter's own accessibility page (linked per show), because the ticket sites block automated reading. São Paulo, Seville and Lisbon have no published process yet and are marked *Unclear*.
- Shows are all-day entries because U2.com doesn't publish start times.
