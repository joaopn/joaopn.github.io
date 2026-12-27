---
title: "One centimeter per internet point"
slug: long-way-down
summary: "Videos and posts as buildings. Jump off four of them to feel how unequal attention is, then fly through a city of the 10,000 largest subreddits that can still be visited."
made: 2026-12-23
packaged: 2026-12-27
version: b4000fec6f3f
entry: app/index.html
cover: cover.webp
cover_width: 1280
cover_height: 800
cover_alt: "A round city seen from the air: thousands of low buildings at the edge, rising ever more steeply to towers in the middle that leave the top of the picture"
controls: "WASD to walk, mouse to look, Space to jump, click for the next line, P to switch autoplay off or on; it is on at first. In the city of subreddits: WASD to fly, mouse to look, Space and Shift up and down, scroll for speed, / to search. Esc frees the mouse, for example for the box Show NSFW. On touch screens: drag to look, tap for the next line, hold Step off to walk off the roof and Fly to fly where you look."
captures_mouse: true
size_mb: 9
size_compressed_mb: 7.5
---

Videos and posts stand as buildings. The visitor jumps off four of them, and the fall gets too long to finish.

| Building | Views | Height | Fall |
|---|---|---|---|
| A video on YouTube with 300 views | 300 | 3 m | 0.78 s |
| A video in the top 5% on YouTube | 5,700 | 57 m | 3.5 s |
| One million views on X | 1,000,000 | 10 km | 2 min 27 s |
| Average of 50 posts by Elon Musk on the US election | 24,000,000 | 240 km | 7 min 4 s |
| The Reddit post with the most karma | 491,562 points of karma | 4.9 km at 1 cm per point | |
| The Reddit user with the most karma | 112,602,751 points of karma | 1,126 km at 1 cm per point | |

Before the first jump, 100 buildings rise along the street, one for each percent of all videos on YouTube. The second jump is from the building beside the first, over the same street: 95 of the 100 are lower. After the last one, a whiteboard shows how karma is spread over posts, users and subreddits on Reddit. Then the visitor stands on a roof in front of a city of 10,000 buildings. A block on the wall shows how much karma 90% of all posts have less than; the city shows the other 10%, ever rarer towards the middle. Users follow, and while they are shown the scale changes from 1 to 1,000 points per centimeter; then come the subreddits. The last place is a city of the 10,000 largest subreddits that can still be visited, at one centimeter per 1,000 points of karma: from 14 meters to 65 kilometers. There the visitor steps off a roof and does not fall, but flies, and can look up the numbers of every building. The city also stands behind the menu at the start and can be opened directly from there.

## Sources
- YouTube: McGrady, Zheng, Curran, Baumgartner, Zuckerman, "Dialing for Videos: A Random Sample of YouTube", Journal of Quantitative Description: Digital Media 3, 2023, [doi 10.51685/jqd.2023.022](https://doi.org/10.51685/jqd.2023.022). 10,016 random videos, of which 16 have more than half of all views; also the share of the views of all videos below 10,000 views.
- The street: Zheng et al., "TubeStats and TokStats: Research Tools for Random Samples of YouTube and TikTok", Media and Communication 14, 2026, [doi 10.17645/mac.12085](https://doi.org/10.17645/mac.12085), [tubestats.org](https://tubestats.org). Sample of 17 June 2024, 25,953 random videos, median 41 views. The 100 buildings are its 99 percentiles and, for the top percent, the 99.5th percentile (180,500 views, 1.8 km), read from the histogram of the same sample. The top 5% begins at 5,295 views; 5,700 lies between the 95th and the 96th percentile, 300 between the 75th and the 76th.
- X, views per post: Pfeffer, Matter, Sargsyan, "The Half-Life of a Tweet", ICWSM 2023, [doi 10.1609/icwsm.v17i1.22228](https://doi.org/10.1609/icwsm.v17i1.22228). 21,685 random tweets, counted about half an hour after posting, so the views are not final. That about one tweet in 100,000 reaches one million views is our estimate from this paper, not a measurement; between one in 30,000 and one in 200,000 is plausible.
- X, views per author: Lazovich et al., "Measuring disparate outcomes of content recommendation algorithms with distributional inequality metrics", Patterns, 2022, [doi 10.1016/j.patter.2022.100568](https://doi.org/10.1016/j.patter.2022.100568). August 2021, authors with at least one follower.
- Musk: Center for Countering Digital Hate, ["Musk misleading election claims viewed 1.2bn times on X – with no fact checks"](https://www.counterharm.com/research/musk-misleading-election-claims-viewed-1-2bn-times-on-x-with-no-fact-checks), 8 August 2024. 50 posts selected because fact-checkers had disputed their claims. They had nearly 1.2 billion views in total and are not a sample of all his posts.
- Musk, all posts: Socialpruf, ["Elon Musk (@elonmusk) X Stats"](https://socialpruf.com/x/elonmusk), read on 25 December 2026. 96.2 billion impressions in the 12 months up to that day, rounded to 100 billion for 2026. The page is updated daily and does not say how the impressions are counted.
- Reddit: data dumps of Pushshift (Baumgartner, Zannettou, Keegan, Squire, Blackburn, "The Pushshift Reddit Dataset", ICWSM 2020, [doi 10.1609/icwsm.v14i1.7347](https://doi.org/10.1609/icwsm.v14i1.7347)) and [Arctic Shift](https://github.com/ArthurHeitmann/arctic_shift), combined, 2005 to 2026: 3.84 billion posts, 138 million users and 7.8 million subreddits. In front of the city, posts and users are a sample of the top 10% by rarity: as many buildings from the top 10 to 1% as from the top 1 to 0.1%, and so on; the 384 posts and the 1,375 users with the most karma are all there. 90% of posts have less than 40 karma, 90% of users less than 657 and 90% of subreddits less than 114. Karma counts votes, not views, and Reddit slightly falsifies the scores it shows. The 10,000 subreddits are those with the most karma that can still be visited. They hold 87.69% of the karma of all subreddits; user profiles are left out. Unique authors leave out deleted and removed accounts, bots and AutoModerator. Names are shown as they are in the data, except those of NSFW subreddits, see below. Heights are to scale; taller buildings are drawn wider.
- Which subreddits can still be visited: cygnusx-1-org, [subreddit-lists](https://github.com/cygnusx-1-org/subreddit-lists), version of 5 September 2026, Arctic Shift for the posts of October 2026, and Reddit's own subreddit pages. We counted a subreddit as accessible if it was on a list of subreddits confirmed reachable on Reddit (version of 5 September 2026) and had posts in October 2026 (9,796 subreddits), or if it could be opened when we checked it individually on 25-26 December 2026 (204). Subreddits whose page stated that they were banned, private or quarantined were left out and replaced by the next ones by karma; restricted subreddits were kept because anyone can read them and only posting is limited.
- NSFW: Reddit's own flag. For 9,911 of the 10,000 subreddits it is taken from subreddit-lists, version of 5 September 2026, for the other 89 from Reddit's own subreddit pages, read on 26 December 2026, 3 of them checked by hand. These subreddits are shown only as "NSFW" until the box "Show NSFW" is ticked.
- Mount Everest, 8,848.86 m: Dangol et al., "Measurement of Height of Mt. Sagarmatha", Journal on Geoinformatics, Nepal 20, 2020, [doi 10.3126/njg.v20i1.39479](https://doi.org/10.3126/njg.v20i1.39479).
- Fall times are computed with an atmosphere: the density of the air at each height (NOAA, NASA, USAF, "U.S. Standard Atmosphere, 1976", NOAA-S/T 76-1562), gravity that weakens with height, and a body that falls at 198 km/h near the ground, which is our assumption. Heat and the effects of the speed of sound are left out.

## Credits
Elevation: AWS Terrain Tiles. Elevation around Everest: "Pléiades DEM of 23 March 2017 - Khumbu region, Nepal", E. Berthier, [doi 10.5281/zenodo.6979691](https://doi.org/10.5281/zenodo.6979691), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed: moved, joined with the other elevation and thinned out. Everest's colours: contains modified Copernicus Sentinel data 2026. Satellite image of the Earth: NASA EOSDIS GIBS, VIIRS on Suomi NPP, 30 October 2022. Surface textures: Poly Haven (CC0). Whiteboard font: Patrick Hand (SIL Open Font License). The page uses three.js (MIT licence).
