---
title: "From teatime until after midnight"
description: "We ask how many hours a battery lasts. Soon we'll ask data centres how long they can stay off the grid, and which customers have agreed to wait."
date: 2026-12-31
updated: 2026-12-31
slug: from-teatime-until-after-midnight
tags: [ai-compute, data-centres, flexibility, capacity-market, energy-storage]
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:7544367770059083776
image: /blog/img/from-teatime-until-after-midnight.jpg
image_alt: "A row of white containers with frosted roofs beside a long, low data centre at dusk; server racks show through its lit windows, one of them amber, and pylons fade into the mist behind"
image_caption: Illustration
---

“A company builds 434 megawatts of batteries and gets paid for 202. Who took the rest?”

Callum had been reading a press release. ContourGlobal, owned by KKR, had won contracts for four Italian battery projects in the capacity auction just before Christmas [[1]](https://www.contourglobal.com/news/contourglobal-secures-four-bess-projects-in-ternas-capacity-market/).

Nobody took the rest. All 434 MW can still trade. The auction, though, pays for power the grid can count on in its worst hours, by which time a four-hour battery may well be flat.

In northern Italy, a four-hour battery now counts for 40% of its rated power. In the previous auction, the figure was 67% nationwide [[2]](https://www.ess-news.com/2026/10/20/italy-cuts-capacity-market-ratings-for-four-hour-batteries-in-south/). The more batteries you put on the system, the less each additional one contributes. They all tend to run down over the same long evening.

The British figures are remarkably close. For 2030/31, a four-hour battery counts for about 45% and an eight-hour one for about 91% [[3]](https://emrdeliverybody.nationalenergyso.com/IG/s/article/Electricity-Capacity-Report-ECR). Do the arithmetic and you need roughly nine megawatt-hours of storage to get one dependable megawatt, whichever you build. In northern Italy you need ten.

“Interesting for battery people.”

And for anyone planning a data centre.

On 29 December, Orrön Energy accepted grid connection offers in Germany for 2,118 MW of data centres and 1,832 MW of batteries [[4]](https://www.prnewswire.com/news-releases/orron-energy-secures-4-gw-of-grid-connections-in-germany-and-increases-its-capital-expenditure-guidance-for-2026-302976058.html). At first glance, a fairly well-matched pair.

Suppose the batteries last four hours (the company doesn’t say) and, for the sake of argument, apply the Italian and British figures. Those batteries would give you between 730 and 820 MW of dependable capacity, well under half what the data centres would draw at full load.

“So build three times as many batteries.”

You could, although the more you build, the less credit the next lot may get. I’d have a look at the servers first.

Britain plans its electricity system around an average of three hours a year when supply may fall short of demand [[5]](https://www.gov.uk/government/publications/capacity-market-auction-parameters-letter-from-desnz-to-neso-july-2026/full-details-of-auction-parameters-and-interconnector-de-rating-factors). It seems an expensive business to provide nine megawatt-hours of storage for every megawatt of computing capacity if, on those rare occasions, half the work could perfectly well wait until morning.

I’d be interested in putting a few megawatts of computing capacity alongside six to eight hours of battery storage, with software that knows which jobs to interrupt first. On a difficult evening for the grid, the whole site could quietly stop drawing power.

“Everyone’s demand is flexible until you ring them up.”

Fair point. The British government appears to harbour much the same suspicion. One option it has consulted on would give flexible demand capacity credit according to how long it can sustain a reduction, much as it does for batteries [[6]](https://assets.publishing.service.gov.uk/media/6a91395001bbff0bf8f97b16/capacity-market-changes-for-prequalification-2027-consultation-document.pdf). On the system operator’s preferred assumptions, a four-hour response would earn about 40% credit [[7]](https://emrdeliverybody.nationalenergyso.com/IG/s/article/De-rating-Factor-Methodology). Full credit, about 77%, would take eight hours.

Some in the industry think that’s rather harsh [[8]](https://whitehallandboardroom.substack.com/p/how-the-capacity-market-may-stop). I think it makes for a useful question to put to anyone proposing a flexible data centre.

Could you stay off the grid from teatime until after midnight, and which of your customers have agreed to wait?

We’ve learnt to ask how many hours a battery lasts whenever somebody tells us how many megawatts they’re building. I suspect we’ll soon be asking much the same of data centres.

And since tonight is the one evening of the year when quite a few of us are planning to stay up past midnight, I’ll leave it there.

Thank you to everyone who has read, questioned and occasionally taken issue with my sums this year. I’ve enjoyed the discussions enormously and learnt a good deal from them.

Wishing you and your families a happy, healthy and peaceful 2027. May it bring you good company, interesting work and a little more time for the things that matter most.

Happy New Year! 🥂

## Sources

1. ContourGlobal, “ContourGlobal secures four BESS projects in Terna’s Capacity Market”: four four-hour projects, 434 MW nominal and 202 MW awarded, for delivery in 2028. Terna counts 40% of nominal power in northern Italy and 51% in central and southern Italy. <https://www.contourglobal.com/news/contourglobal-secures-four-bess-projects-in-ternas-capacity-market/>
2. ESS News, “Italy cuts capacity market ratings for four-hour batteries in south”, 20 October 2026: 40% in the north for the 2028 auction, against a single national factor of 67% in the 2027 auction. <https://www.ess-news.com/2026/10/20/italy-cuts-capacity-market-ratings-for-four-hour-batteries-in-south/>
3. NESO, Electricity Capacity Report 2026 and Data Workbook, July 2026, Figure A12: storage de-rating factors for the T-4 auction for delivery in 2030/31, 44.61% at four hours and 90.75% at eight. <https://emrdeliverybody.nationalenergyso.com/IG/s/article/Electricity-Capacity-Report-ECR>
4. Orrön Energy, “Orrön Energy secures 4 GW of grid connections in Germany and increases its capital expenditure guidance for 2026”, 29 December 2026. <https://www.prnewswire.com/news-releases/orron-energy-secures-4-gw-of-grid-connections-in-germany-and-increases-its-capital-expenditure-guidance-for-2026-302976058.html>
5. Department for Energy Security and Net Zero, Capacity Market auction parameters, July 2026: a Reliability Standard of three hours’ Loss of Load Expectation a year. <https://www.gov.uk/government/publications/capacity-market-auction-parameters-letter-from-desnz-to-neso-july-2026/full-details-of-auction-parameters-and-interconnector-de-rating-factors>
6. Department for Energy Security and Net Zero, “Capacity Market: consultation on changes for Prequalification 2027”, 2 September 2026: duration-based and technology-based options for demand-side response. <https://assets.publishing.service.gov.uk/media/6a91395001bbff0bf8f97b16/capacity-market-changes-for-prequalification-2027-consultation-document.pdf>
7. NESO, 2026 DSR De-rating Factors Consultation, October 2026, Annex D: with NESO’s preferred availability figure of 77.31%, indicative factors for 2028/29 of 39.62% at four hours and 77.31% at eight. <https://emrdeliverybody.nationalenergyso.com/IG/s/article/De-rating-Factor-Methodology>
8. Anca Elena Mihalache, “How the Capacity Market may stop paying for the flexibility it needs most”, Whitehall & Boardroom, 2026. The author works for Axle Energy, an aggregator that takes part in the Capacity Market. <https://whitehallandboardroom.substack.com/p/how-the-capacity-market-may-stop>

The 730 to 820 MW range is 1,832 MW multiplied by 40% and by 44.61%.
