# Colombia — OpenStreetMap places and cities

The named places and the cities of **Colombia** (CO), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 176,401 places in 16 part(s) of this repository
- 64,326 cities, towns, villages and hamlets in 5 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **77 cities**, **1,099 towns** and 63,150 smaller settlements, 64,326 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Aguachica | city | 8.3094 | -73.6037 |
| Agustín Codazzi | city | 10.0375 | -73.2387 |
| Apartadó | city | 7.8849 | -76.6227 |
| Arauca | city | 7.0852 | -70.7578 |
| Armenia | city | 4.5363 | -75.6724 |
| Baranoa | city | 10.7935 | -74.9152 |
| BARANOA | city | 10.7977 | -74.9153 |
| Barrancabermeja | city | 7.0673 | -73.8526 |
| Barranquilla | city | 10.9939 | -74.7926 |
| Bello | city | 6.3350 | -75.5583 |
| Bogotá | city | 4.6534 | -74.0836 |
| Bosconia | city | 9.9730 | -73.8861 |
| Bucaramanga | city | 7.1275 | -73.1191 |
| Buenaventura | city | 3.8882 | -77.0738 |
| Cali | city | 3.4520 | -76.5325 |
| Cartagena de Indias | city | 10.4266 | -75.5442 |
| Cartago | city | 4.7466 | -75.9121 |
| Caucasia | city | 7.9878 | -75.1984 |
| Chinácota | city | 7.6084 | -72.6003 |
| Chía | city | 4.8613 | -74.0602 |
| Ciénaga | city | 11.0108 | -74.2516 |
| Corozal | city | 9.3192 | -75.2947 |
| Curumaní | city | 9.1995 | -73.5441 |
| Cúcuta | city | 7.8971 | -72.5080 |
| Duitama | city | 5.8277 | -73.0339 |
| El Banco | city | 9.0049 | -73.9738 |
| El Carmen de Bolívar | city | 9.7169 | -75.1222 |
| Florencia | city | 1.6159 | -75.6143 |
| Fundación | city | 10.5156 | -74.1901 |
| Girardot | city | 4.3046 | -74.8031 |
| Honda | city | 5.2104 | -74.7362 |
| Ibagué | city | 4.4386 | -75.2109 |
| Inírida | city | 3.8650 | -67.9260 |
| Leticia | city | -4.2129 | -69.9426 |
| Magangué | city | 9.2412 | -74.7567 |
| Majagual | city | 8.5416 | -74.6284 |
| Manizales | city | 5.0669 | -75.5067 |
| Medellín | city | 6.2443 | -75.5735 |
| Mitú | city | 1.2587 | -70.2366 |
| Montelíbano | city | 7.9801 | -75.4167 |
| Montería | city | 8.7509 | -75.8787 |
| Neiva | city | 2.9257 | -75.2894 |
| Ocaña | city | 8.2354 | -73.3538 |
| Palmira | city | 3.5308 | -76.2988 |
| Pamplona | city | 7.3764 | -72.6483 |
| Pasto | city | 1.2140 | -77.2785 |
| Pereira | city | 4.8143 | -75.6947 |
| Pitalito | city | 1.8447 | -76.0457 |
| Pitalito | city | 1.8541 | -76.0541 |
| Pivijay | city | 10.4654 | -74.6170 |
| Plato | city | 9.7904 | -74.7820 |
| Popayán | city | 2.4422 | -76.6072 |
| Puerto Ayacucho | city | 5.6552 | -67.6001 |
| Puerto Carreño | city | 6.1909 | -67.4842 |
| Quibdó | city | 5.6913 | -76.6531 |
| Riohacha | city | 11.5449 | -72.9150 |
| Rionegro | city | 6.1536 | -75.3742 |
| San Andrés | city | 12.5830 | -81.6976 |
| San Antero | city | 9.3730 | -75.7595 |
| San José del Guaviare | city | 2.5716 | -72.6427 |

The other 1,116 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
