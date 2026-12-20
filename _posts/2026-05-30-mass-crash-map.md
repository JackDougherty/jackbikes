---
title: "BCU Labs’ New Interactive 'Massachusetts Crash Map' Highlights Why We Need Safer Infrastructure Now"
date: 2026-05-30
permalink: /mass-crash-map-2026/
excerpt: "The mission of Boston Cyclists Union Labs is to draw insight and tell stories with the wealth of available data, such as our newest tool, the Massachusetts Crash Map."
categories:
  - Safer Streets for All
  - Around Boston
---
*This post originally appeared on the [Boston Cyclists Union website](https://bostoncyclistsunion.org/bcu-labs-new-interactive-crash-map-highlights-why-we-need-safer-infrastructure-now)*

On May 20, 2026, advocates held a “[Ride of Silence](https://www.rideofsilence.org/main.php)” in Boston to [memorialize the deaths of 38 pedestrians and bikers](https://www.instagram.com/reel/DYkWB2_swx8/?utm_source=ig_web_copy_link&igsh=MzRlODBiNWFlZA==) since Mayor Wu was inaugurated in November 2021. Co-sponsored by [Boston Cyclists Union](https://bostoncyclistsunion.org/) and [Walk Massachusetts](https://www.instagram.com/reel/DYkHhm1RPPA/?utm_source=ig_web_copy_link&igsh=MzRlODBiNWFlZA==), a group of bikers gathered at Melnea Cass Boulevard, one of the deadliest areas of the city to pedestrians and bikers, then rode downtown in silence, meeting with other mourners for a vigil at City Hall.

{% include figure image_path="images/2026/bcu-may/figure1.jpg" caption="Ride of Silence participants gathered at City Hall behind a row of white shoes, and a wheelchair. Signs indicating the date of the fatality and the neighborhood where the crash occurred are shown with each pair of shoes." %}{: .align-center style="width:70%;"}

Laid out on city hall plaza were pairs of white shoes in a long line, one pair per fatality. Each pair of shoes had a sign indicating the date and the neighborhood where a person had been killed. In addition, a wheelchair draped in white cloth symbolized the [multiple](https://www.nbcboston.com/news/local/man-charged-in-hit-and-run-crash-that-killed-man-with-wheelchair-at-mass-and-cass/2970863/) [wheelchair users](https://www.boston.com/news/local-news/2024/04/02/man-in-wheelchair-dies-in-south-boston-crash-involving-cement-truck-police-say/) who have also been killed in traffic. Reverend Laura Everett held a moment of silence for all these losses. She then called us to action, gesturing to City Hall, urging us to demand an end to future tragedies.

While the 38 deaths we mourned are far too many, we realized after planning the event that even this high number is an undercount.

## Introducing the Massachusetts Crash Map

The true toll of traffic violence is even higher than the 38 deaths we mourned in May; our research shows **63 deaths of vulnerable road users** to date since Mayor Wu took office. The mission of [BCU Labs](https://labs.bostoncyclistsunion.org/) is to draw insight and tell stories with the wealth of available data, and we’ve been building tools to accomplish this (for example, the [BCU Labs Stress Map](https://labs.bostoncyclistsunion.org/stressmap/) was created to help guide your rides via the calmest routes across the Boston region). Our goal with the launch of the [BCU Labs Massachusetts Crash Map](https://labs.bostoncyclistsunion.org/crashes/) is to help **sharpen your activism**.

{% include figure image_path="images/2026/bcu-may/figure2.jpg" caption="Click to [explore the full-size interactive Massachusetts Crash Map](https://picturedigits.github.io/mass-crash-map). Controls on the left let you visualize the data that displays in a heat map to the right. As you zoom in you can see individual icons that show specific crash incidents. Clicking on an incident will give detailed information about the crash. Copy and paste the URL to share your display with others." %}{: .align-center style="width:90%;"}

With this map, you can easily visualize where crashes happen: within your neighborhood, city/town, or even across the state. Once we can start to see these patterns or problem areas appear as hotspots on the map, we can use these visuals to speak up and advocate for change.

This initial release of the map pulls crash data from the Massachusetts Department of Transportation, currently the most comprehensive public source available. Later this summer we hope to expand the map data to include additional crashes reported by selected municipalities, which do not always appear in the MassDOT data.

Using this interactive map you can:

- Select one of 5 regions to investigate crash data
	- Boston metro
	- Central
	- Northeast
	- Southeast
	- Western
- Zoom out for a broad view of “hotspots” using the heat map display.
- Click on individual map points for details on crashes.
- Filter the map by date range, types of travellers, or severity of injury.
- **Copy your browser link to share your display** (the map location, zoom level, and data layer) with others to call out trouble spots and target your advocacy.

## What did we learn building this map?

[BCU Labs](https://labs.bostoncyclistsunion.org/) created the crash map in collaboration with [Picturedigits](https://www.picturedigits.com/) and a team of undergraduate data science students from [Boston University Spark!](https://www.bu.edu/spark/). The BU Spark! team wrote Python code to download and pre-process public crash data to be displayed in the map. For example, MassDOT collects crash reports filed by state and local police officers across the state, who use forms with more than 20 different labels for various types of vulnerable road users. We grouped these labels into three broad categories, based on their general speed:

- slow-speed vulnerable users, such as pedestrians and people using wheelchairs
- medium-speed vulnerable users, such as bicyclists, skaters, and non-motorized scooters
- higher-speed vulnerable users, such as “motorized bicyclists” (as defined by MA General Law) and “other” users who do not neatly fit into categories above (such as trolley/train passengers)

(Learn more about data, definitions, and disclaimers in the [Map Crash Map repository on GitHub](https://github.com/Picturedigits/mass-crash-map#data).)

{% include figure image_path="images/2026/bcu-may/figure3.jpg" caption="BU Spark! and BCU Labs collaborators (L to R): Alan Shao, Scott Kilcoyne, Jack Dougherty, Suhani Kapoor, Thomas Shin, Ethan Freshman, Kostas Ilias, Nicole Liu." %}{: .align-center style="width:90%;"}

While working on the crash map data, we discovered that public data sources do not necessarily report the same crashes, meaning that total fatalities are higher than we understood from the [Boston Vision Zero database](https://www.boston.gov/departments/transportation/vision-zero) when planning the Ride of Silence. When we compared Boston Vision Zero data to the [MassDOT Crash Impact database](https://apps.crashdata.dot.mass.gov/cdp/home), we found that they reported different numbers of crashes that included fatalities.

When we narrowed our search to fatal crashes involving vulnerable roadway users in Boston from 2021 to May 20, 2026, we found that MassDOT reported 55 incidents, while Boston Vision Zero reported 44 incidents. Looking more closely, **we found 20 fatal crashes with vulnerable users in the MassDOT data that did not appear in Boston Vision Zero data**, and **8 fatal crashes with vulnerable users in the Boston Vision Zero data that did not appear in the MassDOT data**.

When we combined the MassDOT and Boston Vision Zero data and removed likely duplicates, **we found a grand total of 63 fatal crashes** involving vulnerable users in Boston from 2021 to date, **far more than the 38 fatal crashes we initially counted** when organizing the Ride of Silence event. These discrepancies taught us that currently neither the city nor the state’s data alone tell the full story of fatalities of vulnerable road users in the City of Boston. For our next iteration of the Crash Map we plan to merge additional data sets into the map to show a more complete view of the crashes across the Commonwealth.

## How can we achieve zero traffic deaths?

These small steps – a public memorial for victims of traffic violence, and building a complete and accurate crash map for Massachusetts – are in service of generating greater change to address and **ultimately end road deaths**.

People who use bikes in the Boston area know that **safety is more than dots on a map**. Safe infrastructure allows all of us to arrive alive. Other Bostonians won’t choose biking as a transportation mode given the current incomplete network. To make matters worse, starting in 2025 Mayor Wu began removing all vertical delineators that had been installed to create physical separation between bike and car lanes, leaving existing lanes [blocked by drivers](https://boston2-production.spotmobile.net/public/BOS%3A311/boston2/production/ticket/by-public-id/101006653477), [or worse](https://www.reddit.com/r/boston/comments/1tkpi30/new_express_lane_around_the_common/). Three years after a [revised Vision Zero Action Plan](https://www.boston.gov/sites/default/files/file/2026/04/2023%20Vision%20Zero%20Action%20Plan%2023-08-11.pdf), Mayor Wu refuses to act to improve safety on [deadly corridors like Hyde Park Avenue](https://www.bostonbetterstreets.org/projects/hyde-park-avenue).

{% include figure image_path="images/2026/bcu-may/figure4.jpg" caption="Left: George Clemmer’s Ghost Bike at the crash site on Massachusetts Avenue at Huntington Ave/Symphony after installation in 2022. Right: 2025 photo of Ghost Bike serves both as a memorial to a life lost, and an ironic reminder of the continued lack of safe infrastructure for everyone outside of a car, having been hit by a driver even though it’s on a sidewalk" %}{: .align-center style="width:90%;"}

Traffic violence is a public health crisis that affects all of us, with both a [high personal cost](https://www.safestreetsmass.org/) and a [shared societal cost](https://www.transportation.gov/research-and-technology/state-state-crash-data-and-economic-cost-index) (estimated to be 5 billion dollars annually in Massachusetts). Now 4 years from our Vision Zero deadline of 2030, [traffic crashes and deaths in Boston remain stubbornly high](https://jamespiccirilli.substack.com/p/a-decade-on-bostons-vision-zero-promise), along with the economic and social costs of traffic violence. Every dot on the map is a life affected or ended by traffic violence. By implementing traffic calming and creating “complete streets”, every life saved is a story that gets to continue.

{% include figure image_path="images/2026/bcu-may/figure5.jpg" caption="Headlines on recent fatal crashes, published by Universal Hub (March 26, 2023), Obituary of Noah Curtis Greany (January 12, 2025), Boston Globe (February 2019)." %}{: .align-center style="width:90%;"}

After the 2025 Ride of Silence, known as “[Gracie’s Ride](https://bostoncyclistsunion.org/gracies-ride-a-vigil-to-end-traffic-violence-in-boston)” in memory of 4 year old Gracie Gancheva killed by a pickup truck driver in the Seaport, **Boston Cyclists Union recommended that Boston adopt the** [**Strong Towns “Crash Analysis Studio” framework**](https://www.strongtowns.org/crashstudio). This framework elevates a crash to a systemic failure and an opportunity to analyze and address the factors that led to the crash or death, in order to prevent future crashes of this type, at this location.

**Vision Zero is an achievable goal**. Somerville has gone [3 years without a traffic fatality](https://www.facebook.com/BenForWard3Somerville/posts/-somervilles-traffic-calming-is-workingfor-the-third-year-in-a-row-no-fatal-cras/1470259425099096/). Prevention becomes a virtuous cycle. Traffic calming and crash prevention pay for themselves, including the incalculable cost of the lives we save. **Cities that achieve Vision Zero take responsibility for crashes** and dedicate themselves to a future without repeated, predictable deaths, rather than hiding behind the word “accident”.

Using [BCU Labs’ Massachusetts Crash Map](https://labs.bostoncyclistsunion.org/crashes/) we can see the dangers – on our block, along our commute, or near our children’s schools – and then we can push the city to take action to prevent them.

## Join us to work for change!

[BCU Labs](https://labs.bostoncyclistsunion.org/) is a volunteer driven organization – [JOIN US TODAY](https://docs.google.com/forms/d/e/1FAIpQLSefzxEQ-CAbJd_rrt90DHvdglYvP9RLqdDUVsFq28onw9xXJQ/viewform) and contribute to projects like this or create new ones of your own! You can support our parent organization, the 501c3 [Boston Cyclists Union](https://bostoncyclistsunion.org/) with a [one time or monthly donation](https://secure.everyaction.com/mfRgF-hjuEueYqUtvn9Jeg2). It’s also easy to [volunteer with us](https://bostoncyclistsunion.org/volunteer)!

We have made the Massachusetts Crash Map an open source project so you can explore our code <https://github.com/picturedigits/mass-crash-map> or create your own state-wide or regional crash map. Feel free to [contact BCU Labs](mailto:labs@bostoncyclistsunion.org) with any technical questions.
