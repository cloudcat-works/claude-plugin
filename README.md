# CloudCat for Claude and ChatGPT

The plugin for [CloudCat](https://cloudcat.works), the catalogue for people who make, collect and sell, in Claude and in ChatGPT. Ask your assistant about your catalogue, such as what something is priced at. Or give it a spreadsheet, a document, a web page or a store export, or name a store connected to CloudCat, such as Shopify, and it adds what it finds to your CloudCat catalogue as items, with their makers and images.

## How to use it

Install the plugin, then connect it to CloudCat when your assistant asks: you sign in to CloudCat and pick the workspace it may use. You start in Full access, where it answers questions and makes the changes you ask for. Ask, for example:

- "What are my available items priced at in euros?"
- "Which of my items have no price yet?"
- "What did I sell last quarter, by month?"
- "Who bought from me this year, and how do I reach them?"
- "Mark Evening light as reserved, with a note that it's for the Hartmanns."
- "Put Evening light at 1,400 euros and rewrite its description from these notes."
- "Sort the descriptions of my last import into fields, such as the edition and the size."
- "Evening light sold yesterday for 1,300 euros. Record the sale, and 120 euros for its framing."
- "Start a consignment with Gallery North and send Morning fog out on it."
- "Add Mara Hartmann as a contact, and a collection called Autumn show with these three in it."

To add, switch to importing in CloudCat, under Account › Claude & ChatGPT, and start a new chat. The mode is yours, the same for Claude and ChatGPT in every workspace. Then ask, for example:

- "Add the items in this spreadsheet to my CloudCat catalogue."
- "Add what's on this page to my CloudCat catalogue, with the images."
- "Import my Shopify products into CloudCat. Sort each description into the right fields, and show me a preview first."

Your assistant reads the source, checks every row with CloudCat first, and shows you what it would add, with its questions and guesses. Nothing is written until you say yes. Everything it adds goes into one import, which you can review in CloudCat and undo as a whole.

It does one or the other, never both at once. In Full access it changes what you ask it to, such as a description, a status or a price, and records sales, costs, consignments and contacts. A change shows wherever that item is published. It never removes anything from your catalogue.

## What it sends

It holds no data itself and talks only to CloudCat, at `https://cloudcat.works/mcp`. Your assistant sends CloudCat the rows it means to add and the addresses of their images, which CloudCat fetches. In Full access, it receives what you can see in CloudCat, such as your list prices, sales and contacts, and sends the changes you ask for. While importing, it receives a description of your catalogue: its item types and fields, makers, collections, tags, locations and listing currencies, with no prices, sales or contacts. From a connected store it receives each product's words, such as its title, description and tags, and never its price or its stock, which CloudCat takes from the store itself. What is added is kept as anything you add by hand is.

## About this repository

This repository is a copy, published from CloudCat's own: changes made here are not kept. Questions go to hello@cloudcat.works.
