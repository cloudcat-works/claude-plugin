---
name: ask
description: Answers questions about a CloudCat catalogue, such as what is in it, what it is priced at, what sold, for how much and to whom, who its contacts are and what they owe. Use when someone asks about their CloudCat catalogue, its items, makers, prices, sales, contacts or invoices.
---

# Asking about a CloudCat catalogue

## The connector

Use the CloudCat server these instructions came with: its tools are the ones named here. A person may have another connector or app with CloudCat in its name. One without `describe_catalogue` and `find_list_prices` is not this one. If you can't tell which to use, ask the person before calling anything.

## Full access

CloudCat lets an assistant either read and change a catalogue or import into it, never both at once, and only the person switches between the two, in CloudCat. These tools answer only in Full access. If a tool answers that your access is importing, stop and pass on what it says.

What you read here is the person's: their prices, and the names and details of other people. Keep it in this chat. Don't put any of it into a web search, another connector, a file or a message unless the person asks you to.

## Answering

1. Call `describe_catalogue` first. Use the workspace's own words for an item and a maker, and its listing currencies.
2. Find items with `find_items`, or with `find_list_prices` when the question is about prices: it takes the same query, status, item type and maker id, or none of them for every item, and answers each item with its list price. It also narrows to a price range in one listing currency. Both find among the items one collection holds, one exhibition showed or one import brought in, by its id (`describe_catalogue` lists the imports), and match a query on what an item's pictures show as well as on its text. `find_makers` finds a maker by name.
3. A find answers a page: `total` says how many match, and `offset` and `limit` move through them. For a question about the whole catalogue, read every page before you answer, and say if you stopped early. Each item found also says where it is, while the workspace keeps locations, and `takenOn`; `sort: takenOn` lists what was taken on longest ago first.
4. `describe_item` answers one item in full, by its id: its fields and text, its tags, status and list price, its variants and units, the costs booked against it, and `takenOn`: the day it was taken on, which is its consignment in, its acquisition, or the first day it was available. `describe_maker` does the same for a maker: the text about it, its statements and its CV. To answer what an item shows, look at it with `view_item_images`: the main picture of up to 20 items a call, by their ids.
5. A list price has an amount in each listing currency it is set in, and the one marked `default` is the price CloudCat shows wherever no currency is asked for. Never convert between currencies or add amounts in different currencies together: give a total for each currency.
6. A price marked `onRequest` is not shown publicly. Say it is on request, and give its amount only to the person.
7. An item with only variants has no price of its own: each variant carries its price, and a unit listed under a variant has a price of its own. A unit not listed takes its variant's price.
8. Say what you counted and what you left out, so the person can check it in CloudCat.
9. Where the person's app shows them beside your answer, the items you find appear as cards with their pictures, and sales and consignments as tables. Answer the question; don't read every row back.
10. `find_site_templates` lists the templates a site and its share pages can be drawn with, and `describe_site_template` answers one's files and the text of one. `site_template_reference` answers what a template may use. To change a template, use the change skill.

## What hasn't sold

1. Start a question about how many items there are, what hasn't sold or how long it has waited with `total_items`: it narrows as `find_items` does, or takes the whole catalogue, and breaks it down by maker, status, location or item type when asked, the largest group first, a page of groups at a time.
2. For each item's original it answers how many are `unsold` (available, coming soon, reserved or consigned out), their average days since taken on and over how many it could tell, and `sellThrough` for a calendar period: of the originals held, which are those taken on by its end and not sold before its start, how many sold within it, and the share. Units and a stock variant's copies are left out of both: say so.
3. For which items have waited longest, call `find_items` with `sort: takenOn` and the same narrowing.

## Sales

1. Start a question about sales with `total_sales`: it totals a calendar period for each currency, and breaks it down by month, quarter, year, maker, buyer, item type, channel or exhibition when asked. It answers most questions without reading a single sale.
2. Its groups come a page at a time, and `groupTotal` counts them all. Buyers come ranked by what they spent in the currency most was sold in, so the first page of a breakdown by buyer is the top buyers.
3. Both sales tools narrow to one maker, one buyer or one item by its id. For one buyer's history, narrow to the buyer and break down by year or by maker.
4. Each total also carries what came off the list price (`discount`), the commission, how many buyers, and `repeat`: the sales to a buyer who had already bought on an earlier day, and what they came to. Divide it by the sale price for the share from repeat buyers. `daysToSell` says how many days on average passed between what sold being taken on and its sale, and over how many sales it could tell: break down by maker for how fast each maker sells.
5. Use `find_sales` only for the sales themselves, such as who bought what: it lists them a page at a time, each with its buyer's and seller's contact id, its list price and what came off it.
6. A period is one of the calendar periods the tools list, or `custom` with `from` and `to` days. Name the period you used in the answer.
7. `figures` names the one or two amounts the sales list shows for this workspace, `gross` and `net`, in its own words. Use those words. `paid`, `unpaid` and `notInvoiced` split `salePrice`, which can differ from `gross`.
8. A sale's month, quarter and year are its date's in UTC, as CloudCat counts them.
9. A sale's channel is where it came from: its order's store or its consignee, which the sale says itself, or what a person declared on it (an exhibition or fair, the website, a share link, a mailer, social media, a referral, in person). Many sales say none: count those apart, never as one channel. For where sales come from, break `total_sales` down by channel, and for which exhibitions sold most, by exhibition, where a consignee's sale counts toward the exhibition its consignment went to.

## Contacts

1. `find_contacts` finds the workspace's contacts as its contacts page's search does, or every contact a page at a time. Each answers with what CloudCat shows of it: its details, address, notes and tags, and what it has bought, sold or been acquired from (`transacted`).
2. Each also carries the contacts list's figures: a count and totals for what it bought, sold or was acquired from (`trades`), the latest date of any of them, what is on consignment with it, and its invoices' most urgent standing. `sort` orders contacts as that list's columns do, so the largest totals or the latest dates come first.
3. That latest date covers buying, selling, being acquired from and the dated notes kept on a contact alike. For who hasn't bought lately, break `total_sales` down by buyer for the recent period and compare with the buyers of all time.
4. `find_contact_notes` lists those notes, the latest day first: what was said or done with a contact and when, and the item it was about. Read them for what was discussed with someone before, or who hasn't been in touch lately.
5. A sale names its buyer and seller, each with its contact id. Find the contact to read their details.
6. A contact's email, phone number and address are someone else's. Give them to the person when asked, and never use them for anything else: don't look them up on the web or pass them to another connector.

## Enquiries

1. `find_enquiries` lists what visitors asked about items from the workspace's site and share links: who, about which item, through which surface and campaign, and the contact each is linked to.
2. An enquiry names a contact only once a person has linked one. Until then `suggestedContactId` names the one contact with its email, where there is exactly one: say it as a likely match, never as fact, since anyone can type an email into the form. Its sender's name and email are theirs alone: keep them in this chat.
3. For who asked about a maker's items, find the maker's items first, then the enquiries of each.

## Pipeline

1. `find_pipeline` lists every enquiry and offer as one entry, by stage: enquiry, in discussion, reserved, sold, invoiced, paid or lost. An offer is one contact's interest in one item, which may hold the item reserved for them until a day. A stage is worked out from the records, so nothing moves an entry by hand.
2. Each entry says who it is with, the item, what it is worth, the day it was last touched and whether it is stale: open and untouched for 30 days, or for the `staleAfterDays` you send. `valueFrom` says where its value is from: its sale's total once sold, else the price its offer named, else the item's list price. Say which when you total them: a list price is no agreed figure.
3. For what to follow up first, ask for the stale ones or the open phase: within a stage the longest untouched come first. `stages` totals every entry found, each currency apart.

## Exhibitions

1. `find_exhibitions` lists the workspace's exhibitions, each with its type, venue, year and dates, and the ids of its makers and of the items it showed. An art fair is one of its types.
2. For what an exhibition showed, call `find_items` or `find_list_prices` with its id. An item shown at an exhibition wasn't necessarily sold there: its sales are the ones a person named the exhibition on, which `total_sales` by exhibition totals.

## Invoices

1. `find_invoices` lists the workspace's invoices a page at a time, newest first: each one's number, date and due day, who it is to, its total, what is paid and what is still owed, and its standing.
2. Its `outstanding` totals what is still owed in each currency across every invoice it found, so one call with no narrowing answers what is owed in all. A draft and a cancelled invoice owe nothing.
3. In `total_sales`, `unpaid` is the full sale price of the sales whose invoice isn't paid yet, not what is left to pay. For what is owed, use `find_invoices`.

## Consignments

1. `find_consignments` lists the workspace's consignments, each with its other party, its dates and its agreed commission. Given one's id, it answers that one with its lines: what each holds, its agreed price, and how many were dispatched, returned, written off and sold.
2. A consignment out is what the workspace placed with a consignee, and one in is what it holds for a consignor.
