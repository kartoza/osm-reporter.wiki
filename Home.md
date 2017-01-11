How to upload the keywords with the value mapping : 

* Run this script in `inasafe/safe/definitions/exposure_classifications.py`
```
import html
keywords = {}
for elem in generic_structure_classes['classes']:
    osm_downloader = elem['osm_downloader']
    if len(osm_downloader) != 0:
        keywords[elem['key']] = elem['osm_downloader']
print html.escape(str(keywords).replace("'", '"'))

keywords = {}
for elem in generic_road_classes['classes']:
    osm_downloader = elem['osm_downloader']
    if len(osm_downloader) != 0:
        keywords[elem['key']] = elem['osm_downloader']
print html.escape(str(keywords).replace("'", '"'))
```