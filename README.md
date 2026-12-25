# Invoice reminder for n8n (Gmail + Notion)

Chasing a late invoice is awkward, so it often waits. This n8n workflow does it for you, from your own Gmail.

- Runs every morning at 9.
- Emails the client **1, 7 and 14 days** after the due date, with a different message each time.
- Stops after the third reminder, or as soon as you set the invoice to **Paid** or **Paused**.

It does not check whether you were paid and it does not read replies: you keep the status up to date in Notion.

## You need

- n8n (n8n Cloud is paid after its free trial, or you can self-host)
- A Notion account
- A Gmail account

## 1. Create the Notion table

Names and select options must match exactly.

| Column | Type |
|---|---|
| Invoice | Title |
| Client name | Text |
| Client email | Email |
| Status | Select: `Unpaid`, `Paid`, `Paused` |
| Amount | Text |
| Due date | Date |
| Reminders sent | Number |
| Last reminder | Date |

## 2. Set up the workflow

1. In n8n, create a workflow, open the menu, choose **Import from file** and pick `workflow.json`.
2. Create a Notion credential and select it in **all three** Notion nodes. The nodes expect an internal integration token; for OAuth2, change **Authentication** in each.
3. In Notion, open the page that holds your table, then **... > Connections**, and add your n8n connection.
4. Select your Gmail credential in **Send the email**.
5. In **Get records**, pick your table.
6. In **Your settings**, replace `YOUR NAME`. You can also change the days (`1,7,14`).
7. In the workflow settings, set your time zone.

## 3. Test it

Add a row with **your own second email address**, status `Unpaid` and a due date of yesterday. Run the workflow, then check your inbox and spam folder.

**A manual run sends real emails to every row that is due.** Set real invoices to `Paused` while you test.

When it works, **publish** the workflow (**Activate** in older versions). Before that, look at your existing rows: every overdue `Unpaid` invoice will get an email.

## Good to know

- Change the wording in **Pick who needs an email**: edit the sentences, keep the code around them.
- The Notion row is updated before the email is sent, to avoid sending twice.
- If Gmail fails, the workflow tries three times, then puts the row back and marks the run as failed in **Executions**. It is tried again on the next run. n8n does not email you about failed runs by default.
- You are responsible for what you send and for following the email and privacy rules that apply to you.

## Use

Free to use and adapt for your own business and client work. Please do not resell it.

---

This workflow is one of the twelve in the FollowUply pack. Questions or bugs: open an issue.
