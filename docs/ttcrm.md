# CRM

Companies, leads, deals, calls and tasks in one place.

On the site: https://ttfunnel.ai/docs/ttcrm

A CRM built into TTFunnel, for teams that don't have one yet. Its tabs follow a sale: **Companies**, **Contacts**, **Deals** and **Tasks**. New people to sell to come from [Lead Gen](leads.md).

## The words

| Word | Means |
| --- | --- |
| Lead | A person you haven't talked to yet, from your lead lists |
| Company | Where a deal happens. **Start a deal** on a lead adds one |
| Contact | A person at a company |
| Deal | One thing you sell to a company, with an amount and a stage |
| Call | A meeting your notetaker recorded, with a score from 0 to 100 |
| Task | Something to do, with an owner and a due date |

## Companies

The list shows each company's deal stage, last call, last group message and last follow-up, with the face of whoever did it. The last call and follow-up show a short summary, with more on hover or tap. Click a stage to move the deal.

Open a company to see everything on one page: its deals, what's left to do, then what happened, newest first. Details and contacts are on the right; click one to change it. **Add** makes a task, note, deal or contact, attaches a file, or links a call.

With Google Calendar connected in [Integrations](integrations.md), the page also shows your meetings with the company's people: the ones still to come under **To do**, the ones that happened in the timeline. A meeting counts when someone invited is one of the company's contacts or writes from its domain. Where Gmail is available, your email threads with them show the same way, newest message first. Press a title to open it in your calendar or mailbox. Ask Vendi "what did I last say to Acme?" and it reads the same meetings and emails.

These come from your own calendar and mailbox each time you open the page. They aren't saved in the CRM, and a teammate opening the same company sees their own, never yours.

Note: Your calls are only yours until you turn on **Share my calls with the team** in Settings › Account. Admins always see every call.

## Calls

Each reviewed call opens with a **TL;DR**: a few bullets on what was discussed and decided. Calls reviewed before it existed show **Write the TL;DR**, which reviews the call again.

**Share** gives a call's notes a link, before or after it is reviewed. Pick who can open it: **Only me**, **My team** (teammates sign in first) or **Anyone with the link**, then **Copy link**. Switching back to **Only me** closes the link at once.

## Deals board

The deals list groups deals by stage. Switch to the board for one column per stage, with totals; closed stages fold away. Drag a card to move it. If a stage needs fields that are empty, you fill them first.

When a deal moves to a lost stage, the CRM asks why. Pick one of your team's reasons, or skip it. The reasons are the choices of the **Lost reason** field, which an admin changes in **Settings**.

## Reports

**Reports** shows one pipeline's numbers:

- **Forecast**: open deals by the month they should close, with the weighted amount (each deal's amount times its stage's probability).
- **Win rate**: deals won out of deals closed, with the average won deal and the days it took to win.
- **Stage conversion**: of the deals that reached a stage, the share that went further.
- **Lost reasons**: why deals were lost, most common first.
- **Owners**: open, won and lost for each person.

Pick the period and an owner at the top. Won, lost and the stages follow the period; the forecast always looks ahead from today. You see the numbers of the deals you may see. Ask Vendi "how is the pipeline doing?" for the same numbers in chat.

## Contacts

Every person at every company, in one table. Search, filter and save views like any list; open a contact to change it or see its company.

## Tasks

Tasks are grouped by due date.

## Views

Search, filter, pick columns and save the result as a view for the team. Views show as tabs above the list.

**Filter** adds an owner, a stage or a condition. Each filter in force shows as a chip under the tabs, the open view's own ones too: remove a chip to drop it, then **Update view** to keep the change. With two filters or more, the first chip picks **All of** or **Any of**: a record needs every filter, or just one of them.

## Working in a table

Click a value to change it. Select several records to act on them together. Open a record and move to the next or previous one with the arrow keys or J and K. **Ask Vendi** works from a record, and records Vendi mentions in an answer show as live chips.

## Notes and files

Type **@** in a note and pick a teammate. When you save it they're told, in TTFunnel and in the chat app they linked, who wrote it, what it's on and how it starts. If the note is on a record they can't see, they're only told who named them. Each person is told once per note. If they can't be reached, they see it the next time they open the CRM.

Every record takes files, up to 20 MB each and 50 per record. Press **Attach** under Files on a record, or **Add › File** on a company. Whoever can see a record can download its files, and whoever can change it can attach and remove them. A removed file is erased at once. When a record is deleted its files are kept for 30 days, so undoing the delete brings them back, then erased; a team admin can erase them right away from the line that confirms the delete, or later from **Settings › Files**. A team's files can add up to 5 GB, deleted records' files included; **Settings › Files** shows how much they take.

Ask Vendi to leave a note for a teammate and it names them the same way. That note reaches another person, so its card waits for you, on Autopilot too. Vendi lists a record's files by name but can't open or attach one.

## Bring your records in

**Import** takes a spreadsheet saved as CSV. Each column starts where the CRM would put it, and you can move any of them. One row can fill a contact, their company and a deal, and the three get linked. Before anything changes you see how many records it adds and updates, and which values have a problem.

Rows are matched to the records you already have: contacts by email, companies by website or name, deals by name within their company. Importing the same file twice adds nothing.

The import runs in the background. When it's done, a line above the list says what it added. For a day that line offers **Undo import** and a file with the rows that had problems. Undo leaves alone any record someone changed after the import.

You can also attach the file in a chat and ask Vendi to import it. Vendi places the columns, adds fields for the ones the CRM has no field for when you're a team admin, and shows a card before anything is imported.

Team admins can copy companies, contacts, deals and notes from HubSpot once. While the CRM is empty, **Add demo data** fills it with made-up records to try it.

## Take your records out

Open the **More** menu above the list and choose **Export as CSV**. The file holds the list as it's filtered, with every field. Change it in a spreadsheet and import it back: the Record ID column updates the same records instead of adding new ones. Vendi can send you the same file as a link.

## Duplicates

**More › Find duplicates** lists contacts, companies or deals that look like the same one: a shared email, website or phone number, or the same name at the same company. Pick the one to keep and press **Merge**. It takes the fields it lacks and every note, task and linked record of the others. **Not duplicates** stops a group from coming up again.

You can also tick two or more rows in a list and press **Merge**, or ask Vendi to clean up duplicates. One undo brings the merged records back.

## Admin settings

Team admins open **Settings** to add fields, set which fields each stage needs, and choose what members can see and change: everything, only their own records, or nothing.

A field can be text, a number, a date, a date and time, a choice list, several choices at once, yes or no, an owner, a web address, a phone number, or **calculated**. A calculated field works its value out from the record's number fields, like `{Amount} * {Margin} / 100`: nobody types it, it's never out of date, and lists sort and filter by it.

Under **Pipeline**, **New pipeline** starts a second sales process, like renewals or partners, with its own stages. A pipeline can be renamed, and removed once no deal is in it.

## History

Every change is kept in the record's history and can be undone. To delete a company, open it and choose **⋯ › Delete company**: its contacts, deals and notes stay, only unlinked from it, and **Undo** right after brings it back with its links. When Vendi changes the CRM from a chat, it asks first, like any other app. Many records for one request come on [one card](approvals.md), and one undo takes them all back. Admins can download a full copy from **Repository**.
