---
title: "Who else is at the coal station"
description: "Batteries and data centres are competing for the grid connections of Britain's old coal stations. Flexible AI workloads may belong nearer Scottish wind."
date: 2026-12-10
updated: 2026-12-10
slug: who-else-is-at-the-coal-station
tags: [grid-connections, data-centres, curtailment, scotland, ai-compute]
linkedin_url: https://www.linkedin.com/posts/sergey-korovin-43b4b72_energystorage-datacentres-curtailment-ugcPost-7536768561025810432-rF2J
image: /blog/img/who-else-is-at-the-coal-station.jpg
image_alt: "Illustrated night map of Great Britain: cool blue points across the Scottish Highlands, a dense orange grid further south, and a bright line down the east coast linking the two"
image_on_page: no
---

![Two geographies: Scottish wind in the north, the grid built around coal and industry in the south, and the subsea link between them. Concept illustration, 12 seconds, no sound](/blog/video/who-else-is-at-the-coal-station.mp4)

Tom read Ember's report on former coal power stations and reckoned the battery siting question was settled. "Find an old power station and plug in."

What interested me was who else was turning up at the same sites.

Ember identifies batteries using the grid connections of 18 of Britain's 49 retired or converted coal stations. They average 377 MW, compared with an average of 78 MW for batteries operating or under construction. There are also six data centre developments at former coal sites. [[1]](https://ember-energy.org/latest-insights/battery-storage-is-plugging-in-at-a-third-of-britains-retired-coal-power-sites/)

At Drax, Brookfield and Radiant are proposing a data centre that could eventually exceed 1 GW, with an initial grid supply of up to 100 MW in 2028. [[2]](https://www.constructionbriefing.com/news/20bn-partnership-to-deliver-a-1gw-uk-data-centre-announced/8135483.article) [[3]](https://datacentrereview.com/2026/10/drax-under-fire-for-biomass-emissions-tied-to-data-centre-plans/) The connection was originally built to send electricity in the opposite direction. A £4.3bn, 2 GW subsea cable from Peterhead is due to terminate at the same site in 2029, bringing Scottish wind power south. [[4]](https://www.sse.com/news-and-views/2025/09/eastern-green-link-2-marks-a-year-of-construction-progress-on-uk-s-largest-electricity-transmission-project/) [[5]](https://www.nationalgrid.com/uk/electricity-transmission/segl2)

"Sensible enough. That's where the grid is strongest."

Much of Britain's transmission network developed around coal-fired generation and industrial demand. Decades later, that infrastructure is attractive to battery developers and data centre operators for much the same reason: securing a large grid connection elsewhere is difficult and expensive.

I suspect the commercial value of these inherited connections will increase as the two industries compete for them.

Yet much of the electricity that the new cable will carry is generated in parts of Scotland where wind farms are regularly paid to stop producing because the transmission network cannot accommodate their output. [[6]](https://modoenergy.com/research/gb-great-britain-battery-energy-storage-curtailment-wind-constraint-scotland-costs)

This raises an interesting question about where we build computing infrastructure. How much of it actually needs an uninterrupted supply at full capacity?

Some AI workloads can be scheduled around electricity availability. A proportion of the work could be deferred for several hours or transferred to another location. For these workloads, proximity to a wind farm on the constrained side of the network may be worth more than proximity to a former coal station.

The economics would favour a different scale of development, too. Rather than concentrating hundreds of megawatts at a single substation, developers could deploy a few megawatts of containerised computing capacity alongside individual wind farms, supported by batteries to cover shorter periods of low generation.

"Would we still need the cable?" Tom asked.

Certainly. Distributed computing would absorb megawatts rather than gigawatts, at least initially, and Britain has plenty of other reasons to expand its transmission network. Nevertheless, there is economic value in consuming some of that electricity before it has to travel 500 km south, particularly when the alternative is curtailment.

When evaluating a new AI computing project, I would ask the operator how many hours a year the facility could run at half capacity without materially affecting its revenues or contractual obligations.

For a conventional data centre, the answer may be close to zero, which goes some way towards justifying the cost of a firm grid connection at a former coal station.

For certain AI workloads, the answer could be several hundred hours. In that case, I would want to see the economics of locating the computing equipment alongside renewable generation before committing to a site. The two options may have rather different electricity costs over the life of the project.

## Sources

1. Ember, "Battery storage is plugging in at a third of Britain's retired coal power sites", 3 December 2026: 49 coal power stations retired or converted in Britain since 1990; grid-scale batteries at 18 of the former sites; batteries using former coal infrastructure average 377 MW against 78 MW for batteries operational or under construction (as of November 2026); redevelopments of other coal sites include six data centres. <https://ember-energy.org/latest-insights/battery-storage-is-plugging-in-at-a-third-of-britains-retired-coal-power-sites/>
2. Construction Briefing, "£20bn partnership to deliver a 1GW UK data centre announced", 3 November 2026: Drax, Brookfield and its neocloud platform Radiant plan up to 1 GW of data centre capacity at Drax Power Station; an initial 100 MW phase could be operational from Q1 2028, with 500 MW more between 2028 and 2031 and additional capacity after 2031. <https://www.constructionbriefing.com/news/20bn-partnership-to-deliver-a-1gw-uk-data-centre-announced/8135483.article>
3. Data Centre Review, "Drax under fire for biomass emissions tied to data centre plans", October 2026: the first phase of about 100 MW is grid-powered, using the power station's existing grid infrastructure to import power. <https://datacentrereview.com/2026/10/drax-under-fire-for-biomass-emissions-tied-to-data-centre-plans/>
4. SSE, "Eastern Green Link 2 marks a year of construction progress on UK's largest electricity transmission project", September 2025: the £4.3bn project will deliver 2 GW via a 505 km subsea HVDC cable between Peterhead in Aberdeenshire and Drax in Yorkshire. <https://www.sse.com/news-and-views/2025/09/eastern-green-link-2-marks-a-year-of-construction-progress-on-uk-s-largest-electricity-transmission-project/>
5. National Grid, "Eastern Green Link 2" project page: the connection is due to be operational in 2029. <https://www.nationalgrid.com/uk/electricity-transmission/segl2>
6. Modo Energy, "Constraints in Great Britain: Scottish wind curtailment and what it means for BESS", 4 March 2026: Scotland's B4 and B6 transmission boundaries are the primary source of Great Britain's constraint problem, constrained 42% and 34% respectively in 2025; wind in North Scotland accounts for 60–62% of total system-bid volume. <https://modoenergy.com/research/gb-great-britain-battery-energy-storage-curtailment-wind-constraint-scotland-costs>
