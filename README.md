# Oregon Wine Graph

**[oregonwine.app](https://www.oregonwine.app)** is an explorable map of the people, wineries and vineyards behind Oregon wine, and how they connect: who founded what, who made the wine where, who trained whom, which vineyards supply which wineries, and how families and careers run through the industry from the 1960s pioneers to today.

This repository is the site's public companion. It holds:

- **[How it's made](METHODOLOGY.md):** where the facts come from, how each one is checked, and the rules the data follows.
- **[Changelog](CHANGELOG.md):** every release since the first version on 13 October 2026.
- **[Issues](../../issues):** report a wrong fact, a missing person or place, a problem with the site, or an idea.

The site's own code and data pipeline are not published here.

![The graph: thousands of people, wineries and vineyards, with the best-connected named](screenshots/graph.jpg)

## What you can explore

### The graph

Every person, winery, vineyard, AVA, organization and event is a point, and every relationship between them is a line. Open one to see its story, its connections and the sources for each. A winery's card also says whether it's open today, with its hours, how bookings work and what a tasting costs, with a **Book** button where the winery takes bookings online. It also gives directions to each tasting room, the winery's website and phone, and a summary of the wines it makes, read from its federal label approvals and its own pages. A vineyard's card gives the grapes it grows, its acres, its elevation and its soils (“140 acres planted at 320–630 feet, on Willakenzie soil”), from USGS's and USDA's surveys where it's mapped and from its cited pages elsewhere.

At the foot of each card, **Keep exploring** suggests up to three records to open next, each with its reason: the next in a line of mentors, another winery buying from the same vineyard, a place founded the same year nearby.

![The Eyrie Vineyards open on the graph, with its connections drawn and its card beside them: open today, reservations required, a $40 tasting](screenshots/record.jpg)

### Guides

Nine ready-made ways in, each setting the graph or the map to tell one story: Family trees and mentors, Following the fruit, Who started what, Sparkling (Method Oregon's members), Southern Oregon, Beyond the Willamette Valley, “Library Wines” (Oregon's originals, founded or planted before 1985), “Young Vintages” (since 2015) and Through the years. Each has its own address, such as [oregonwine.app/guides/following-the-fruit](https://www.oregonwine.app/guides/following-the-fruit).

![The Guides menu open over Following the fruit: wineries joined to the vineyards they buy from](screenshots/guides.jpg)

### The map

Wineries at every tasting room they run, or where their wine is made. Vineyards are shown at their own sites and, where they're mapped, as outlines of the land under vine. The official AVA boundaries are drawn too, and lines show which vineyards supply which wineries. Opening a record zooms in to it; **Show all its connections** frames everything it's tied to. **Show my location**, under the 3D button, centres the map on you with a blue dot: your browser asks first, and your location stays in it.

![Argyle Winery on the map, with lines to the vineyards it buys from and the Dundee Hills around it](screenshots/map.jpg)

### Plan a day of tastings

**Add to trip** on a winery's card puts it on your day, and **Trip** in the toolbar lays the day out: the stops in your order (it can suggest a shorter one), the drive between each, when each room is open that day, how it takes bookings and what a tasting costs, with time for lunch. It warns when a room is closed, when a booking clashes or when the day runs late, and **Directions** hands the whole route to your maps app. Share a trip as a link, or print it. The site makes no bookings: reserve each tasting with the winery. Your trip stays in your browser.

### Ask

Search by name, or ask a question in plain words: "Wineries near Domaine Serene", "Who makes the most Pinot gris?", "Which vineyard sells to the most wineries?", "Wineries founded since 2010". Answers are read from the records, never made up, say how much of the graph they rest on, and can be shown on the graph or the map.

![Ask answering "wineries near Domaine Serene" with the closest tasting rooms and their distances](screenshots/ask.jpg)

### Explore Connections

Name any two people or places to see the fewest steps between them, each step with its source. **Another way** shows the next path.

![How David Lett and Beaux Frères are connected, in three steps through UC Davis](screenshots/connections.jpg)

### Through the years

**Timeline** shows the graph or the map as it stood in any year. Press Play to watch Oregon wine grow from the 1960s, as the records date it.

![The map in 1975: the first few dozen wineries and vineyards of the northern Willamette Valley](screenshots/timeline.jpg)

### More to do with a record

Right-click a record on the graph, the map or in the list, or press and hold it on a phone, for a short menu: open it, wineries like it, tasting rooms nearby, the other view, directions, save it or copy its link. Right-click a connection line to see how its two ends connect.

![The menu for Beaux Frères on the graph](screenshots/menu.jpg)

### On a phone

The whole site works on a phone, with the record in a sheet under the graph or the map, and in light and dark. Add it to your home screen and it opens full screen like an app, with the toolbar's ‹ for Back.

<p>
  <img src="screenshots/phone-record.jpg" width="300" alt="Domaine Serene on a phone, in dark mode, on the graph">
  <img src="screenshots/phone-map.jpg" width="300" alt="Domaine Serene on a phone, in dark mode, on the map">
</p>

### And

- **A list view** for reading everything by name, by keyboard or screen reader.
- **Saved and Recently viewed,** kept in your browser.
- **Changes and Cite this record.** Each record lists the corrections made to it, with their dates and sources, and gives a ready-made citation to copy.
- **Oral histories.** Hundreds of people and places link to their interview in Linfield University's Oregon Wine History Archive.

Every record has its own address. For example, [oregonwine.app/the-eyrie-vineyards](https://www.oregonwine.app/the-eyrie-vineyards) opens straight to The Eyrie Vineyards.

## What's in it

As of 5 December 2026 (version 1.108):

| | Records |
|---|---|
| People | 2,729 |
| Wineries | 1,258 |
| Vineyards | 818 |
| Organizations | 444 |
| AVAs | 26 |
| Events | 27 |
| **Connections** | **15,179** |

Alongside them are about 8,000 facts (the grapes a winery makes or a vineyard grows, wine styles, sizes, farming, a vineyard's elevation and soils) and visiting details for nearly 600 tasting rooms. Every one cites its sources, about 60,000 citations to 20,000 pages on over 1,100 sites, and nine in ten are verified against them; [How it's made](METHODOLOGY.md) explains how.

Coverage is strongest for the northern Willamette Valley, where Oregon's modern wine industry began and where most published history concentrates. The Walla Walla Valley and the Rocks District, which share Oregon's border, are included with their people and places. Southern Oregon and the Columbia Gorge are thinner, though filling in: in December 2026 a reading of regional wine press added about 250 people and places there and in Walla Walla.

## Reporting a problem

[Open an issue](../../issues/new/choose) and pick the kind of report:

- **Correction:** a fact that's wrong, such as a name, a year, a role or a connection. Please include a published source if you can.
- **Missing:** a person, winery, vineyard or connection the site doesn't have.
- **Site problem:** something that doesn't work or looks wrong, with your device and browser.
- **Idea:** something you'd like the site to do.

Issues here are public. To report something privately, use **Flag** at the foot of any record on the site instead. Flags go only to the site's maintainer and are checked against the record's sources each morning. For anything else, **Feedback** at the top of every page opens a short private form, with an email field if you'd like a reply.

The most useful sources are published and specific: an interview, a winery's own history page, or a news story or book that names the people and the years. Corrections that come with a source are checked and applied like any other record.

## Licence

The text in this repository is licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). Source material belongs to its publishers; the site links to each one.

## Thanks

With particular thanks to Linfield University's [Oregon Wine History Archive](https://oregonwinehistoryarchive.org), and to the writers, wineries and growers whose published work the site cites.
