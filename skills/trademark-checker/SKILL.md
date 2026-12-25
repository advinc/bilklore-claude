---
name: trademark-checker
description: Check a name against US trademarks. Use when the user asks if a name, brand, tagline or product name is trademarked, registered, pending, taken or safe to use, or asks for name ideas that pass a trademark check.
---

# BilkLore trademark checker

Check each name the user gives you and report what you found. If the user asked for name ideas that pass a trademark check, run this on each idea first and show only the CLEAR ones.

If the user has not said what the name is for, assume apps, printed goods, clothing and online services, say so, and carry on.

Trademark is not patent. Trademarks protect names and logos. Patents protect inventions, and are searched at ppubs.uspto.gov or patents.google.com. If the question is about an invention, say so and point there.

## 1. List every version

For a name like "Sun Biscuit":

- One word and two words (SunBiscuit, Sun Biscuit)
- Each main word alone
- Plurals
- Sound-alike and alternate spellings (c/k/q, s/z, f/ph, i/y, doubled or dropped letters)
- Any well-known phrase, title or brand it plays on

## 2. Search the US register

Use https://tmsearch.uspto.gov/search/search-information (free, official). It needs a real browser, because a plain page fetch comes back empty. Use a browser tool the user has turned on.

Change the drop-down from "Wordmark" to "Field tag and Search builder". The Wordmark box matches ANY of the words, even inside quotation marks, so a two-word name returns thousands of unrelated results.

Queries to run, with straight quotation marks:

| Purpose | Query |
|---|---|
| Exact phrase, live | `CM:"sun biscuit" AND LD:true` |
| Joined up | `CM:sunbiscuit` |
| Both words, any order | `CM:(sun* AND biscuit*) AND LD:true` |
| Sound-alikes | `CM:/.*s[uo]n+ ?bis[ckq]+[ui]+t.*/ AND LD:true` |
| One main word, related class | `CM:biscuit* AND LD:true AND IC:030` |
| Dead marks, for context | the same query with `LD:false` |

- `CM` covers the wording plus sound-alikes and translations the office recorded, so some hits look different from what you typed. Read them anyway.
- `LD:true` is live, and includes pending applications as well as registrations. Pending ones count.
- `IC` is the class. Swap in each class that fits the product.
- `*` and `?` do not work inside quotation marks. Regular expressions go between slashes.
- A single match opens straight on its record, and zero matches shows a "not found" message. Treat neither as an error. If the page looks blank or half loaded, run the query again before believing it.
- Search one query at a time, at a person's pace. The site refuses fast searching (error 403). If that happens, stop, and mark what is left UNCHECKED.
- For a common word with hundreds of hits, narrow by class and read the closest ones. Say how many you read.

## 3. Open every close match

Go to `https://tsdr.uspto.gov/statusview/sn` followed by the serial number, for example https://tsdr.uspto.gov/statusview/sn97917223. This page often works with a plain page fetch too.

Note the exact wording, owner, live or dead, filing date, status, and the goods and services. Text in [single brackets] was deleted from the goods, so do not count it.

If the status says published for opposition, give the publication date and the date 30 days later. Objections, or a request for more time, are due by then.

## 4. Compare two things together

a. Does it look, sound or mean about the same?
b. Does it cover related products?

Useful classes: 9 apps and downloads, 16 books and stickers, 21 mugs, 25 clothing, 41 education and entertainment, 42 online software. Add others that fit the product.

The same word on unrelated goods is a lower risk. A famous brand or a celebrity's name is a high risk on anything.

## 5. Search outside the register

A business can have rights in a name it uses without registering it. Check:

- App Store: `https://apps.apple.com/us/iphone/search?term=` plus the name
- Google Play: `https://play.google.com/store/search?c=apps&q=` plus the name
- Web search, with the name in quotation marks
- The .com domain, and social handles that turn up in the web search

Both stores fill the page with loosely related apps. Look for the same or similar name, not for any result at all.

## 6. Sort into one group

- **CLEAR**: nothing the same or close on related products.
- **CLOSE**: similar wording, or the same word on other products.
- **TAKEN**: same or nearly the same name on related products.
- **UNCHECKED**: the register, or another step that matters, could not be searched, and what you did find does not already make it CLOSE or TAKEN.

When in doubt between two groups, pick the more cautious one.

## 7. Report

Lead with the group. For each name give:

- Name and group
- Closest match: wording, owner, live or dead, what it covers
- Its serial number, linked to its tsdr.uspto.gov page
- What was found outside the register
- Which steps could not be done, if any
- The date you searched

Then say plainly: this is a register search, not legal advice or legal clearance. A trademark lawyer should check the final name before money goes into it. New applications appear daily, so check again right before launch.

Report only what you saw today. Never fill in a serial number, owner or status from memory. If you recognize a famous brand but could not open its record, say that it comes from general knowledge.

## If you cannot open the register

Do the steps you can (web search, stores, and tsdr.uspto.gov pages for serial numbers you find). Never call the name CLEAR. Give the user https://tmsearch.uspto.gov and the exact queries from step 2, filled in with their name, to paste in after choosing "Field tag and Search builder". Offer to read the results if they paste them back or send a screenshot.
