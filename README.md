# easyCRM: your own CRM, online

> **Looking for the free version?** It is **[easyCRMLite](https://github.com/antoniospecchia/easyCRM)**: open source, for one person, on your own computer.

easyCRM is a CRM for small businesses that you install on **your own hosting**. You and your colleagues open it from any browser, on a computer or a phone. The copy is yours, the server is yours, the database is yours: nobody else's data is in it, and we have no access to it.

**£100, paid once.** No subscription, any number of users, and updates are free.

## Before you download

| | |
|---|---|
| **Price** | £100, once, for one copy in your organisation. We do not add VAT; in the European Union the reverse charge applies. You install it, pay, and receive the code that opens it. To try it before you pay, use [easyCRMLite](https://github.com/antoniospecchia/easyCRM) |
| **For** | Businesses and organisations. It is not sold to private consumers |
| **Hosting** | Yours, and not included in the price. It must run **Node.js 22.13 or newer** and **PostgreSQL 17 or newer**. We run easyCRM on SiteGround (GrowBig plan or higher), and the guide follows SiteGround step by step |
| **A web address** | Such as `crm.yourcompany.com`, with https |
| **Email** | Works with mailboxes on your own domain that accept IMAP with a password. **Gmail, Google Workspace, Outlook and Microsoft 365 do not work at present**, even on your own domain |
| **Skills** | You do not need to be a developer. You need to be comfortable with the control panel of a hosting account |
| **Support** | Not provided, and with the guide it should not be needed |

**Not sure yet?** Try [easyCRMLite](https://github.com/antoniospecchia/easyCRM) first. It is free, it works in the same way, and what you enter there moves to easyCRM.

## What it does

- **Deals and pipelines**: a pipeline for each kind of business, with stages that have a timeframe and critical tasks, and a board where deals move from stage to stage
- **A page for every contact, company and deal**, with its history, tasks, notes and documents (as web links)
- **Several users, with roles**: admin, user, and an editor who adds and changes records but deletes nothing. Everybody confirms the sign-in with a code on their phone
- **Your email in each contact's history**: the messages you send and receive, read from your mailboxes. Nothing in the mailbox is moved, marked or sent
- **People added from your emails**: put one address in BCC, or forward an email to it, and review the card before it is saved
- **Your meetings in each contact's history**, read from Google Calendar, Apple, Outlook and most others, by a private link
- **Your tasks in your calendar**, when they have a time
- **A User's Guide** for you and your colleagues, inside easyCRM and in the ZIP
- **Search, saved filters, bulk actions, imports and exports** in CSV, and a backup of everything whenever you want it

## How it goes

1. **Download** `easyCRM-4.0.12-customer.zip` from **[Releases](https://github.com/antoniospecchia/easyCRM-online/releases/latest)**, under **Assets**, and unzip it. Do not use the green **Code** button or the "Source code" files: the program is not in them.
2. **Install it** by following the *easyCRM installation guide*, the PDF inside. When you finish, easyCRM shows one page only: **Activate easyCRM**.
3. **Pay**, as explained on **[How to pay](https://easycrm.me/how-to-pay/)**.
4. **Send your order by email** to **contact@easycrm.me**, with:
   - **your company's details, for the invoice:** name, address, VAT number or, if you do not have one, another proof that you are in business, and the name the payment comes from;
   - **the product's details:** easyCRM and its version, your domain, and the installation number shown on the activation page.
5. **Receive your code** by email, within one working day after the payment has arrived and we have these details. A bank transfer can itself take a day or more.
6. **Enter the code**, and easyCRM opens. It does not ask for it again, not even after an update.

**Refund:** within 14 days of receiving the code, no questions asked. Save a backup, press **Disable this copy** in **Settings → About**, and ask for the refund by email with the same details and the confirmation that easyCRM shows. Your data stays in your database.

By paying you accept the **[terms and conditions](https://easycrm.me/easycrm-terms/)**.

## Coming from easyCRMLite

Everything comes with you: contacts, companies, deals, tasks and history. In easyCRM open **Settings → Imports** and choose the backup of easyCRMLite pg, or the `crm.db` of easyCRMLite 2.10. Every value is compared, and if anything differs nothing changes. You can bring in a copy to try first, and do the real move when you are ready.

Files on your computer that you attached to contacts in easyCRMLite 2.10 do not open online: only web links do.

## Updates

New versions are published here, under **Releases**, and are free for every registered copy. Your data, your settings and your code stay as they are.

To be told when there is one, press **Watch → Custom → Releases** at the top of this page (it needs a free GitHub account).

## The code is open to you

easyCRM is sold, and it is not closed. The program you download is the code itself, readable, with nothing hidden: you can check what it does with your data, and **change it for your own use**. If you do, know that:

- **An update replaces the program**, so your changes are lost unless you make them again. Keep a copy of them.
- **If you change the database, an update may fail.** Save a backup first.
- A changed copy is your own responsibility: we cannot look into faults that come from the changes.
- The activation must stay as it is, and the program, changed or not, may not be passed on, published or sold.

This is what is called *source available*. It is not an open source licence, because it does not allow redistribution. The exact conditions are in the [LICENSE](LICENSE). If you want a CRM that is open source, [easyCRMLite](https://github.com/antoniospecchia/easyCRM) is.

## Problems and ideas

Found a fault, or have an idea? Write it in **[Issues](https://github.com/antoniospecchia/easyCRM-online/issues)**, with your version (**Settings → About**) and your host. Everybody can read what is written there, so never include your activation code, passwords, setup keys, links or your customers' data.

For payments, codes, refunds, or a **security problem**, write to **contact@easycrm.me** instead.

---

Created by **Antonio Specchia** · <https://easycrm.me>
Published by Strategic Links London Ltd.
