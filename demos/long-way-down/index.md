---
title: "One centimeter per view"
slug: long-way-down
summary: "Videos and posts as buildings, one centimeter tall for each view. Jump off four of them to feel how unequal attention is, then fly through a city of the 10,000 largest subreddits."
made: 2026-12-23
packaged: 2026-12-24
version: ef2ab26cd9f9
entry: app/index.html
cover: cover.webp
cover_width: 1280
cover_height: 800
cover_alt: "A round city seen from the air: thousands of low buildings at the edge, rising ever more steeply to towers in the middle that leave the top of the picture"
controls: "WASD to walk, mouse to look, Space to jump, click for the next line. In the city of subreddits: WASD to fly, mouse to look, Space and Shift up and down, scroll for speed, / to search. Esc frees the mouse. On touch screens: left half moves, right half looks, a tap brings the next line."
captures_mouse: true
size_mb: 14
size_compressed_mb: 10.8
---

Videos and posts stand as buildings, one centimeter tall for each view. The visitor jumps off four of them, and the fall gets too long to finish.

| Building | Views | Height | Fall |
|---|---|---|---|
| A video on YouTube with 250 views | 250 | 2.5 m | 0.71 s |
| Top 5% of YouTube videos | 5,700 | 57 m | 3.5 s |
| One million views on X | 1,000,000 | 10 km | 3 min 6 s |
| Average of 50 posts by Elon Musk on the US election | 24,000,000 | 240 km | 73 min |
| The Reddit post with the most karma | 491,562 points of karma | 492 m at 1 cm for 10 points | |
| The Reddit user with the most karma | 112,602,751 points of karma | 113 km at 1 cm for 10 points | |

Before the first jump, 100 buildings rise along the street, as unequal as videos on YouTube. After the last one, a whiteboard shows how karma is spread over posts, users and subreddits on Reddit. Then the visitor stands on a roof in front of a city of 10,000 buildings. A block on the wall shows how much karma 90% of all posts have less than; the city shows the other 10%, ever rarer towards the middle. Users follow, and while they are shown the scale changes from 10 to 1,000 points per centimeter; then come the subreddits. The last place is a city of the 10,000 subreddits with the most karma, at one centimeter per 1,000 points: from 16 meters to 65 kilometers. There the visitor steps off a roof and does not fall, but flies, and can look up the numbers of every building. The city also stands behind the menu at the start and can be opened directly from there.

## Sources
- YouTube: McGrady, Zheng, Curran, Baumgartner, Zuckerman, "Dialing for Videos: A Random Sample of YouTube", Journal of Quantitative Description: Digital Media 3, 2023, [doi 10.51685/jqd.2023.022](https://doi.org/10.51685/jqd.2023.022). 10,016 random videos. The street has the measured shares below 100, 1,000 and 10,000 views; the heights between these limits and the tallest building are filled in. The top 5% is interpolated.
- X, views per post: Pfeffer, Matter, Sargsyan, "The Half-Life of a Tweet", ICWSM 2023, [doi 10.1609/icwsm.v17i1.22228](https://doi.org/10.1609/icwsm.v17i1.22228). 21,685 random tweets, counted about half an hour after posting, so the views are not final.
- X, views per author: Lazovich et al., "Measuring disparate outcomes of content recommendation algorithms with distributional inequality metrics", Patterns, 2022, [doi 10.1016/j.patter.2022.100568](https://doi.org/10.1016/j.patter.2022.100568). August 2021, authors with at least one follower.
- Musk: Center for Countering Digital Hate, ["Musk misleading election claims viewed 1.2bn times on X – with no fact checks"](https://www.counterharm.com/research/musk-misleading-election-claims-viewed-1-2bn-times-on-x-with-no-fact-checks), 8 August 2024. 50 posts selected because fact-checkers had disputed their claims. They had nearly 1.2 billion views in total and are not a sample of all his posts.
- Reddit: data dumps of Pushshift (Baumgartner, Zannettou, Keegan, Squire, Blackburn, "The Pushshift Reddit Dataset", ICWSM 2020, [doi 10.1609/icwsm.v14i1.7347](https://doi.org/10.1609/icwsm.v14i1.7347)) and [Arctic Shift](https://github.com/ArthurHeitmann/arctic_shift), combined, 2005 to 2026: 3.84 billion posts, 138 million users and 7.8 million subreddits. In front of the city, posts and users are a sample of the top 10% by rarity: as many buildings from the top 10 to 1% as from the top 1 to 0.1%, and so on; the 384 posts and the 1,375 users with the most karma are all there. 90% of posts have less than 40 karma, 90% of users less than 657 and 90% of subreddits less than 114. Karma counts votes, not views, and Reddit slightly falsifies the scores it shows. The 10,000 subreddits hold 90% of the karma of all subreddits; user profiles are left out. Unique authors leave out deleted and removed accounts, bots and AutoModerator. Names are shown as they are in the data. Heights are to scale; taller buildings are drawn wider.
- Mount Everest, 8,848.86 m: Dangol et al., "Measurement of Height of Mt. Sagarmatha", Journal on Geoinformatics, Nepal 20, 2020, [doi 10.3126/njg.v20i1.39479](https://doi.org/10.3126/njg.v20i1.39479).
- Fall times are our estimate at a constant speed, so that time stays proportional to views. In thin air a real fall is shorter.

## Credits
Elevation: AWS Terrain Tiles. Everest's colours: contains modified Copernicus Sentinel data 2026. Satellite image of the Earth: NASA EOSDIS GIBS, VIIRS on Suomi NPP, 30 October 2022. Surface textures: Poly Haven (CC0). Whiteboard font: Patrick Hand (SIL Open Font License). The page uses three.js (MIT licence).
