# Venezuela — OpenStreetMap places and cities

The named places and the cities of **Venezuela** (VE), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 123,928 places in 11 part(s) of this repository
- 38,595 cities, towns, villages and hamlets in 4 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **205 cities**, **1,363 towns** and 37,027 smaller settlements, 38,595 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Acarigua | city | 9.5469 | -69.1907 |
| Acarigua | city | 9.5508 | -69.2033 |
| Achaguas | city | 7.7863 | -68.2228 |
| Altagracia de Orituco | city | 9.8625 | -66.3606 |
| Amuay | city | 11.7734 | -70.2401 |
| Anaco | city | 9.4322 | -64.4668 |
| Arauca | city | 7.0852 | -70.7578 |
| Araure | city | 9.5647 | -69.2381 |
| Araure | city | 9.5832 | -69.2240 |
| Aroa | city | 10.4422 | -68.8978 |
| Bachaquero | city | 9.9644 | -71.1229 |
| Barcelona | city | 10.1326 | -64.6820 |
| Barinas | city | 8.6183 | -70.2274 |
| Barinitas | city | 8.7581 | -70.4093 |
| Barquisimeto | city | 10.0622 | -69.3579 |
| Barquisimeto | city | 10.0774 | -69.3222 |
| Barrancas del Orinoco | city | 8.7015 | -62.1990 |
| Boca de Aroa | city | 10.6973 | -68.3039 |
| Boconó | city | 9.2509 | -70.2533 |
| Bramón | city | 7.6555 | -72.3902 |
| Cabimas | city | 10.3951 | -71.4414 |
| Cabudare | city | 10.0260 | -69.2437 |
| Cagua | city | 10.1797 | -67.4607 |
| Caicara del Orinoco | city | 7.6254 | -66.1613 |
| Caja Seca | city | 9.1526 | -71.0785 |
| Calabozo | city | 8.9208 | -67.4235 |
| Camaguán | city | 8.1091 | -67.6062 |
| Camatagua | city | 9.7913 | -66.9051 |
| Cantaura | city | 9.3000 | -64.3521 |
| Caraballeda | city | 10.6128 | -66.8498 |
| Caracas | city | 10.5061 | -66.9146 |
| Caripito | city | 10.1124 | -63.1034 |
| Carora | city | 10.1695 | -70.0729 |
| Carrizal | city | 10.3520 | -66.9919 |
| Carúpano | city | 10.6494 | -63.2542 |
| Catia La Mar | city | 10.5993 | -67.0145 |
| Caucagua | city | 10.2916 | -66.3756 |
| Charallave | city | 10.2457 | -66.8587 |
| Chichiriviche | city | 10.9331 | -68.2828 |
| Chivacoa | city | 10.1602 | -68.8941 |
| Ciudad Bolivia | city | 8.3527 | -70.5741 |
| Ciudad Bolívar | city | 8.1029 | -63.5470 |
| Ciudad Flamingo | city | 10.9658 | -68.3760 |
| Ciudad Guayana | city | 8.3224 | -62.6897 |
| Ciudad Ojeda | city | 10.2004 | -71.3100 |
| Cocorote | city | 10.3195 | -68.7831 |
| Coloncito | city | 8.3297 | -72.0892 |
| Colonia Tovar | city | 10.4087 | -67.2837 |
| Coro | city | 11.4043 | -69.6602 |
| Coro | city | 11.4056 | -69.6679 |
| Cumaná | city | 10.4496 | -64.1578 |
| Cúa | city | 10.1654 | -66.8865 |
| Duaca | city | 10.2864 | -69.1615 |
| Ejido | city | 8.5481 | -71.2409 |
| Ejido | city | 8.5525 | -71.2409 |
| El Alto de Soapire | city | 10.2762 | -66.7288 |
| El Baúl | city | 8.9603 | -68.2956 |
| El Callao | city | 7.3474 | -61.8332 |
| El Limón | city | 10.2926 | -67.6299 |
| El Manteco | city | 7.3483 | -62.5395 |

The other 1,508 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
