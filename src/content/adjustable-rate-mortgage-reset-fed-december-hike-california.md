---
title: "A December Fed Hike Looks Likely. Have an Adjustable-Rate Mortgage? Here's What Happens When Your Rate Resets"
seo_title: "Fed Hike and Your ARM: What Happens at Reset"
description: "Markets expect a Fed hike December 9. How ARM resets work, why 2021 ARMs face a big jump, when a hike reaches your rate, and what to do now."
card: "If you took a 5-year ARM in 2021, its index was near zero. Now it's near 4%. Here's how your reset works and what a December hike changes."
topic: Planning
published: 2026-11-29
order: 1
---
**The short answer:** If you have an adjustable-rate mortgage, a Fed hike on December 9 won't change your rate that day. Your new rate is set on your next adjustment date as your index plus your loan's fixed margin, limited by your caps. Most newer ARMs use the 30-day average of SOFR, and Fannie Mae loans look back 45 days, so a December hike would start showing up in resets from roughly late January on. The bigger story for many owners is the climb that's already happened: the 30-day SOFR average was 0.05% in November 2021 and 3.93% on November 27, 2026, so ARMs taken out in 2021 that reset now can face a much higher rate.

*As of November 29, 2026. Figures are from the Federal Reserve, the Federal Reserve Bank of New York via FRED, and Freddie Mac. Your own index, margin and caps are in your note and your servicer's notices.*

## Is the Fed really expected to raise rates on December 9?

Markets think so, but nothing is decided until the Fed announces. The Fed's two-day meeting runs December 8–9, with the press conference at 2:30 p.m. Eastern on the 9th ([Federal Reserve, December 2026 calendar](https://www.federalreserve.gov/newsevents/2026-december.htm)). The target range for the federal funds rate is currently 3.75% to 4.00%, and Reuters reported on November 23 that markets broadly expect a quarter-point increase next month ([Reuters via Kitco, November 23, 2026](https://www.kitco.com/news/off-the-wire/2026-11-23/feds-williams-says-inflation-still-too-high-signals-more-rate-hikes)).

What moved expectations: New York Fed President John Williams said on November 23 that "inflation is simply too high" and that it's "imperative" to bring it back to the Fed's 2% target "in a timely manner and on a sustained basis" ([New York Fed, Teller Window, November 23, 2026](https://tellerwindow.newyorkfed.org/2026/11/23/key-takeaways-from-president-williamss-speech-on-the-economic-outlook-and-monetary-policy-28)). Asked about timing, he told reporters, "I would not exclude, you know, moving at consecutive meetings at all if that was what was needed" (Reuters via Kitco). I covered the October inflation report that started this in [my article on the hot October CPI](/insights/october-cpi-hot-fed-half-point-hike-heloc-mortgage).

## How does an adjustable-rate mortgage actually reset?

When your fixed period ends, the CFPB's formula is simple: "Index + Margin = Your Interest Rate," subject to any rate caps. The index "fluctuates with general market conditions." The margin is the number of percentage points your lender adds, and it's "set in your loan agreement and won't change after closing" ([CFPB, ARM index and margin](https://www.consumerfinance.gov/ask-cfpb/for-an-adjustable-rate-mortgage-arm-what-are-the-index-and-margin-and-how-do-they-work-en-1949/)).

Three caps then limit how far the rate can move ([CFPB, ARM rate caps](https://www.consumerfinance.gov/ask-cfpb/what-are-rate-caps-with-an-adjustable-rate-mortgage-arm-and-how-do-they-work-en-1951/)):

- **Initial adjustment cap:** how much the rate can rise or fall the first time it adjusts. The CFPB says 2% or 5% is common.
- **Subsequent adjustment cap:** the limit for each later adjustment, most commonly 1% or 2%.
- **Lifetime cap:** the total limit over the life of the loan, most commonly 5%. Some loans also have a floor.

The loans Fannie Mae and Freddie Mac buy today are tied to SOFR. Fannie Mae's guide says an ARM "must be tied to the Secured Overnight Financing Rate (SOFR) Index" and uses "a 30-day average of the SOFR index as published by the Federal Reserve Bank of New York," taking "the most recent index figure available 45 days before the interest change date" ([Fannie Mae Selling Guide B2-1.4-02](https://guide-selling.fanniemae.com/sel/b2-1.4-02/adjustable-rate-mortgages-arms)). Freddie Mac's SOFR ARMs come in 3/6, 5/6, 7/6 and 10/6 versions, which means the rate is fixed for 3, 5, 7 or 10 years and then adjusts every six months ([Freddie Mac, SOFR-Indexed ARMs](https://sf.freddiemac.com/working-with-us/origination-underwriting/mortgage-products/sofr-indexed-arms)).

## Why are 2021 ARMs getting hit the hardest?

Because the index started from almost nothing. When people took out 5-year ARMs in late 2021, the 30-day SOFR average was 0.05%. It's 3.93% now.

```chart
{"type": "bars", "title": "30-day average SOFR, late November each year", "format": "pct",
 "categories": ["Nov 26, 2021", "Nov 27, 2023", "Nov 26, 2024", "Nov 26, 2025", "Nov 27, 2026"],
 "series": [{"name": "30-day average SOFR", "values": [0.05, 5.33, 4.69, 4.02, 3.93]}],
 "caption": "The index most newer ARMs use. Your rate at reset is this index (as of your lookback date) plus your loan's margin, limited by your caps. 2022 is not shown.",
 "source": "Federal Reserve Bank of New York, 30-Day Average SOFR (SOFR30DAYAVG), via FRED"}
```

Here's a **hypothetical** to show the math. Say your loan's margin is 2.75 percentage points (Freddie Mac says margins on its SOFR ARMs run between 1 and 3 points). With the index at 3.93%, the "fully indexed" rate would be 6.68%. If your current fixed-period rate is lower than that, your rate goes up at reset, as far as your initial cap allows. If it's higher, it can actually go down. Your numbers will be different, so use your own note.

The good news, compared with a year or two ago: the index is lower than it was in 2023 (5.33%) and 2024 (4.69%). A quarter-point Fed hike would push it back up, but not to those levels on its own.

## When would a December hike actually reach my rate?

Not on December 9, and not all at once. A Fed hike lifts overnight rates almost right away. Your ARM index is a 30-day *average*, so it climbs over the following month as the higher days replace the older ones. Then Fannie Mae's 45-day lookback means the figure used for your adjustment is from about six weeks before your change date.

```chart
{"type": "matrix", "title": "Which loans a December 9 hike affects, and when",
 "columns": ["Changes on December 9?", "When you'd see it"],
 "rows": [
  {"label": "SOFR ARM in its fixed period", "cells": ["no:your rate is fixed until the reset date", "=At your first adjustment, using the index 45 days before"]},
  {"label": "SOFR ARM already adjusting every 6 months", "cells": ["no:not until your next change date", "=Gradually, as the 30-day average catches up"]},
  {"label": "HELOC tied to prime", "cells": ["indirectly, through bank prime rate", "=Usually your next billing cycle after prime moves"]},
  {"label": "Fixed-rate mortgage you already have", "cells": ["no:your rate is fixed for the life of the loan", "=Never, though escrow can change"]},
  {"label": "New fixed-rate mortgage you're shopping for", "cells": ["indirectly, through bond yields", "=Whenever markets move, often before the Fed acts"]}
 ],
 "caption": "General guidance. Older ARMs, jumbo and portfolio loans can use different indexes and lookbacks. Check your note.",
 "source": "Fannie Mae Selling Guide B2-1.4-02; CFPB; Federal Reserve H.15"}
```

For HELOCs, the effect is quicker: bank prime was 7.00% on November 26 ([Federal Reserve H.15](https://www.federalreserve.gov/releases/h15/)), and banks usually move prime when the Fed moves its target. My [HELOC vs. cash-out refinance guide](/insights/heloc-vs-cash-out-refinance) covers that side.

## How much warning will I get before my payment changes?

Federal rules require two kinds of notices from your servicer under Regulation Z ([12 CFR 1026.20](https://www.consumerfinance.gov/rules-policy/regulations/1026/20/)):

- **Before your first adjustment:** a separate notice at least 210, but no more than 240, days before the first payment at the new rate is due. It includes an estimate of your new rate and payment, how the rate is figured, your caps, and alternatives such as refinancing, selling or a modification, plus how to reach housing counselors.
- **Before each adjustment that changes your payment:** a notice at least 60, but no more than 120, days before the first new payment is due, with a table of your current and new rate and payment.

If your fixed period ends in the first half of 2027, you may already have that first notice in your mail or your servicer's online portal. Pull it out. It tells you your margin, your caps and the estimate your servicer is working from.

## What should I do before my ARM resets?

```chart
{"type": "steps", "title": "An ARM reset checklist",
 "steps": [
  {"when": "This week", "title": "Find your numbers", "items": ["Locate your note and any reset notice", "Write down your index, margin, caps and first change date"]},
  {"when": "Before December 9", "title": "Do the math both ways", "items": ["Fully indexed rate = today's index + your margin", "Add a quarter point to the index to see the effect of a hike"]},
  {"when": "60 to 90 days before the change", "title": "Compare your options", "items": ["Ride the adjustment, refinance to a fixed rate, or a new ARM", "Ask your servicer about a recast if you're paying down principal"]},
  {"when": "If the payment looks tight", "title": "Call early", "items": ["Call your servicer before you miss a payment", "A HUD-approved housing counselor is free"]}
 ],
 "caption": "General planning steps, not advice for a specific loan.",
 "source": "CFPB; 12 CFR 1026.20"}
```

A few things worth knowing as you compare:

- **Refinancing isn't automatically the answer.** Freddie Mac's national average for a 30-year fixed was 7.21% on November 25, 2026, down from 7.28% a week earlier but up from 6.23% a year ago ([Freddie Mac PMMS](https://www.freddiemac.com/pmms)). For some 2021 ARM borrowers, the adjusted rate may land near or even below today's fixed rates. Run the comparison before assuming a fixed rate is cheaper. If you're weighing points on a new loan, see [my article on discount points](/insights/discount-points-worth-it-california-2026).
- **Caps cut both ways.** A subsequent cap that protects you from big jumps also limits how fast your rate can fall if the Fed reverses course later.
- **Your plans matter more than the forecast.** If you're likely to sell in the next couple of years, a temporary higher rate may cost less than refinancing.
- **If you're struggling,** don't wait. My article on [your options if you're behind on your mortgage](/insights/behind-on-mortgage-california-options-foreclosure-rights) covers California protections.

## Derek's take

A lot of California homeowners took 5- and 7-year ARMs a few years ago because they made a big price feel more doable, and that was a reasonable choice. What I want you to avoid is being surprised. The reset isn't a mystery: it's your index plus your margin, inside your caps, and your servicer has to tell you the estimate months ahead. A December hike would nudge that index up a bit, but for a 2021 loan the bigger change already happened when SOFR went from near zero to almost 4%. Sometimes riding the adjustment is the smart move, sometimes a refinance is, and sometimes it depends on when you plan to sell. If your notice just arrived or your fixed period ends next year, send it my way and we'll work through it together. [Book a call with me](https://calendar.app.google/wgMMsLqjjajM1JGF9): thirty minutes, no credit pull, no obligation.

## FAQ

**Will my ARM rate go up the day the Fed raises rates?** No. Your rate changes only on your scheduled adjustment date. Most newer ARMs use a 30-day average of SOFR, and Fannie Mae loans use the index value from 45 days before the change date, so a Fed hike reaches ARM rates gradually.

**How is my new ARM rate calculated?** Your new rate is your index plus your margin, which is fixed in your loan agreement. The result is limited by your initial, subsequent and lifetime caps. You can find all of these in your note and in your servicer's adjustment notices.

**How far ahead will my servicer tell me about a rate change?** Under Regulation Z, your servicer must send a notice at least 210 but no more than 240 days before the first payment at the new rate after your first adjustment, and a notice at least 60 but no more than 120 days before each later payment change.

**Why did my 2021 ARM's index go up so much?** The 30-day average SOFR was 0.05% in late November 2021 and 3.93% on November 27, 2026, according to the New York Fed's data on FRED. ARMs that started when the index was near zero are resetting into a much higher index.

**Should I refinance my ARM into a fixed rate before it resets?** It depends on your margin, your caps, how long you plan to keep the home and what fixed rates look like when you'd refinance. Compare your expected adjusted rate with today's fixed-rate options before deciding.

*This article is general education, not financial advice, and not an offer of credit. Examples are hypothetical. Rate averages are national survey figures, not rate quotes. Your loan documents control.*

## Sources

- [Federal Reserve, December 2026 calendar](https://www.federalreserve.gov/newsevents/2026-december.htm)
- [Federal Reserve, H.15 Selected Interest Rates (November 27, 2026)](https://www.federalreserve.gov/releases/h15/)
- [Federal Reserve Bank of New York, Teller Window, "Key Takeaways from President Williams's Speech on the Economic Outlook and Monetary Policy" (November 23, 2026)](https://tellerwindow.newyorkfed.org/2026/11/23/key-takeaways-from-president-williamss-speech-on-the-economic-outlook-and-monetary-policy-28)
- [Reuters via Kitco, "Fed's Williams says inflation still too high, signals more rate hikes possible" (November 23, 2026)](https://www.kitco.com/news/off-the-wire/2026-11-23/feds-williams-says-inflation-still-too-high-signals-more-rate-hikes)
- [FRED (Federal Reserve Bank of St. Louis), 30-Day Average SOFR (SOFR30DAYAVG), from the Federal Reserve Bank of New York](https://fred.stlouisfed.org/series/SOFR30DAYAVG)
- [Freddie Mac, Primary Mortgage Market Survey (November 25, 2026)](https://www.freddiemac.com/pmms)
- [Fannie Mae Selling Guide, B2-1.4-02, Adjustable-Rate Mortgages (ARMs)](https://guide-selling.fanniemae.com/sel/b2-1.4-02/adjustable-rate-mortgages-arms)
- [Freddie Mac, SOFR-Indexed ARMs](https://sf.freddiemac.com/working-with-us/origination-underwriting/mortgage-products/sofr-indexed-arms)
- [CFPB, For an adjustable-rate mortgage, what are the index and margin, and how do they work?](https://www.consumerfinance.gov/ask-cfpb/for-an-adjustable-rate-mortgage-arm-what-are-the-index-and-margin-and-how-do-they-work-en-1949/)
- [CFPB, What are rate caps with an adjustable-rate mortgage, and how do they work?](https://www.consumerfinance.gov/ask-cfpb/what-are-rate-caps-with-an-adjustable-rate-mortgage-arm-and-how-do-they-work-en-1951/)
- [CFPB, Regulation Z, 12 CFR 1026.20, Disclosure requirements regarding post-consummation events](https://www.consumerfinance.gov/rules-policy/regulations/1026/20/)
- [CFPB, Consumer Handbook on Adjustable-Rate Mortgages](https://files.consumerfinance.gov/f/201401_cfpb_booklet_charm.pdf)
