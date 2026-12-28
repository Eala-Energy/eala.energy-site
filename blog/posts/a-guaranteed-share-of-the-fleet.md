---
title: "A guaranteed share of the fleet"
description: "Uniper bought 96 MW of flexibility without naming a battery. Could small AI compute sites beside Scottish wind farms be sold the same way?"
date: 2026-12-17
updated: 2026-12-17
slug: a-guaranteed-share-of-the-fleet
tags: [ai-compute, flexibility, curtailment, financing, scotland]
linkedin_url: https://www.linkedin.com/posts/aiinfrastructure-energystorage-bess-share-7539078384610623490-j5Gz/
image: /blog/img/a-guaranteed-share-of-the-fleet.jpg
image_alt: "Several small fenced groups of containerised modules on a Scottish coastal moor at dusk, joined by thin glowing lines; all are lit except one dark site, with wind turbines on the hills behind and the sea to the right"
image_caption: Illustration
---

Ewan had one question about Friday’s deal between Flower and Uniper. “Which batteries did Uniper actually buy?”

None in particular. Uniper has contracted 96 MW of battery flexibility in Germany for seven years from April 2028. The agreement leaves Flower free to draw on its German portfolio [[1]](https://via.tt.se/pressmeddelande/4681449/flower-and-uniper-sign-7-year-battery-flexibility-agreement-in-germany?publisherId=3237122&lang=en), most of which is still to be built, with projects ranging from 500 MW [[2]](https://assetphysics.com/flower-international-500-mw-flower-unveils-plans-for-one-of-europes-largest-battery-storage-projects) down to 6 MW [[3]](https://via.tt.se/pressmeddelande/4470612/112-mw-across-germany-flower-acquires-seven-ready-to-build-bess-projects?publisherId=3237122&lang=en).

“So the buyer never needs to know which site is down.”

That’s particularly useful to the smaller sites. Take a 5 MW battery that’s available 90% of the time. On its own, it can’t promise a customer any capacity for 99% of the hours in a year. Put twenty such batteries together and, provided their faults are independent, you can comfortably promise 70 MW out of the 100 MW installed. Each battery is just as liable to break down as it ever was.

The difficulty with batteries is geography. Germany and Britain each trade electricity in a single price zone, so for contractual purposes you can treat the whole country as one place [[4]](https://www.cleanenergywire.org/news/germany-continues-reject-power-price-zone-split-vows-fix-grid-bottlenecks) [[5]](https://www.gov.uk/government/publications/review-of-electricity-market-arrangements-rema-summer-update-2025/review-of-electricity-market-arrangements-rema-summer-update-2025-accessible-webpage). The grid is less accommodating. A megawatt in Caithness is no substitute for one in Kent when the lines between them are full.

“I take it you have something that is.”

Compute. An inference request can travel by fibre to wherever there’s power to answer it. In a trial published this summer, Emerald AI and its partners diverted a tenth of live inference traffic from a data centre in Virginia to one in Illinois during a winter peak. In the run they documented, the wait for the first token in Virginia went up by about 30 milliseconds. [[6]](https://arxiv.org/abs/2606.25098)

Imagine twenty small compute sites alongside wind farms whose output is regularly curtailed, all selling under one contract. The usual objection is that a site of 3 to 10 MW is too small to interest a serious customer. It may well be, if the customer has to take a particular site. I’d be interested to see what they’d pay for a guaranteed share of the fleet.

“Until the wind drops on all twenty.”

Quite. The average correlation between the outputs of British offshore wind farms is about 67%, rising to as much as 90% within a 100 km square [[7]](https://thundersaidenergy.com/downloads/inter-correlations-between-offshore-wind-farms/). On a still day, twenty sites in the Highlands are likely to behave much more like one. My 70 MW allowed for breakdowns, not the weather.

There’s a further limit on how readily you can move the work around. An inference request can only go to a site that already has the right model loaded.

Six to eight hours of battery storage on site would cover a short lull or buy time to load the models elsewhere and hand over in good order. For a still week, you’d need sites with different weather, a willingness to buy grid power at the going rate or a carefully worded exclusion in the contract.

If I were lending to a distributed compute operator, I’d want to know how many megawatts they’d still be prepared to guarantee with their largest region becalmed. I’d expect the figure to be well below the advertised capacity, and it’s the one I’d lend against.

## Sources

1. Flower, “Flower and Uniper Sign 7-Year Battery Flexibility Agreement in Germany”, 11 December 2026: seven-year virtual capacity offtake for 96 MW from 1 April 2028; based on a portfolio of Flower’s battery projects in Germany and not tied to individual physical installations. <https://via.tt.se/pressmeddelande/4681449/flower-and-uniper-sign-7-year-battery-flexibility-agreement-in-germany?publisherId=3237122&lang=en>
2. Flower, “500 MW: Flower unveils plans for one of Europe’s largest battery storage projects”, November 2026: the 500 MW / 2,000 MWh Ragow project in Brandenburg, expected to be ready to build in 2027 and in commercial operation in 2029; construction under way on a 100 MW project in Hamburg. <https://assetphysics.com/flower-international-500-mw-flower-unveils-plans-for-one-of-europes-largest-battery-storage-projects>
3. Flower, “112 MW Across Germany: Flower Acquires Seven Ready-to-Build BESS Projects”, 9 July 2026: individual projects of 6 to 48 MW; commissioning from the first quarter of 2027, with some due to become Flower’s first operational assets in Germany. <https://via.tt.se/pressmeddelande/4470612/112-mw-across-germany-flower-acquires-seven-ready-to-build-bess-projects?publisherId=3237122&lang=en>
4. Clean Energy Wire, “Germany continues to reject power price zone split, vows to fix grid bottlenecks”: the German government stands by the single German-Luxembourg bidding zone. <https://www.cleanenergywire.org/news/germany-continues-reject-power-price-zone-split-vows-fix-grid-bottlenecks>
5. Department for Energy Security and Net Zero, “Review of Electricity Market Arrangements (REMA): Summer update, 2025”, 10 July 2025: a single, GB-wide wholesale electricity market is retained and zonal pricing is not introduced. <https://www.gov.uk/government/publications/review-of-electricity-market-arrangements-rema-summer-update-2025/review-of-electricity-market-arrangements-rema-summer-update-2025-accessible-webpage>
6. Williams et al., “Power-Flexible AI Data Centers: A New Paradigm for Grid-Responsive Compute”, arXiv preprint 2606.25098, 23 June 2026: 10% of live inference traffic migrated from a GPU cluster in Virginia to Illinois during a Dominion Energy winter peak event; in the documented test, average time to first token in the power-restricted Virginia cluster rose by approximately 30 ms. <https://arxiv.org/abs/2606.25098>
7. Thunder Said Energy, “Inter-correlations between offshore wind farms?”: half-hourly output of about 20 UK wind assets, 67% correlated on average, as high as 90% within a 100 km by 100 km area and 50–60% within 750 km by 750 km. <https://thundersaidenergy.com/downloads/inter-correlations-between-offshore-wind-farms/>

The 70 MW figure is a binomial calculation: twenty independent 5 MW units, each available 90% of the time, deliver at least 70 MW in about 99.8% of hours.
