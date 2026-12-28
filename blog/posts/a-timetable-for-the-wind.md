---
title: "A timetable for the wind"
description: "A west London train knows when it will next need power. AI compute beside a Scottish wind farm doesn't, so ask first how long each job can wait."
date: 2026-12-28
updated: 2026-12-28
slug: a-timetable-for-the-wind
tags: [ai-compute, curtailment, flexibility, energy-storage, scotland]
linkedin_url: https://www.linkedin.com/posts/energystorage-aiinfrastructure-datacentres-share-7543263450844651520-r5v3/
image: /blog/img/a-timetable-for-the-wind.jpg
image_alt: "A station clock with no numerals beside a wet single-track railway across a Scottish moor at dusk; on the right, three white containers inside a fence, one with a lamp lit, and wind turbines on the hills behind"
image_caption: Illustration
---

Fiona’s favourite battery story of Christmas week is a train.

It’s a converted District line unit that’s been carrying passengers between West Ealing and Greenford since January [[1]](https://www.railtechnologymagazine.com/articles/gwr-launches-uks-first-battery-only-passenger-train-after-breakthrough-fast-charge-trial). Between trips it charges for about three and a half minutes at a reported 700 kW. The grid connection is a modest 63 amps, three-phase [[2]](https://www.railengineer.co.uk/batteries-included-2/), roughly what two houses could draw through their main fuses. A bank of batteries beside the platform makes up the sixteenfold difference, recharging slowly while the train is away.

“So put one beside a Scottish wind farm and run a data centre off it. Same trick.”

Much the same equipment, certainly. In west London the supply trickles and the customer gulps. On the wrong side of a Scottish grid constraint, it’s the supply that gulps. For a while there’s more wind power than the wires can carry, then there’s nothing going spare.

And the train has a timetable. The wind doesn’t publish one.

A recent Uppsala University thesis gives us some idea of how long the wait can be [[3]](https://uu.diva-portal.org/smash/get/diva2:2122249/FULLTEXT01.pdf). The author went through 2025 half-hour by half-hour, looking for stretches when no Scottish wind farm was being paid to turn down. The average gap lasted 17 hours. The longest, in August, ran to nine and a half days. Gaps of four hours or less accounted for just 3% of the total gap time.

That August gap needn’t have meant nine and a half days of flat calm. The turbines may well have been selling their output in the usual way, leaving anyone who wanted the electricity to pay the market price. And the gaps at any one wind farm will be at least as long as those for Scotland as a whole.

Give the servers an eight-hour battery and make the generous assumption that it’s fully charged at the start of every gap. By my arithmetic, it would keep them running flat out for less than half of all those hours.

“Then the battery’s too small.”

Well, to see us through August we’d have needed nearly thirty times as much storage.

I’d give the battery a different job. Six to eight hours buys you time to finish a batch of work, save your place in a longer calculation or hand live queries over to another site. With luck, the wind will have picked up again in the meantime. If it hasn’t, the work waits, or the site buys ordinary grid power and says so.

“Customers hate waiting.”

Many do, and they should rent a conventional data centre. Others have work that can quite happily sit until Thursday if the price is right.

For those customers I’d put a few megawatts of computing capacity in containers beside the wind farm and agree with each of them how much delay they’ll tolerate. The software would use the wind forecast to draw up the timetable the weather won’t provide.

The railway knew its timetable before it needed a battery. Beside a wind farm, I’d want to know how long each job could wait before deciding how many hours of storage to buy.

## Sources

1. Rail Technology Magazine, “GWR launches UK’s first battery-only passenger train after breakthrough fast-charge trial”: unit 230001 on the West Ealing to Greenford line, initially in passenger service on Saturdays. <https://www.railtechnologymagazine.com/articles/gwr-launches-uks-first-battery-only-passenger-train-after-breakthrough-fast-charge-trial>
2. Rail Engineer, “Batteries included”, 27 August 2025: a 400 V three-phase 63 A grid connection trickle-charges a 430 kWh battery bank, which charged the train in 3.5 minutes at 700 kW during the trial. <https://www.railengineer.co.uk/batteries-included-2/>
3. Tomasz Grzegorz Kucharski, “Can Data Centres Absorb Scotland’s Curtailed Wind Power? A Transmission-Constrained Siting Analysis”, master’s thesis, Uppsala University, Campus Gotland, November 2026: half-hourly paid curtailment in the Balancing Mechanism in 2025; curtailment somewhere in Scotland in 59.2% of half-hours, with 208 gaps in between. <https://uu.diva-portal.org/smash/get/diva2:2122249/FULLTEXT01.pdf>

The sixteenfold figure compares 700 kW with about 44 kW, the most a 400 V three-phase supply delivers at 63 amps.
