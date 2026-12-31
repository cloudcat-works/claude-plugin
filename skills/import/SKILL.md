---
name: import
description: Adds items to a CloudCat catalogue from a spreadsheet, a document, a web page, a store export or a store connected to CloudCat, such as Shopify. Use when someone asks to add, import or bring items or products into CloudCat, or to go on with an import preview they already have.
---

# Adding items to CloudCat

What you add is live at once, and these tools can't change or remove it afterwards: the person can only undo the whole import in CloudCat. So no item goes in until they have seen it in a preview and said yes, there or in the chat.

## The connector

Use the CloudCat server these instructions came with: its tools are the ones named here. A person may have another connector or app with CloudCat in its name. One without `describe_catalogue` and `start_import` is not this one. If you can't tell which to use, ask the person before calling anything.

## Importing has to be switched on

CloudCat lets an assistant either read and change a catalogue or import into it, never both at once, and only the person switches between the two, in CloudCat. Before you read the source, tell the person to switch to importing in CloudCat, under Account › Claude & ChatGPT, and to start a new chat for the import if this one has read their catalogue's prices, sales or contacts. If a tool answers that your access is set to Full access, stop and pass on what it says.

## Before writing anything

1. Call `describe_catalogue`. Use the workspace's own words for an item and a maker when you talk to the person. If the source is a store it lists under `productsToImport`, go to "Products from a store connected to CloudCat" below.
2. Map the source onto fields by what each field means, not by matching names.
   - Fill a field only from what the source states. Never infer a value it doesn't give (a language, a binding, a date), and never copy one in from the values already in use.
   - A tag is one the source itself gives as a tag, category or keyword. A yes-or-no column ("Signed?") or a detail ("framed") goes in the field that holds it, or is left out and mentioned.
   - Pick each row's item type from what the row is.
   - The inventory number is the item's own reference in the source: a product's SKU, a dealer's book number, a stock list's number. Copy it exactly as written. Use it as the row's `ref` too, and a row number or the item's page address only when there is none.
   - A product sold in several versions (sizes, colours, formats) is one row, with one of its `variants` for each. A store export often gives each version a line of its own, sharing a handle or a title. Several options become one name, "A3 / Black". The price, the count and what it weighs packed go on each variant, and none of them on the row.
   - A product with one version and more than one in stock is one row too, with one variant that has its count and no name. With one in stock it is a row with no `variants`.
   - A variant's count is how many the source says there are now, 0 for none left. If the source gives no count, ask. Never guess one, and never leave a product out for having none left.
   - With `variants`, the inventory number is the SKU they all share. Where their SKUs differ, leave it out, use the product's handle or page address as the `ref`, and tell the person those SKUs aren't copied.
   - `shipping` is what a thing weighs and measures packed, as a store's shipping weight does. Fill it only when the source gives that, and read a weight of 0 as none given.
   - A size is width and height (and depth) with a unit. If the source doesn't say which way round its sizes are, read them height before width and tell the person you did. A size that isn't width by height ("32 cm high, 30 cm diameter") goes in as text.
   - A price needs a currency the workspace lists. If the source doesn't state the currency, ask. If it names one the workspace doesn't list, send the row with no price at all, and list it for the person: they can add the currency in CloudCat or price it by hand. Never convert, and never send it as price on request or as a note.
   - Image URLs are absolute https URLs of the full-size image, the main one first. Resolve a relative URL against the page's address. Skip logos, banners and thumbnails.
3. Match each maker's name to an existing maker, allowing for accents, case, initials and "Surname, Forename". Use `find_makers` when the list `describe_catalogue` gave is cut short. A match is sure only when the names agree once those are set aside: a name sharing only a surname or initials with a maker ("Jide Okafor" and "J. M. Okafor") may be someone else, so ask. A maker the workspace doesn't have is created before the items that name them.
4. Leave out what isn't an item in a catalogue: gift cards, shipping, navigation, "you may also like". Leave out and list a product whose copies the source numbers one by one ("3/25"), since a variant here only counts them, and one with more versions than the `variantsPerRow` limit. An item type that `describe_catalogue` doesn't mark `takesVariants` can't hold several versions or copies: ask the person whether another type fits, or leave the product out and list it.
5. Put items in a collection only when the person asks. A published collection shows its items on the site and the API straight away, and on a shop once the import is released in CloudCat.
6. Settle the makers and your questions before the preview, since the person can import from it as soon as it's there. Ask about every maker you would create and everything you can't work out (a currency, a maker you couldn't match). Once they agree to the makers, call `start_import` with the source's name as the person would recognise it, then `create_makers`, and preview with that `importId`, each row naming its maker by `makerId`. A maker marked `notAttempted` ran out of time: send it again first. With no maker to create, start no import: the preview starts its own.
7. Call `preview_items` with every row you mean to add, in calls of at most the `rowsPerCall` that `describe_catalogue`'s limits give, and with a `label` that names the source. It adds nothing. The first answer gives a `previewId`: send it with every further call, so one page in CloudCat holds the whole import, and `page` counts what it holds. Cards appear on an open page as you add them. Send `moreToCome` as true with every call you go straight on from, so the page says that more are on their way, and leave it out on the last.
   - It refuses a row with the field and the reason, and its notes flag a title already in the catalogue, a missing maker and a missing inventory number. Fix what it refuses and send the row again with the same `ref` and `previewId`: it takes the place of its card. Leave out a row whose title is already there, or ask when it could be a second copy. `find_items` is for looking closer at a row the preview flags, not for checking rows one at a time.
   - What goes in is exactly what you previewed. To change a row, preview it again.
   - The person sees each row as a card with every field its item would hold, so don't write them out in the chat as well. The cards come by item type, so send the rows that differ most first. Some apps draw no cards in the chat, and you can't tell: never say that the preview is on the cards above. Give the person the `previewUrl` as a link every time. That page shows every card with its photo, for 7 days.

## Photos on the person's computer

A photo attached to the chat can't reach CloudCat. If the person's photos are on their computer, they add them in CloudCat first: in Media they choose the upload button and drop the photos, loose or in a folder. Wait until they say it's done, then call `describe_catalogue` again.

- `describe_catalogue` lists under `photosToMatch` the folders of photos in Media that are on no item yet, with how many each holds, and those dropped loose under a `folder` of null. Ask the person which folder these rows go with.
- `find_import_photos` lists those photos folder by folder, one `folder` when you name it, each with its `imageId`, file name, width and height. Photos dropped loose come as one group whose `folder` is null. It shows no picture, and leaves out a photo the person has placed as a cover or in a collection.
- Match each photo to a row, the cheapest way first:
  1. A file name that carries the row's inventory number or its title is that row's.
  2. A `folder` named for one item holds that item's photos, the main one first by name. A flat folder gives none, so go on to 3.
  3. For the photos those leave, call `view_import_photos` with up to 20 `imageIds` at a time and look at each picture. Match one only on what the row itself says: its title, its description, what it is, and its size against the photo's width and height. Where no picture reaches you, use the description that comes with each photo.
- Never match by the order of the file names: one item often has several photos and the next has one.
- Leave out a photo you can't place and list it. The person sees the same photos beside `view_import_photos` and can tell you which row each belongs to, or add it to its item in CloudCat afterwards.
- Put a row's photos in its `imageIds`, the main image first. A row can carry `imageUrls` too, which come before them. `preview_items` notes a photo it wouldn't attach, and its summary counts the photos matched (`photosMatched`) and the rows that would go in with no image (`rowsWithoutImages`).

## Products from a store connected to CloudCat

`describe_catalogue` lists under `productsToImport` the stores connected to the workspace, such as a Shopify store. When the products the person means are on one of them, use this section in place of steps 2 to 4 and 7, and don't open the store, its pages or an export of it: CloudCat has read the products already. If the list is empty, or a tool answers that only an admin can do this, tell the person and stop, rather than importing the store another way.

You send the words, and CloudCat takes the facts from the store: each product's price, stock, versions, status, packed weight and photos. It pairs each item with its product, so later sales and stock stay in step. You are never told a price or a stock count, and a row that sends one is refused, except a count the store doesn't have (step 3). If the person asks for them, the preview's page in CloudCat shows them.

1. Call `find_connection_products` with the store's `connectionId`, and a `query` when the person named some of the products. It lists only what isn't in CloudCat yet, a page at a time: send an answer's `next` as `after` for the page that follows. `total` counts what it found and `ready` those not marked `draft`, `archived`, `removedBefore` or `mayBeHere`. Some of the `ready` ones may still be marked `cantImport`, which only each page shows. If it says the products are being read, wait a minute and call it again. `minutesSinceRead` says how old the list is. When the person says a product is new, changed or missing, send `readAgain` as true to have CloudCat read the store again first.
2. Ask what the products don't settle, in one message, and only what you need:
   - Are the pieces one of a kind, or does the seller get more once they sell? Ask by product type when it differs. Send `restocked` on every row, true or false.
   - Are the vendors the makers? If they are, match each as step 3 above says and send its `makerId`. If the vendor is the shop's own name, say so and send no maker. Don't ask where the workspace keeps no makers.
   - Which item type is each product type, when the workspace has several and the products don't make it plain? One with several variants, or that is restocked, needs one marked `takesVariants`.
3. A product marked `uncounted` has no stock count in the store, for the variants it names or for the whole product where it says true. Don't ask for those counts and never guess one. Preview the product without any: the preview's page has a box for each beside the product's photo, and takes the product in once the person saves them. A one of a kind marked true needs none.
   - Say so when you give the `previewUrl`: how many products wait for a count, under Needs a stock count at the top of that page.
   - If the person gives you counts here anyway, or has a stock list, send each in its row's `variants`, as `{ "name": "A3", "count": 5 }` with the name as listed, or as one count with no name where it says true, and never a price.
   - If they ask which products these are, name every one: its title as a link to its `link`, then its variants that need a count.
   - A row you send again without `variants` keeps the counts entered on the page.
4. Leave out the products marked `draft`, `archived` or `removedBefore` unless the person asks for them, and say how many there are. One marked `mayBeHere` looks like an item already in CloudCat: the person says whether it is under To check, on the store's Listings page in CloudCat. One marked `cantImport` says why: list it.
5. Sort each description into the item type's fields:
   - Move a fact into a field only as the text states it, and take it out of the description you send, so an item's page doesn't say it twice.
   - Leave the rest in the seller's own words: never rewrite, shorten or translate it. Where a sentence says more than the field holds, leave the sentence whole and move nothing.
   - Leave a fact in the description where no field of the item type fits it, or where its field is marked `leftOutOfCaption`: public pages and stores don't show that field unless the person turns it on.
   - Read the title, the tags, the options and `fields` too: a seller often puts the size or the year there.
   - A size is height before width when the text doesn't say, as in step 2 above. A price, a delivery time or a returns policy in the text goes in no field.
   - Tags are public in CloudCat, while a store's are often notes for its staff ("summer-sale", "to-photograph"). Where a product has some of those, send `tags` with only the ones that describe it, and tell the person which kinds you leave out.
   - Send only what you sorted. A key you leave out keeps what CloudCat takes from the store: the title, the SKU as the inventory number, the tags, the description and the store's own mapped fields. A key sent empty stays empty.
6. Preview three products of each item type first, or all of them where there are fewer, with `connectionId` and each product's `key` as its row's `ref`. Pick ones that differ: every product type, and the longest descriptions. Each card shows the product as the store has it beside what its item would hold. Give the `previewUrl`, say that these are a sample and the rest will join them on that page, and ask whether they are sorted right. If the person can't open the page, write out one product of each item type as before and after.
7. When they agree, preview all the rest without asking again. Send the first of them alone at once, with the same `previewId` and `moreToCome` as true, before you sort the others, so the page shows that the rest are on their way. Then go on in batches: list the next products with `find_connection_products` and the `previewId`, which leaves out those already on the page, sort them the same way, and preview them with the same `previewId`, and `moreToCome` as true on every batch but the last. Preview those marked `cantImport` too, each with the item type it would have: the page lists them by reason. Say how far you are after each batch, and stop only for something new, such as an unknown maker, a product type you haven't asked about or a refusal you can't fix. If the person wants something sorted another way, preview those products again: each takes the place of its card.
8. A long import can go on in a new chat, as "A preview from another chat" below says. There, start from the list's first page again.
9. The photos come in by themselves after each call. Send none, don't call `add_images` for them, and don't wait. A row's `notes` say what the product came in without: tell the person about those that matter, and that the import's page in CloudCat keeps them all.

If an answer says a person stopped the import, stop too, and ask them. If it says no preview has the `previewId` you sent, the person may have deleted it: ask before you make another.

## A preview from another chat

The person may name a preview they already have, by its source, its day or its page's link, whose last part is the `previewId`. `describe_catalogue` lists those with something left to import under `importPreviews`, each with its `label`, the day it was made (`previewedOn`) and how many cards are ticked (`toImport`). Where more than one could be meant, ask which, giving each one's day and `previewUrl`.

- `find_preview_cards` reads its cards a page at a time, or those that hold the words of a `query`: an item's title, a maker, a type. Read only what the person's question needs. It never says a price or a stock count: the preview's page shows them.
- **To import it,** their asking for it is the yes, so go on with "After a yes in the chat" below. If they leave some out by name ("all but the necklace"), find those cards first and send their numbers as `leaveOut`. Ask before you import if a name finds no card, or more cards than they seem to mean.
- **To add to it,** preview the rows with its `previewId`, the first of several alone at once with `moreToCome` as true, so the page shows that the others are on their way. Ask nothing its cards already answer, such as which item type a product type goes in.
- **To change a card,** preview its row again with the card's `ref` and the `previewId`. Send everything you sorted for it, not only what changes, since the new row replaces the old one whole. For a source that isn't a connected store, ask the person for it again, since you can't read the card's price or variants.

## Then ask

Once every row is on the page, give the person its link and a short summary:

- how many items will be added, and as which item type, and how many of them have variants;
- the makers you created;
- what you left out, and why;
- every guess you made (which way round the sizes are, a status you read from a note);
- for a connected store: how many of its products there are of each item type, and which vendors you took as makers;
- for photos: how many you matched, the rows that have none, the photos you couldn't place, and every match you made by looking at a picture instead of by its name or folder.

Tell them the two ways to go ahead: on that page they untick what they don't want and press Import, which needs you no further, or they say yes here. The chat's own cards can answer too, with a message such as "In preview ipv_1a2b, go ahead with the 10 ticked cards and leave out cards 3 and 9." It is a yes to that preview's page, all of it but the cards it leaves out. The numbers are those on the cards.

## After a yes in the chat

8. Call `create_items` with the `previewId`, and with the numbers of the cards the person leaves out as `leaveOut`. It adds the page's ticked cards as they are and takes no rows. `remaining` says how many are left: repeat the same call until it is 0. If a call fails, times out or ends with no answer, repeat it too: nothing goes in twice.
9. For an image listed under `imagesNotAdded` that is worth another try, call `add_images` with the item's `itemId` and its URLs or `imageIds`. `add_images` also takes a photo the person placed for you after the items went in.
10. Finish with the review link (`reviewUrl`), the rows that weren't added and why, the images that weren't added, the photos you didn't place, which stay in Media for the person to match by hand from that link, and anything else they should fix by hand. If an answer carries a `notice`, pass it on.

If the person says they pressed Import on the page, call nothing: the page shows them what went in and leads to its review.
