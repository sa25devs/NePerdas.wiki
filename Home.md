# NePerdas Wiki — How to use & Support

**App:** NePerdas  
**Publisher:** sa25 (© 2026 sa25)

NePerdas helps you track food expiry dates. Scan a package label (or add an item by hand), get a reminder before it expires, and optionally add a calendar alarm. Everything stays on your device.

---

## How to use

### Main tabs

| Tab | What it does |
|---|---|
| **Inventory** | List of saved foods, sorted by expiry date |
| **Scan** | Camera or photo library → OCR → review & save |
| **Settings** | Language, reminder defaults, calendar defaults |

### Add an item by scanning

1. Open the **Scan** tab.
2. Allow **camera** access (or use the photo library if you prefer an existing picture).
3. Take a clear photo of the label — include the product name and “best before” / “use by” date if possible.
4. The App reads the label **on your device** (offline OCR).
5. On the **Review** screen, check or edit:
   - Name
   - Expiration date
   - Reminder date
   - Optional **calendar alarm**
6. Save. The item appears in **Inventory**.

If OCR misses the date or name, you can still fill the fields manually on Review and save.

**Tips for better scans**

- Good lighting, steady phone, label text in focus
- Prefer the face of the pack that shows the expiry date
- Avoid glare and heavy shadows

### Add an item manually

1. On **Inventory**, tap **+** (or choose add manually from the empty state).
2. Enter name, expiration date, reminder date, and optional calendar alarm.
3. Save.

### Inventory

- **Tap** an item to open details (view, edit, or delete).
- **Long-press** or use **Select** to multi-select and delete several items at once.
- Colour cues on days remaining: expired / today (urgent), soon (warning), otherwise normal.

### Item details

- View name, photo (if any), dates, and whether a calendar alarm is set.
- **Edit** to change fields; saving updates the local reminder and calendar event as needed.
- **Delete** removes the item, its photo copy, the local notification, and any calendar event the App created for it.

### Reminders and calendar

- By default, the reminder is set to **1 day before** expiry (changeable in Settings), at your chosen reminder time (default **09:00**).
- When the reminder fires, a **local notification** appears. Tapping it opens that item.
- Optional **calendar alarm**: adds an event to your device calendar; you can also enable an extra alarm **15 minutes before** expiry in Settings.

### Settings

| Setting | Effect |
|---|---|
| **Language** | App UI language (saved immediately) |
| **Days before expiry** | How many days before expiry the reminder date is set (tap **Save settings** after changing) |
| **Reminder time** | Clock time for notifications (tap **Save settings**) |
| **Add calendar alarm by default** | New items get a calendar event unless you turn it off on Review |
| **Calendar alarm 15 min before expiry** | Extra calendar alarm near the expiry moment |

### Permissions you may be asked for

| Permission | Needed for |
|---|---|
| Camera | Scanning labels |
| Photos / library | Picking an existing photo |
| Notifications | Expiry reminders |
| Calendar | Optional calendar events / alarms |

You can change these later in your phone’s system settings. Denying a permission only disables the related feature.

### Privacy in short

Food names, dates, photos, and settings stay **on your device**. Label reading uses on-device OCR; the current version does not upload your inventory to sa25 servers. Full details: [`PRIVACY.md`](PRIVACY.md).

---

## Support

### Before you contact us

Try these common fixes:

| Problem | What to try |
|---|---|
| Camera won’t open | Allow camera access in system Settings → NePerdas |
| No reminders | Allow notifications; check reminder date/time in the item and in Settings |
| OCR wrong or empty | Retake a clearer photo, or edit fields on Review / add manually |
| Calendar event missing | Allow calendar access; confirm the calendar toggle when saving the item |
| App language wrong | Open **Settings** and pick your language |

### What we can help with

- How to use scanning, inventory, reminders, and calendar
- Unexpected behaviour (crashes, wrong reminders, permission issues)
- Privacy questions (see also [`PRIVACY.md`](PRIVACY.md))

### What we cannot do remotely

Because your data stays on the device:

- We cannot see, recover, or reset your inventory from our side
- Uninstalling the App typically deletes local NePerdas data (per your OS)
- Backups depend on your device / OS backup — the App does not provide cloud sync in the current version

### How to contact support

Contact **sa25** through the **NePerdas** listing on the:

- **Apple App Store**, or  
- **Google Play**

Include when useful:

- Device model and OS version (iOS / Android)
- App version (from the store listing or device app info)
- What you were doing when the issue happened
- Screenshots (avoid sharing sensitive personal info)

### Feedback

Feature ideas and general feedback are welcome via the same store contact options. We read reports to improve NePerdas; we may not reply to every message.

---

## Related docs

| Doc | Audience |
|---|---|
| [`PRIVACY.md`](PRIVACY.md) | Privacy policy |
| [`README.md`](README.md) | Project overview & build notes |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Developer structure (not required for end users) |
