# BilkLore

A trademark checker for the names you are thinking about. Give Claude a name and get a plain answer: **Clear**, **Close**, **Taken**, or **Unchecked** when part of the search could not be done.

BilkLore is made by BrunchLore. The plugin is free. It is a search helper, not legal advice or legal clearance: a trademark lawyer should check a final name before you put money into it.

## Try it

- "Is Sun Biscuit trademarked? I want to use it for a cookie shop."
- "Check these three app names for me: Pocket Fern, Fernlight, Tiny Fern."
- "Give me five names for a candle line, and only show me ones that pass a trademark check."

You can also type `/bilklore:trademark-checker` in Claude Code, followed by the name.

## What it does

1. Lists the versions of your name that matter: joined up, split, plural and sound-alike.
2. Searches them on the official US trademark register, live marks first, pending applications included.
3. Opens the record of each close match for its owner, status and products.
4. Compares the wording and the products together.
5. Looks for businesses already using the name in the app stores and on the web.
6. Reports the group, the closest match with its serial number and link, and the date of the search.

It covers US trademarks. It does not search other countries' registers, logos or sounds, and it does not search patents.

## What it needs

The official register works only in a real browser. Claude can search it in full where it has a browser tool, such as Claude in Chrome or the browser in the Claude desktop app. Elsewhere Claude does the parts it can, marks the name Unchecked, and gives you the exact searches to paste into the official site yourself.

## What it sends, and where

The plugin is a set of written instructions. It does not include any program, hook or server, and it does not collect or store anything. BrunchLore does not receive the names you check.

To run a check, Claude uses the browser and web search tools you have already allowed, and sends the name you asked about to:

- tmsearch.uspto.gov and tsdr.uspto.gov, the US Patent and Trademark Office
- apps.apple.com and play.google.com, the two app stores
- the web search tool that Claude has, and the web address and social sites where it looks the name up

Privacy policy: https://brunchlore.com/privacy/#bilklore

## If something goes wrong

- **The answer says Unchecked.** Claude could not open part of the register. Turn on a browser tool, or paste the searches it gives you into tmsearch.uspto.gov.
- **The register stops answering.** It slows down people who search quickly. Wait a while, then ask Claude to carry on.
- **Claude did not use the checker.** Ask for it by name: "Use the BilkLore trademark checker on this name."

Questions or problems: hello@brunchlore.com
