# The 1086 household figures

Credit the Hull Domesday Project, Professor J. J. N. Palmer, George Slater and the University of Hull, with the conversion by embabel-worlds. The [conversion notes](https://github.com/embabel-worlds/realm-domesday/blob/e2017ab1d03c57fccb87ef873935bd48fff970fb/DATA-LICENSE.md) identify the [Domesday Explorer v1.1 update](https://www.domesdaybook.net/downloads) and describe the data as CC BY-NC-SA. Retain attribution, non-commercial use and ShareAlike for this material. The version number for the author’s contributions does not establish the licence version on an original Hull file.

## What was reproduced

Running [Domesday Destiny’s extractor](https://github.com/Tristan-Hotham/domesday-destiny/blob/7b51c14d4bbd91829fbc42cf11806ed7592d53d4/code/01_extract.py) against [revision e2017ab1d0](https://github.com/embabel-worlds/realm-domesday/tree/e2017ab1d03c57fccb87ef873935bd48fff970fb) reproduced both study files byte for byte. This establishes a reproducible input revision. The exact checkout used at the time was not recorded.

| File | Rows | SHA-256 |
| --- | ---: | --- |
| data/domesday_places.csv | 14,334 | c3692ef870c630018075b18ca78e6cbadfe3bd0d4ed4b374800056765b22c911 |
| data/domesday_parishes.csv | 7,641 | 3fe0af33df4aacfa26642034a16f79d3487953ccc3d02f414c79dba009337b5c |

Of 14,334 places, 13,068 have coordinates. Recalculating from those locations matched all 790 abbey sites on four measures, namely distance to the nearest place, place count within 5 km and household totals within 5 and 10 km. The house list has its own CC BY-SA 4.0 notice. Keep that licence separate from the household evidence.

## Hull catalogue and translation

- [Places database, hull:462](https://digitalcollections.hull.ac.uk/concern/datasets/7s75dc929)
- [Domesday statistics database, hull:465](https://digitalcollections.hull.ac.uk/concern/datasets/fn106z48v)
- [Domesday text translation, hull:461](https://digitalcollections.hull.ac.uk/concern/datasets/h989r385x)
- [Open Domesday’s account of statistics and image rights](https://opendomesday.org/about/)

Some Little Domesday counts depend on parsing text. The tables here do not reproduce the translated entries. Hull identifies the Phillimore translation edited by John Morris and others and revised by Caroline and Frank Thorn. Hull’s text omits Yorkshire for copyright reasons.

The catalogue records checked in 2026 did not display item-specific licence versions. The conversion itself flags the translation licence for confirmation. Do not rely on this study to republish translated passages, manuscript images or the underlying database, or to authorise commercial use.
