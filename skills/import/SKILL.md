---
name: import
description: Adds items to a CloudCat catalogue from a spreadsheet, a document, a web page or a store export. Use when someone asks to add, import or bring items into CloudCat.
---

# Adding items to CloudCat

What you add is live at once, and these tools can't change or remove it afterwards: the person can only undo the whole import in CloudCat. So nothing is written until they have seen what will go in and said yes.

## The connector

Use the CloudCat server these instructions came with: its tools are the ones named here. A person may have another connector or app with CloudCat in its name. One without `describe_catalogue` and `start_import` is not this one. If you can't tell which to use, ask the person before calling anything.

## Importing has to be switched on

CloudCat lets an assistant either read and change a catalogue or import into it, never both at once, and only the person switches between the two, in CloudCat. Before you read the source, tell the person to switch to importing in CloudCat, under Account › Claude & ChatGPT, and to start a new chat for the import if this one has read their catalogue's prices, sales or contacts. If a tool answers that your access is set to Full access, stop and pass on what it says.

## Before writing anything

1. Call `describe_catalogue`. Use the workspace's own words for an item and a maker when you talk to the person.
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
6. Call `preview_items` with every row you mean to add, in calls of at most the `rowsPerCall` that `describe_catalogue`'s limits give. It saves nothing. It refuses a row with the field and the reason, and its notes flag a title already in the catalogue, a missing maker and a missing inventory number. Fix what it refuses. Leave out a row whose title is already there, or ask when it could be a second copy. `find_items` is for looking closer at a row the preview flags, not for checking rows one at a time. Each answer names its preview by `previewId`, and the person sees its rows as cards numbered from 1, in the order you sent them.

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

## Then ask

Show the person a short summary and wait for a yes:

- how many items will be added, and as which item type, and how many of them have variants;
- the makers you will create;
- what you left out, and why;
- every question you need answered (a currency, a maker you couldn't match);
- every guess you made (which way round the sizes are, a status you read from a note);
- for photos: how many you matched, the rows that have none, the photos you couldn't place, and every match you made by looking at a picture instead of by its name or folder.

The person may answer from a preview's cards instead, with a message such as "In preview 1a2b3c4d, go ahead with the 10 ticked cards and leave out cards 3 and 9." Card 3 is the third row you sent in the call that answered that `previewId`. It is a yes to that preview's ticked rows and a no to the cards it leaves out, and covers no other preview's rows. It answers none of your questions, so ask them before writing anything.

## After the yes

7. Call `start_import` once for the source, with its name as the person would recognise it, before anything else is written. Every call after it takes the `importId` it returns.
8. `create_makers` with the makers to create. Name each one on its items by the `makerId` it comes back with. A maker marked `notAttempted` ran out of time: send it again before the items that name it.
9. `create_items` with the rows the person agreed to, in calls of at most `rowsPerCall`, each row keeping the `ref` it had in the preview. Each row's images are fetched in the same call, and the photos its `imageIds` name move onto the item.
   - If a call fails, times out or ends with no answer, send the same rows again under the same `importId`. A row already added comes back `alreadyAdded`, and its missing images are tried again. Repeating is safe; a second `start_import` for the same source is not.
   - A row marked `notAttempted` ran out of time: send it in the next call.
10. For an image listed under `imagesNotAdded` that is worth another try, call `add_images` with the item's `itemId` and its URLs or `imageIds`, rather than sending whole rows again. `add_images` also takes a photo the person placed for you after the items went in.
11. Finish with the review link (`reviewUrl`), the rows that weren't added and why, the images that weren't added, the photos you didn't place, which stay in Media for the person to match by hand from that link, and anything else they should fix by hand. If an answer carries a `notice`, pass it on.
