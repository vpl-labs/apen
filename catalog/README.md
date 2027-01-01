# ÅpenRadio secondary catalog

ÅpenRadio finds stations in [Radio Browser](https://www.radio-browser.info/), the open community catalog. Radio Browser tests every station from servers in Europe and removes a station that never passes. Some United States stations only answer listeners inside the United States, so Radio Browser cannot keep them. Those stations are listed here, and ÅpenRadio searches this list as well.

- **The list:** `json/stations.json`, served at `https://vpl-labs.github.io/apen/catalog/json/stations.json`.
- **The layout:** the same as Radio Browser's `/json/stations` answer: the same fields, in the same order, with the same kinds of value. Two fields are added at the end of each station: `availability` (for example "US only") and `added` (the date).
- **What goes in:** a station is tested from the United States and from Europe. If it plays from Europe it is submitted to Radio Browser and not listed here. If it plays only from the United States it is listed here.
- **Station numbers:** each `stationuuid` is a UUID, as in Radio Browser, and does not change once given.
