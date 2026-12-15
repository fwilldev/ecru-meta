# ecru-meta

Model data for Ecru, the desktop AI media studio: editorial picks, short model notes and
content-filter levels. Ecru loads `model-notes.json` on start and at most once a day, checks its
minisign signature (`model-notes.json.sig`, Ecru's updater key) and uses it when its `version` is
newer than the data it has. Edits happen in the Ecru repo and are published here with
`pnpm meta:publish`; do not edit these files by hand, the signature would no longer match.

All information is without guarantee. Content-filter levels are Ecru's own assessment and only
orientation.

Licence: the data is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Initial levels for
image and video models were informed by the Spicy Lab NSFW Filter Tracker (SpicyAPI, CC BY 4.0).
