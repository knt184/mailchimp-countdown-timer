# Mailchimp countdown timer free: does Mailchimp have one built in? How to add one in 3 steps (and what 10,000 free views a month gets you)

Mailchimp has no built-in countdown feature in either the new builder or the legacy builder. The free way to add one is to build a timer with a third-party image service and paste its embed HTML into a Code content block, because Mailchimp strips JavaScript from pasted code but happily loads images that tick down to a real deadline.

This guide covers how image-based timers work, the exact paste-in steps, what actually shows up in Gmail, Apple Mail, and Outlook, and where each free plan runs out.

> **Quick pick:** Sendtric's free plan gives you 10,000 timer views a month, no watermark unless you pass that limit, and a standard fixed-deadline timer with your own colors, time zone, and language. That covers most one-off sale or launch emails. 👉 [Open Sendtric's free countdown timer builder](https://sendtric.com/email-countdown-timer?via=794S6q) and you can have code to paste in a couple of minutes.

## Sendtric plans at a glance

Sendtric is an email timer and widget platform that has been in the countdown business for over a decade, and its timer works in Mailchimp because it renders as a standard image tag. Here is its current lineup, per the official pricing page:

| Plan | Price | Monthly views | What it adds beyond the free plan | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | 10,000 | Baseline: standard fixed-deadline timer, background/label/digit colors, time zone, language, links. 1 default font. No watermark unless you exceed 10,000 views/month. | [Start free](https://sendtric.com/pricing?via=794S6q) |
| Micro | $8.25/month, billed annually | 150,000 (1.8M/year) | 900+ fonts, timer templates, custom and hidden labels, background images, unique-user timers, start-on-open (perpetual evergreen) timers, hide timer on expiry, hide timer for Apple Mail | [See Micro](https://sendtric.com/pricing?via=794S6q) |
| Standard | $35/month | 1,000,000 (12M/year) | Motion and vertical timer styles, expiration image, custom expired-timer message, transparent backgrounds, count-up timers | [See Standard](https://sendtric.com/pricing?via=794S6q) |
| Power | $62.50/month | 5,000,000 (60M/year) | Start-on-email-send (dynamic evergreen) timers, dynamic custom-event timers, Apple Mail fallback image/GIF | [See Power](https://sendtric.com/pricing?via=794S6q) |
| Enterprise | Contact sales, annual only | Up to unlimited | Full analytics history, team features, API support | [Contact sales](https://sendtric.com/pricing?via=794S6q) |

Prices are listed as shown on Sendtric's pricing page with annual billing figures where stated; confirm the current number at checkout before you pay. The paid entry point is Micro at $8.25/month, and the one upgrade most Mailchimp users eventually want is evergreen timing for automations, which starts right there.

## Why the timer has to be an image

Email can't run JavaScript. Mailchimp removes any script it detects from Code blocks, and email clients block it anyway, so nothing inside the email itself can count down. External stylesheets don't work either, which is why every embed snippet you'll see styles the timer inline.

The workaround is that the "timer" is really an image served by the provider's server. When a recipient opens the email, their client requests the image, and the server calculates the real remaining time at that exact moment, then renders it. The animation ticks down to the true remaining time and stops; it never loops. Open the same email tomorrow and the same image address serves a smaller number, or your expired message once the deadline has passed. Because the deadline is one fixed moment in time, recipients in different time zones all see the correct time left until that moment.

This is also why the most common beginner mistake breaks everything: **downloading the timer GIF and uploading it to Mailchimp's Content Studio freezes the countdown** at whatever moment you made the file. The uploaded image is just pixels; the server never gets a request, so it never recalculates. Always use the embed URL or full HTML snippet, never a downloaded file.

## Add the timer to Mailchimp in three steps

1. **Build the timer.** Set the deadline, time zone, colors, and language. Double-check the time zone before anything else: some generators default to Europe/London, and a sale ending at 23:59 in London is not 23:59 in every subscriber's inbox. If you clone, reschedule, or re-send the campaign later, recheck the deadline and zone again.
2. **Paste into a Code content block.** Both the new builder and the legacy builder have a Code block; drag it in and paste the complete HTML snippet. Three rules here: paste the full snippet, not just the image URL; don't edit the HTML in Word or another word processor first, since Mailchimp warns that extra formatting code distorts the block; and don't paste into a hand-edited template's source code, where the timer can end up outside the table holding your layout together.
3. **Finish and test-send.** Put the deadline in ordinary text next to the timer (for example, "Sale ends Friday, 8 pm CET") so readers with images blocked still get the message. Add alt text and wrap the timer in a link to your offer. Mailchimp's built-in preview shows your template, not the inbox, so send a real test to Gmail, Apple Mail, and Outlook before the campaign goes out.

One merge tag warning worth reading twice, because it fails silently. Mailchimp merge tags like `*|FNAME|*` are substituted after your code leaves the editor. Free generator URLs are signed across every query parameter, so if you put a merge tag inside the signed image URL, the substituted value no longer matches the signature. Verification fails, every recipient gets a transparent image, and there's no error anywhere: the campaign reports look fine while the inbox is wrong, and delivered mail can't be recalled. Keep merge tags in the link's `href` and the alt text, which are not part of the signed URL.

## What your countdown actually shows in Gmail, Apple Mail, and Outlook

None of the big clients break the timer, but all three can show a number that is correct yet slightly stale:

- **Apple Mail** may fetch images when the email is delivered rather than when a person opens it (Mail Privacy Protection pre-fetching). The timer then shows the remaining time as of delivery. With a fixed deadline this is still arithmetically correct, just possibly a few hours early. This is exactly why some timer providers, ClimbConquer among them, refuse to offer "from the moment you open" timers at all.
- **Gmail** loads images through its own proxy, so reopening an email can show a short-cached copy with slightly older numbers. The next fresh fetch catches up.
- **Outlook 2007, 2010, and 2013** don't play GIF animation and show only the first frame. A well-built timer makes that first frame a complete, correct still. Newer Outlook versions and Outlook.com animate normally.

The practical takeaway: expect "right number, maybe not the newest number" in a minority of opens, and always judge the final result from test emails in real clients, never the Mailchimp preview.

## Code block or Image block?

Sources disagree here, so you get both sides. Timerbeam's tutorial recommends Mailchimp's Image content block pointed at the embed URL (never an uploaded file), and EmailTimer's confirms the Image block route works, with the tradeoff that you lose the snippet's built-in link wrapper and alt text. InboxTimer, on the other hand, warns against the Image block: some vendors report that Mailchimp fetches and caches the picture through that block rather than requesting it fresh each time, which would freeze the countdown, while the Code block avoids this because Mailchimp treats it as HTML you supply, not an image asset it manages.

The Code block is the one path every source endorses, so use it. If you try the Image block route anyway, send a test and confirm the timer is still ticking before you commit a send to it.

## What Sendtric's free plan covers, and where it runs out

Free gets you the standard timer for a fixed deadline, your choice of colors, time zone, and language, links on the timer, and 10,000 views a month without a watermark. For a campaign blast to a small or mid-size list with one shared sale end time, that's genuinely enough, and there's no rate limit or CDN restriction on the free tier.

You'll hit the ceiling in two directions. Volume: 10,000 image requests a month sounds like a lot, but remember every open requests the image, and prefetching clients add requests too; once you pass 10,000 in a month, a watermark appears. Features: the free plan has one default font, no templates, no custom labels or background images, and no evergreen timing of any kind.

That last gap matters if you run automations. A "48 hours from your first open" or "24 hours after signup" countdown needs per-recipient deadlines, and Sendtric's start-on-open evergreen timers arrive at Micro, $8.25/month billed annually. Custom expired messages and expiration images arrive at Standard; start-on-send timers and an Apple Mail fallback image arrive at Power at $62.50/month. If your audience is Apple Mail heavy and you want a fallback for pre-fetched requests, know upfront that it's a Power-tier feature, not free. 👉 [Compare the full feature grid on Sendtric's pricing page](https://sendtric.com/pricing?via=794S6q) before deciding which tier your sends actually need.

## Free countdown timers compared

If you just want free and don't care which tool, here's how the current free tiers differ:

| Tool | Free tier | Account needed? | Notes |
| --- | --- | --- | --- |
| Sendtric | 10,000 views/month, watermark only past that | No | 900+ fonts and evergreen start at $8.25/month (Micro) |
| EmailTimer.app | 500 opens without an account; 1,000 once claimed by sign-in; free account: 5,000 image opens/month, no watermark | Not to start | Per-recipient personalized timers are paid only |
| ClimbConquer | Unlimited views, free credit removal via email-verified link | No | Fixed deadlines only; defaults to Europe/London time zone |
| Timerbeam | Saved timers plus unlimited one-off timers, no credit card | Not stated | Evergreen timers from Pro plan |
| InboxTimer | Unlimited timers, no watermark, no credit card | Yes | Evergreen/rolling deadlines supported; embed uses no JavaScript |
| CleverTimer | Fully free, no account | Email activation code required | Fixed deadlines; optional Apple Mail fallback choices |

The differences that actually affect a decision: EmailTimer.app's free tier is measured in opens and runs out fastest; ClimbConquer and InboxTimer give unlimited views but neither offers per-recipient countdowns on free, and ClimbConquer's default London time zone is a real trap if you forget to change it; CleverTimer costs nothing but wants email activation for each timer.

## FAQ

**Does Mailchimp have a built-in countdown timer?** No. Neither the new builder nor the legacy builder offers a countdown block. The supported path is pasting third-party embed HTML into a Code content block.

**Can I change the deadline after the email is already sent?** Yes, if your timer lives on a saved URL rather than a one-off code: providers like Timerbeam and InboxTimer let you edit a saved timer's deadline or expired message and every delivered copy picks up the change on its next open. A one-off generator link generally can't be changed.

**Is the countdown accurate for recipients in different time zones?** Yes. The deadline is a single fixed moment, and each request renders the real time left until that moment, so everyone sees the same remaining time.

**Why does my timer look wrong in Outlook?** Outlook 2007 through 2013 show only the first frame of an animated GIF. A properly built timer puts a complete, correct still in that frame, so you see the right time as of the image fetch, just frozen. Newer Outlook versions and Outlook.com play the animation.

**Can I put a merge tag in the timer image URL?** Not in the signed part of a free generator's URL, as explained above; the substitution happens after signing and silently breaks the image. Merge tags belong in the link and alt text, or in templates that support post-signature fields.

## Which one should you pick

The rule that covers most readers: running campaign emails with one shared deadline and a list under roughly 10,000 opens a month? Sendtric's free plan does the job, no watermark, no card. Running automations where each subscriber needs their own countdown, like abandoned-cart or welcome sequences? Micro at $8.25/month billed annually unlocks start-on-open evergreen timers. Need a custom expired message or a fallback image for Apple Mail pre-fetches? That's Standard and Power territory respectively.

Before you check out, confirm two things: your time zone setting on the timer, and the current price on the checkout page, since listed prices can change. 👉 [Start with Sendtric's free plan here](https://sendtric.com/pricing?via=794S6q) and upgrade only when your sends actually outgrow it.
