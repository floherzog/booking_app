# Booking

A Mac app for booking a band: one list of venues, who is due for an email and
when to follow up, email templates, and drafts or sent mail from your own
account. There is a web version of the same app too.

**[Download the latest release →](https://github.com/floherzog/booking_app/releases/latest)**

This repository only holds the releases; the source is private.

## Installing

Take `Booking-<version>-arm64.dmg` for Apple Silicon (M1 and later) or
`Booking-<version>-x64.dmg` for an Intel Mac.

1. Open the `.dmg` and drag **Booking** into **Applications**.
2. Open Booking. The first time, macOS says it *could not verify* the app.
   Booking is signed, but not notarised by Apple, which needs a paid developer
   account. Click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down to the line about
   Booking and click **Open Anyway**, then confirm. From then on it opens like
   any other app. (Right-click → Open no longer does this since macOS 15.)

**Or with Terminal.** Before step 1, take the download's quarantine flag off the
`.dmg`. The app then opens straight away, with no steps 2 and 3:

```sh
xattr -dr com.apple.quarantine ~/Downloads/Booking-<version>-*.dmg
```

Run it on the `.dmg`, not on the installed app: macOS 14 and later won't let
Terminal change an app in Applications.

**Updating.** Booking checks for new versions itself. When one is out, a banner
appears: **Download**, then **Quit and install**. Nothing else to do, and no
Terminal step.

## How to use it

### 1. Your venue list

Booking works on one CSV file: a row per venue and band, with columns like
Venue, City, Country, Email, Contact, Last emailed, Follow Up Date and Note.

- **Settings ▸ Data & storage** says where the list lives: a file on your Mac
  or a CSV in a GitHub repository. You can keep several lists there and switch
  between them at the top left.
- **Import** opens a wizard. It replaces or adds to the table and matches your
  columns to Booking's. **+ New Venue** adds one by hand.
- A list with columns Booking doesn't use gets asked about them once: keep,
  delete or move each into one of Booking's columns (**Check columns…** in
  Data & storage opens it again). Columns Booking needs are added on save.
- Edits are staged. **Save** writes them, and first shows what changed.

### 2. Bands and rules

- **Settings ▸ Bands** lists your bands, their Dates on offer and which mail
  account each one sends from. **Venue types** (club, festival, …) can have
  rules of their own.
- Every venue is offered its band's Dates. Only a venue that gets other dates
  needs **Date exceptions** of its own; change a band's Dates and the rest follow.
- Under **Countries**, click a country once for *only this*, twice for *not this*.
- Every venue gets a **status** from its dates and notes: *Send*, *Follow up*,
  *Never contacted*, *Waiting*, *On hold*, *Confirmed*, *Missing info*, and so
  on. The numbers behind it (how often to write, festival windows) are under
  **Logic** and **Settings ▸ Rules**.
- The **Next batch** chip is who to write to now: the first due venues, plus
  any you add with **+ Next batch**. That mark comes off once the venue has
  been drafted or sent.
- The chips at the top filter the list. **Filter / Chips** holds column
  filters and lets you save your own.

### 3. Mail account

**Settings ▸ Mail settings**: add your account with its IMAP server (drafts and reading
replies) and SMTP server (sending), with an app-specific password. Booking then:

- puts drafts straight into your Drafts folder, or sends them;
- reads your mailbox to keep **Last emailed** and the **reply status**
  current. You approve each change before it is saved;
- shows a venue's emails in its view.

### 4. Templates

**Settings ▸ Mail templates.** A template belongs to a band and a language. It
can be limited to venue types and genres and given a name. Click a type or genre
once for *only this*, twice for *not this*; the closest match is used. The genres
to choose from are under **Settings ▸ Genres**.

- Placeholders fill themselves in per venue: `{{greeting}}` (“Liebe Anna”,
  “Dear Ben”), `{{venue}}`, `{{city}}`, `{{dates}}`, `{{text}}` (a personal
  line from the list) and more. In German, `{{article}}` gets “in der
  Kulturfabrik” but “im Kulturzentrum” right.
- A venue's **Country** decides the language, through **Settings ▸ Languages**.
  To write one venue in another language, pick it under **Email language**,
  next to Country in its view. The Country then reads `Belgium (de)`.
- **Leave out days with a confirmed gig** (Settings ▸ Mail templates) takes a
  band's upcoming gigs out of the dates it offers.
- If several templates fit the same venues, one is the **default**, used for
  bulk and scheduled runs. Drafting a single venue, you can pick another.
- The preview in the template editor has its own **Create draft**: it drafts
  to the venue shown, with the template as it is, even one that venue would
  not usually get.

### 5. Writing to venues

- **One venue:** open it (click its row) and press **Create draft**, or
  **Send now**. The row's ✉ button does the same from the table.
- **Many:** **Select** rows (click, shift-click or drag), or use a chip, then
  **✉ Email**. Choose drafts only, send now, or let the **Auto** column decide
  per venue. **At a time…** schedules the run, once or daily/weekly.
- **Something to say only once:** under a venue's Outreach Text, switch on **Only
  for the next email**. The permanent text is back after that email.
- **Two venues, one address:** the venue view links them. A run writes to only one
  of them; the other starts unticked, with the reason.
- Each run updates **Last emailed** and the counts as staged edits for you to
  save.
- You can close the window while mail goes out or a Save runs: the work carries
  on, and a small banner at the top shows it until it's done.
- In a venue's **Emails** list, a band in amber is one this venue has no line
  for. A subject in red names none of your bands.

### 6. Small things that help

- **Bookmark** a venue (the bookmark icon) to find it again with the
  *Bookmarked* chip.
- **Map** shows the list on a map.
- **Esc** leaves select mode and closes dialogs.
- The app is in English or German (Settings ▸ General ▸ Language).

### 7. The web app

The same app runs in a browser, on your own web space, with the list on
GitHub. In **Settings ▸ Advanced ▸ Sync with your web app**, the Mac app and
the web app share rules, bands, templates and languages. Mail passwords stay
on the Mac.

**iPhone widget.** In **Settings ▸ Advanced ▸ Agents ▸ iPhone widget feed**,
switch the feed on and copy **Link for the widget** into a Home Screen widget.
The widget shows your drafts of the last 7 days, the Next batch and Action
needed. Tapping an entry opens it in the web app, which still asks for your
access code: links ending in `#venue=…` open a venue, and `#list=drafts`,
`#list=nextBatch` or `#list=actionNeeded` open a list. The widget's link has no
key, so while the feed is on, anyone who knows it can read venue names, cities
and bands (no subjects, no addresses, no text). Switch the feed off to close it.
The **link with key** is for agents and scripts, and includes subjects.
