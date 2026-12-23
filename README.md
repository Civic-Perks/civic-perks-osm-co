# Colombia — OpenStreetMap places and cities

The named places and the cities of **Colombia** (CO), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 400,181 places in 33 part(s) of this repository
- 64,329 cities, towns, villages and hamlets in 5 file(s) under `cities/`
- 12,228 transport stops and 1,413 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **77 cities**, **1,099 towns** and 63,153 smaller settlements, 64,329 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Aguachica | city | 8.3094 | -73.6037 |
| Agustín Codazzi | city | 10.0375 | -73.2387 |
| Apartadó | city | 7.8849 | -76.6227 |
| Arauca | city | 7.0852 | -70.7578 |
| Armenia | city | 4.5363 | -75.6724 |
| Baranoa | city | 10.7935 | -74.9152 |
| BARANOA | city | 10.7941 | -74.9132 |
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
| Pitalito | city | 1.8508 | -76.0610 |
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
| San Marcos | city | 8.6619 | -75.1308 |
| Santa Cruz de Mompox | city | 9.2415 | -74.4252 |
| Santa Marta | city | 11.2321 | -74.1951 |
| Santa Rosa del Sur | city | 7.9635 | -74.0506 |
| Santiago de Tolú | city | 9.5241 | -75.5842 |
| Sincelejo | city | 9.2973 | -75.3927 |
| Soacha | city | 4.5829 | -74.2122 |
| Sogamoso | city | 5.7148 | -72.9279 |
| Tibú | city | 8.6371 | -72.7345 |
| Tierralta | city | 8.1718 | -76.0601 |
| Tuluá | city | 4.0857 | -76.1973 |
| Tumaco | city | 1.8063 | -78.7650 |
| Tunja | city | 5.5324 | -73.3616 |
| Turbo | city | 8.0953 | -76.7290 |
| Valledupar | city | 10.4652 | -73.2529 |
| Villavicencio | city | 4.1348 | -73.6201 |
| Yopal | city | 5.3357 | -72.3937 |
| Abejorral | town | 5.7914 | -75.4270 |
| Abriaquí | town | 6.6319 | -76.0645 |
| Acacías | town | 3.9887 | -73.7674 |
| Acandí | town | 8.5115 | -77.2791 |
| Acevedo | town | 1.8049 | -75.8898 |
| Acevedo | town | 1.8066 | -75.8897 |
| Achí | town | 8.5690 | -74.5558 |
| Agrado | town | 2.2581 | -75.7712 |
| Agua de Dios | town | 4.3796 | -74.6703 |
| Aguada | town | 6.1624 | -73.5216 |
| Aguadas | town | 5.6131 | -75.4576 |
| Aguas Blancas | town | 10.2245 | -73.4914 |
| Aguazul | town | 5.1708 | -72.5508 |
| Aipe | town | 3.2224 | -75.2400 |
| Albania | town | 1.3290 | -75.8786 |
| Albania | town | 5.7588 | -73.9152 |
| Albania | town | 11.1578 | -72.5992 |
| Albán | town | 4.8765 | -74.4360 |
| Aldana | town | 0.8822 | -77.7003 |
| Alejandría | town | 6.3769 | -75.1412 |
| Algarrobo | town | 10.1914 | -74.0618 |
| Algeciras | town | 2.5212 | -75.3151 |
| Algeciras | town | 2.5247 | -75.3167 |
| Almaguer | town | 1.9143 | -76.8548 |
| Almeida | town | 4.9712 | -73.3788 |
| Altamira | town | 2.0636 | -75.7884 |
| Altamira | town | 2.0644 | -75.7874 |
| Altos del Rosario | town | 8.7921 | -74.1640 |
| Alvarado | town | 4.5672 | -74.9538 |
| Amagá | town | 6.0407 | -75.7031 |
| Amalfi | town | 6.9070 | -75.0736 |
| Ambalema | town | 4.7836 | -74.7644 |
| Anapoima | town | 4.5493 | -74.5359 |
| Ancuya | town | 1.2615 | -77.5148 |
| Andagoya | town | 5.0966 | -76.6948 |
| Andalucía | town | 4.1694 | -76.1671 |
| Andes | town | 5.6556 | -75.8777 |
| Angelópolis | town | 6.1115 | -75.7103 |
| Angostura | town | 6.8858 | -75.3350 |
| Anolaima | town | 4.7616 | -74.4650 |
| Anorí | town | 7.0736 | -75.1466 |
| Anserma | town | 5.2296 | -75.7878 |
| Ansermanuevo | town | 4.7957 | -75.9938 |
| Anzoátegui | town | 4.6312 | -75.0948 |
| Anzá | town | 6.3034 | -75.8541 |
| Apulo | town | 4.5206 | -74.5938 |
| Apía | town | 5.1066 | -75.9425 |
| Aquitania | town | 5.5176 | -72.8832 |
| Aracataca | town | 10.5906 | -74.1877 |
| Aranzazu | town | 5.2711 | -75.4904 |
| Aratoca | town | 6.6946 | -73.0187 |
| Arauquita | town | 7.0295 | -71.4279 |
| Arbeláez | town | 4.2727 | -74.4138 |
| Arboledas | town | 7.6427 | -72.7993 |
| Arboletes | town | 8.8528 | -76.4273 |
| Arcabuco | town | 5.7543 | -73.4364 |
| Arenal | town | 8.4594 | -73.9430 |
| Argelia | town | 2.2568 | -77.2494 |
| Argelia | town | 4.7270 | -76.1213 |
| Argelia | town | 5.7311 | -75.1428 |
| Arjona | town | 10.2535 | -75.3427 |
| Armenia | town | 6.1562 | -75.7870 |
| Armero | town | 5.0300 | -74.8836 |
| Arroyo Grande | town | 10.6560 | -75.3480 |
| Arroyohondo | town | 10.2512 | -75.0190 |
| Astrea | town | 9.4962 | -73.9756 |
| Ataco | town | 3.5912 | -75.3820 |
| Ayapel | town | 8.3117 | -75.1445 |
| Bahía Solano | town | 6.2246 | -77.4034 |
| Balboa | town | 2.0421 | -77.2158 |
| Baraya | town | 3.1522 | -75.0548 |
| Baraya | town | 3.1523 | -75.0527 |
| Barbacoas | town | 1.6741 | -78.1365 |
| Barbosa | town | 5.9326 | -73.6124 |
| Barbosa | town | 6.4370 | -75.3314 |
| Barcelona | town | 4.4274 | -75.7187 |
| Barichara | town | 6.6353 | -73.2225 |
| Barranca de Upía | town | 4.5670 | -72.9638 |
| Barranca de Upía | town | 4.5680 | -72.9651 |
| Barrancas | town | 10.9542 | -72.7889 |
| Barranco de Loba | town | 8.9444 | -74.1058 |
| Barrancominas | town | 3.4942 | -69.8133 |
| Becerril | town | 9.7033 | -73.2786 |
| Belalcázar | town | 2.6448 | -75.9714 |
| Belalcázar | town | 4.9947 | -75.8123 |
| Belmira | town | 6.6068 | -75.6675 |
| Beltrán | town | 4.7993 | -74.7408 |
| Belén | town | 1.5961 | -77.0159 |
| Belén | town | 5.9894 | -72.9133 |
| Belén de Bajirá | town | 7.3722 | -76.7146 |
| Belén de los Andaquíes | town | 1.4164 | -75.8726 |
| Belén de Umbría | town | 5.2009 | -75.8690 |
| Berbeo | town | 5.2261 | -73.1265 |
| Berruecos | town | 1.5032 | -77.1358 |
| Betania | town | 5.7452 | -75.9768 |
| Betania | town | 7.5699 | -73.2353 |
| Betulia | town | 6.1134 | -75.9845 |
| Betulia | town | 6.9006 | -73.2836 |
| Bituima | town | 4.8721 | -74.5392 |
| Bocachica | town | 10.3236 | -75.5811 |
| Bocas de Curundó | town | 5.1344 | -76.9909 |
| Bocas de Satinga | town | 2.3485 | -78.3267 |
| Bochalema | town | 7.6124 | -72.6471 |
| Bojacá | town | 4.7325 | -74.3417 |
| Bolívar | town | 1.8368 | -76.9666 |
| Bolívar | town | 5.9900 | -73.7706 |
| Boyacá | town | 5.4545 | -73.3615 |
| Briceño | town | 5.6909 | -73.9235 |
| Briceño | town | 5.6910 | -73.9234 |
| Briceño | town | 7.1105 | -75.5516 |
| Bruselas | town | 1.7766 | -76.1743 |
| Bucarasica | town | 8.0395 | -72.8670 |
| Buenavista | town | 5.5117 | -73.9431 |
| Buenavista | town | 8.2215 | -75.4807 |
| Buenavista | town | 9.3196 | -74.9746 |
| Buenos Aires | town | 3.0166 | -76.6407 |
| Buesaco | town | 1.3841 | -77.1566 |
| Buga | town | 3.9001 | -76.3020 |
| Bugalagrande | town | 4.2119 | -76.1569 |
| Buriticá | town | 6.7199 | -75.9069 |
| Busbanzá | town | 5.8308 | -72.8839 |
| Busbanzá | town | 5.8308 | -72.8841 |
| Caballococha | town | -3.9068 | -70.5152 |
| Cabecera Corregimental El Diviso | town | 2.3092 | -77.2578 |
| Cabrera | town | 3.9852 | -74.4843 |
| Cabrera | town | 6.5934 | -73.2464 |
| Cabrera | town | 9.3434 | -74.4252 |
| Cabuyaro | town | 4.2888 | -72.7899 |
| Cachipay | town | 4.7311 | -74.4368 |
| Caicedo | town | 6.4059 | -75.9826 |
| Caicedonia | town | 4.3354 | -75.8267 |
| Caimito | town | 8.7906 | -75.1163 |
| Cajamarca | town | 4.4420 | -75.4268 |
| Cajibío | town | 2.6232 | -76.5694 |
| Cajicá | town | 4.9173 | -74.0256 |
| Calamar | town | 1.9608 | -72.6548 |
| Calamar | town | 10.2526 | -74.9147 |
| Calarcá | town | 4.5306 | -75.6406 |
| Caldas | town | 5.5546 | -73.8655 |
| Caldas | town | 6.0919 | -75.6357 |
| Caldono | town | 2.7963 | -76.4836 |
| Calima El Darién | town | 3.9318 | -76.4842 |
| Caloto | town | 3.0337 | -76.4085 |
| Campamento | town | 6.9791 | -75.2964 |
| Campo de la Cruz | town | 10.3801 | -74.8811 |
| Campoalegre | town | 2.6851 | -75.3263 |
| Campoalegre | town | 2.6905 | -75.3254 |
| Campohermoso | town | 5.0315 | -73.1044 |
| Canalete | town | 8.7859 | -76.2400 |
| Candelaria | town | 3.4091 | -76.3474 |
| Candelaria | town | 10.4596 | -74.8803 |
| Cantagallo | town | 7.3780 | -73.9150 |
| Caparrapí | town | 5.3461 | -74.4925 |
| Capitanejo | town | 6.5292 | -72.6983 |
| Caracolí | town | 6.4093 | -74.7567 |
| Caramanta | town | 5.5487 | -75.6444 |
| Carcasi | town | 6.6281 | -72.6264 |
| Carcasí | town | 6.6273 | -72.6261 |
| Carepa | town | 7.7585 | -76.6532 |
| Carlosama | town | 0.8639 | -77.7271 |
| Carmen de Apicalá | town | 4.1478 | -74.7224 |
| Carmen de Carupa | town | 5.3485 | -73.9017 |
| Cartagena del Chairá | town | 1.3345 | -74.8414 |
| Carurú | town | 1.0155 | -71.2961 |
| Casabianca | town | 5.0796 | -75.1209 |
| Casco Urbano | town | 5.8754 | -72.9819 |
| Caserio Paraiso Viejo | town | 2.6118 | -75.2093 |
| Castilla la Nueva | town | 3.8275 | -73.6893 |
| Cañasgordas | town | 6.7520 | -76.0262 |
| Caño del Oro | town | 10.3429 | -75.5453 |
| Cepitá | town | 6.7531 | -72.9734 |
| Cepitá | town | 6.7535 | -72.9733 |
| Cereté | town | 8.8852 | -75.7922 |
| Cerinza | town | 5.9559 | -72.9479 |
| Cerrito | town | 6.8436 | -72.6940 |
| Cerro de San Antonio | town | 10.3270 | -74.8690 |
| Chachagüí | town | 1.3607 | -77.2832 |
| Chaguaní | town | 4.9497 | -74.5948 |
| Chalán | town | 9.5424 | -75.3130 |
| Chaparral | town | 3.7246 | -75.4852 |
| Charalá | town | 6.2858 | -73.1463 |
| Charalá | town | 6.2882 | -73.1483 |
| Charta | town | 7.2808 | -72.9682 |
| Chibolo | town | 10.0269 | -74.6208 |
| Chigorodó | town | 7.6662 | -76.6767 |
| Chima | town | 6.3444 | -73.3727 |
| Chimichagua | town | 9.2577 | -73.8127 |
| Chimá | town | 9.1496 | -75.6291 |
| Chinchiná | town | 4.9830 | -75.6054 |
| Chinú | town | 9.1064 | -75.3989 |
| Chipaque | town | 4.4424 | -74.0449 |
| Chipatá | town | 6.0625 | -73.6372 |
| Chiquinquirá | town | 5.6235 | -73.8209 |
| Chiriguaná | town | 9.3636 | -73.6017 |
| Chiscas | town | 6.5530 | -72.5001 |
| Chiscas | town | 6.5535 | -72.5004 |
| Chita | town | 6.1872 | -72.4729 |
| Chitagá | town | 7.1382 | -72.6648 |
| Chitaraque | town | 6.0280 | -73.4469 |
| Chivatá | town | 5.5573 | -73.2830 |
| Chivor | town | 4.8887 | -73.3695 |
| Choachí | town | 4.5327 | -73.9235 |
| Chocontá | town | 5.1459 | -73.6839 |
| Chámeza | town | 5.2138 | -72.8710 |
| Cicuco | town | 9.2771 | -74.6437 |
| Cimitarra | town | 6.3145 | -73.9497 |
| Circasia | town | 4.6201 | -75.6348 |
| Cisneros | town | 6.5382 | -75.0871 |
| Ciudad Bolívar | town | 5.8500 | -76.0209 |
| Ciudad de Tocancipá | town | 4.9630 | -73.9228 |
| Ciénaga de Oro | town | 8.8747 | -75.6210 |
| Ciénega | town | 5.4097 | -73.2955 |
| Clemencia | town | 10.5684 | -75.3251 |
| Coconuco | town | 2.3417 | -76.4964 |
| Cocorná | town | 6.0580 | -75.1859 |
| Cogua | town | 5.0602 | -73.9762 |
| Colombia | town | 3.3759 | -74.8019 |
| Colosó | town | 9.4941 | -75.3531 |
| Colón | town | 1.1895 | -76.9725 |
| Concepción | town | 6.3953 | -75.2593 |
| Concepción | town | 6.7683 | -72.6945 |
| Concordia | town | 6.0458 | -75.9074 |
| Concordia | town | 10.2588 | -74.8341 |
| Condoto | town | 5.0922 | -76.6514 |
| Confines | town | 6.3560 | -73.2409 |
| Consacá | town | 1.2083 | -77.4656 |
| Contadero | town | 0.9083 | -77.5474 |
| Contratación | town | 6.2907 | -73.4746 |
| Convención | town | 8.4663 | -73.3362 |
| Copacabana | town | 6.3461 | -75.5080 |
| Coper | town | 5.4749 | -74.0456 |
| Corinto | town | 3.1734 | -76.2600 |
| Coromoro | town | 6.2947 | -73.0412 |
| Coromoro | town | 6.2956 | -73.0407 |
| Corrales | town | 5.8298 | -72.8439 |
| Corregimiento de Cincelada | town | 6.2393 | -73.0781 |
| CORREGIMIENTO DE LA MELVA | town | 4.2494 | -75.8874 |
| Corregimiento de Pangote | town | 6.7688 | -72.7845 |
| Corregimiento El Mango | town | 2.3327 | -77.2343 |
| Cota | town | 4.8084 | -74.1037 |
| Cotorra | town | 9.0401 | -75.7864 |
| Covarachía | town | 6.5009 | -72.7383 |
| Coveñas | town | 9.4018 | -75.6787 |
| Cravo Norte | town | 6.2992 | -70.2065 |
| Cuadrante 13-11 | town | 3.7113 | -73.2424 |
| Cubarral | town | 3.7943 | -73.8390 |
| Cubará | town | 7.0020 | -72.1089 |
| Cucaita | town | 5.5431 | -73.4548 |
| Cucunubá | town | 5.2503 | -73.7665 |
| Cumaral | town | 4.2712 | -73.4878 |
| Cumaribo | town | 4.4471 | -69.7976 |
| Cumbal | town | 0.9092 | -77.7889 |
| Cumbitara | town | 1.6474 | -77.5781 |
| Cunday | town | 4.0607 | -74.6919 |
| Curillo | town | 1.0327 | -75.9194 |
| Curití | town | 6.6067 | -73.0692 |
| Currulao | town | 7.9970 | -76.6361 |
| Cuítiva | town | 5.5803 | -72.9662 |
| Cáceres | town | 7.5771 | -75.3514 |
| Cáchira | town | 7.7419 | -73.0485 |
| Cáqueza | town | 4.4057 | -73.9459 |
| Cómbita | town | 5.6337 | -73.3243 |
| Córdoba | town | 0.8541 | -77.5183 |
| Córdoba Tetón | town | 9.5869 | -74.8270 |
| Dabeiba | town | 7.0015 | -76.2666 |
| Dagua | town | 3.6582 | -76.6894 |
| Dibulla | town | 11.2722 | -73.3114 |
| Distracción | town | 10.8994 | -72.8876 |
| Docordó | town | 4.2580 | -77.3647 |
| Donmatías | town | 6.4863 | -75.3946 |
| Dosquebradas | town | 4.8340 | -75.6713 |
| Ebéjico | town | 6.3265 | -75.7685 |
| El Amparo | town | 7.1014 | -70.7566 |
| El Bagre | town | 7.5990 | -74.8046 |
| El Bordo | town | 2.1123 | -76.9863 |
| El Calvario | town | 4.3518 | -73.7147 |
| El Carmen | town | 8.5108 | -73.4468 |
| El Carmen de Chucurí | town | 6.6987 | -73.5116 |
| El Carmen de Viboral | town | 6.0833 | -75.3354 |
| El Castillo | town | 3.5648 | -73.7943 |
| El Cerrito | town | 3.6829 | -76.3071 |
| El Charco | town | 2.4798 | -78.1108 |
| El Cocuy | town | 6.4077 | -72.4458 |
| El Colegio | town | 4.5803 | -74.4424 |
| El Copey | town | 10.1492 | -73.9612 |
| El Difícil | town | 9.8483 | -74.2357 |
| El Doncello | town | 1.6816 | -75.2845 |
| El Dorado | town | 3.7393 | -73.8350 |
| El Espinal | town | 4.1503 | -74.8846 |
| El Espino | town | 6.4826 | -72.4952 |
| El Guacamayo | town | 6.2453 | -73.4976 |
| El Guamo | town | 10.0313 | -74.9754 |
| El Molino | town | 10.6523 | -72.9216 |
| El Pajaro | town | 11.7100 | -72.6750 |
| El Paso | town | 9.6590 | -73.7505 |
| El Paujíl | town | 1.5716 | -75.3270 |
| El Peñol | town | 1.4539 | -77.4400 |
| El Peñol | town | 6.2188 | -75.2432 |
| El Peñón | town | 5.2482 | -74.2894 |
| El Peñón | town | 6.0558 | -73.8150 |
| El Peñón | town | 8.9894 | -73.9478 |
| El Piñal | town | 9.4640 | -75.2135 |
| El Piñón | town | 10.4043 | -74.8243 |
| El Plateado | town | 2.4646 | -77.2404 |
| El Playón | town | 7.4709 | -73.2033 |
| el porvenir | town | 5.9953 | -73.9793 |
| El Remolino | town | 1.6753 | -77.3305 |
| El Retiro | town | 6.0573 | -75.5026 |
| El Retorno | town | 2.3305 | -72.6264 |
| El Retén | town | 10.6121 | -74.2695 |
| El Roble | town | 9.1038 | -75.1953 |
| El Rosal | town | 4.8518 | -74.2621 |
| El Rosario | town | 1.7426 | -77.3350 |
| El Santuario | town | 6.1395 | -75.2656 |
| El Tablón de Gómez | town | 1.4272 | -77.0976 |
| El Tambo | town | 1.4093 | -77.3923 |
| El Tambo | town | 2.4512 | -76.8117 |
| El Tarra | town | 8.5750 | -73.0940 |
| El Zulia | town | 7.9312 | -72.6011 |
| El Águila | town | 4.9078 | -76.0422 |
| Elías | town | 2.0136 | -75.9392 |
| Encino | town | 6.1378 | -73.0985 |
| Encino | town | 6.1378 | -73.0988 |
| Enciso | town | 6.6682 | -72.6993 |
| Enciso | town | 6.6683 | -72.6993 |
| Entrerríos | town | 6.5674 | -75.5171 |
| Envigado | town | 6.1701 | -75.5874 |
| Facatativá | town | 4.8097 | -74.3542 |
| Falan | town | 5.1240 | -74.9516 |
| Filadelfia | town | 5.2964 | -75.5622 |
| Filandia | town | 4.6751 | -75.6580 |
| Firavitoba | town | 5.6692 | -72.9934 |
| Flandes | town | 4.2865 | -74.8137 |
| Florencia | town | 1.6830 | -77.0727 |
| Floresta | town | 5.8598 | -72.9188 |
| Florida | town | 3.3256 | -76.2370 |
| Floridablanca | town | 7.0626 | -73.0859 |
| Florián | town | 5.8024 | -73.9709 |
| Florián | town | 5.8045 | -73.9716 |
| Fonseca | town | 10.8862 | -72.8380 |
| Fortul | town | 6.7928 | -71.7744 |
| Fosca | town | 4.3389 | -73.9385 |
| Fredonia | town | 5.9271 | -75.6718 |
| Fresno | town | 5.1517 | -75.0366 |
| Frontino | town | 6.7722 | -76.1312 |
| Fuente de Oro | town | 3.4640 | -73.6214 |
| Funes | town | 0.9987 | -77.4485 |
| Funza | town | 4.7177 | -74.2031 |
| Fusagasugá | town | 4.3445 | -74.3698 |
| Fómeque | town | 4.4871 | -73.8935 |
| Fúquene | town | 5.4044 | -73.7961 |
| Gachalá | town | 4.6924 | -73.5211 |
| Gachancipá | town | 4.9920 | -73.8721 |
| Gachantivá | town | 5.7516 | -73.5483 |
| Gachetá | town | 4.8166 | -73.6376 |
| Galapa | town | 10.8994 | -74.8864 |
| Galeras | town | 9.1609 | -75.0479 |
| Galán | town | 6.6379 | -73.2875 |
| Gama | town | 4.7635 | -73.6099 |
| Gamarra | town | 8.3232 | -73.7438 |
| Garagoa | town | 5.0822 | -73.3643 |
| Garzón | town | 2.1960 | -75.6275 |
| Gigante | town | 2.3882 | -75.5469 |
| Ginebra | town | 3.7237 | -76.2688 |
| Giraldo | town | 6.6805 | -75.9534 |
| Girardota | town | 6.3774 | -75.4460 |
| Girón | town | 7.0691 | -73.1700 |
| Gramalote | town | 7.9155 | -72.7866 |
| Granada | town | 3.5483 | -73.7051 |
| Granada | town | 4.5203 | -74.3521 |
| Granada | town | 6.1443 | -75.1844 |
| Guaca | town | 6.8761 | -72.8558 |
| Guacamayas | town | 6.4599 | -72.5012 |
| Guacarí | town | 3.7630 | -76.3345 |
| Guachavés | town | 1.2227 | -77.6770 |
| Guachené | town | 3.1323 | -76.3916 |
| Guachetá | town | 5.3851 | -73.6859 |
| Guachucal | town | 0.9573 | -77.7334 |
| Guadalupe | town | 2.0249 | -75.7564 |
| Guadalupe | town | 6.8150 | -75.2404 |
| Guaduas | town | 5.0675 | -74.5951 |
| Guaitarilla | town | 1.1305 | -77.5483 |
| Gualmatán | town | 0.9200 | -77.5661 |
| Guamal | town | 3.8773 | -73.7701 |
| Guamal | town | 9.1440 | -74.2237 |
| Guamo | town | 4.0304 | -74.9679 |
| Guapi | town | 2.5708 | -77.8826 |
| Guapotá | town | 6.3083 | -73.3212 |
| Guaranda | town | 8.4675 | -74.5358 |
| Guarne | town | 6.2800 | -75.4427 |
| Guasca | town | 4.8664 | -73.8777 |
| Guatapé | town | 6.2342 | -75.1617 |
| Guataquí | town | 4.5182 | -74.7900 |
| Guatavita | town | 4.9344 | -73.8353 |
| Guateque | town | 5.0063 | -73.4731 |
| Guavatá | town | 5.9543 | -73.6998 |
| Guayabal de Síquima | town | 4.8783 | -74.4676 |
| Guayabetal | town | 4.2163 | -73.8154 |
| Guayatá | town | 4.9648 | -73.4907 |
| Gutiérrez | town | 4.2546 | -74.0032 |
| Guática | town | 5.3156 | -75.8008 |
| Gámbita | town | 5.9459 | -73.3453 |
| Génova | town | 1.6428 | -77.0190 |
| Gómez Plata | town | 6.6815 | -75.2194 |
| Güepsa | town | 6.0254 | -73.5725 |
| Güicán | town | 6.4617 | -72.4120 |
| Hacarí | town | 8.3209 | -73.1453 |
| Hatillo de Loba | town | 8.9566 | -74.0770 |
| Hato | town | 6.5426 | -73.3078 |
| Hato | town | 6.5436 | -73.3087 |
| Hato Corozal | town | 6.1535 | -71.7686 |
| Hatonuevo | town | 11.0676 | -72.7601 |
| Heliconia | town | 6.2076 | -75.7340 |
| Herrán | town | 7.5069 | -72.4832 |
| Herveo | town | 5.0801 | -75.1762 |
| Hispania | town | 5.7995 | -75.9074 |
| Hobo | town | 2.5807 | -75.4474 |
| Hobo | town | 2.5811 | -75.4495 |
| Icononzo | town | 4.1776 | -74.5331 |
| Iles | town | 0.9698 | -77.5202 |
| Imués | town | 1.0555 | -77.4958 |
| Inzá | town | 2.5500 | -76.0644 |
| Ipiales | town | 0.8236 | -77.6349 |
| Isla Ratón | town | 5.0694 | -67.8130 |
| Isnos | town | 1.9301 | -76.2150 |
| Isnos Huila | town | 1.9287 | -76.2171 |
| Istmina | town | 5.1593 | -76.6855 |
| Itagüí | town | 6.1724 | -75.6093 |
| Ituango | town | 7.1723 | -75.7641 |
| Iza | town | 5.6123 | -72.9795 |
| Jambaló | town | 2.7777 | -76.3244 |
| Jamundí | town | 3.2616 | -76.5409 |
| Jardín | town | 5.5991 | -75.8192 |
| Jenesano | town | 5.3854 | -73.3644 |
| Jericó | town | 5.7915 | -75.7862 |
| Jericó | town | 6.1464 | -72.5704 |
| Jerusalén | town | 4.5624 | -74.6942 |
| Jesús María | town | 5.8766 | -73.7828 |
| Juan de Acosta | town | 10.8292 | -75.0347 |
| Junín | town | 4.7902 | -73.6632 |
| Juradó | town | 7.1032 | -77.7623 |
| La Apartada | town | 8.0485 | -75.3337 |
| La Argentina | town | 2.1986 | -75.9791 |
| La Belleza | town | 5.8588 | -73.9658 |
| La Calera | town | 4.7236 | -73.9689 |
| La Capilla | town | 5.0958 | -73.4447 |
| La Castellana | town | 0.9315 | -76.7035 |
| La Ceja | town | 6.0309 | -75.4316 |
| La Chorrera | town | -1.4420 | -72.7889 |
| La Cruz | town | 1.6003 | -76.9712 |
| La Cumbre | town | 3.6506 | -76.5699 |
| La Dorada | town | 0.3438 | -76.9110 |
| La Dorada | town | 5.4458 | -74.6619 |
| La Estrella | town | 6.1577 | -75.6434 |
| La Florida | town | 1.2986 | -77.4045 |
| La Gabarra | town | 8.9993 | -72.8980 |
| La Gloria | town | 8.6183 | -73.8014 |
| La Hormiga | town | 0.4251 | -76.9037 |
| La Jagua de Ibirico | town | 9.5614 | -73.3328 |
| La Jagua del Pilar | town | 10.5102 | -73.0710 |
| La Llanada | town | 1.4727 | -77.5802 |
| La Loma | town | 9.6191 | -73.5974 |
| La Macarena | town | 2.1834 | -73.7858 |
| La Merced | town | 5.3991 | -75.5478 |
| La Mesa | town | 4.6323 | -74.4634 |
| La Montañita | town | 1.4817 | -75.4356 |
| La Mulata | town | 7.9749 | -72.4355 |
| La Mulata | town | 7.9775 | -72.4371 |
| La Palma | town | 5.3606 | -74.3905 |
| La Paz | town | 6.1786 | -73.5896 |
| La Paz | town | 10.3866 | -73.1710 |
| La Paz | town | 11.7825 | -72.4002 |
| La Pedrera | town | -1.3183 | -69.5864 |
| La Peña | town | 5.1977 | -74.3941 |
| La Pintada | town | 5.7466 | -75.6054 |
| La Plata | town | 2.3894 | -75.8926 |
| La Playa | town | 11.0328 | -74.8661 |
| La Playa de Belén | town | 8.2137 | -73.2382 |
| La Primavera | town | 5.4905 | -70.4098 |
| La Punta | town | 4.7960 | -74.2071 |
| La Rinconada | town | 9.2326 | -74.4985 |
| La Salina | town | 6.1285 | -72.3342 |
| La Sierra | town | 2.1764 | -76.7635 |
| La Tebaida | town | 4.4512 | -75.7887 |
| La Tola | town | 2.3996 | -78.1883 |
| La Union Cabecera | town | 8.9389 | -74.4928 |
| La Unión | town | 1.5990 | -77.1306 |
| La Unión | town | 4.5319 | -76.1032 |
| La Unión | town | 5.9738 | -75.3613 |
| La Unión | town | 8.8518 | -75.2805 |
| La Unión Peneya | town | 1.2804 | -75.2044 |
| La Uvita | town | 6.3181 | -72.5603 |
| La Vega | town | 2.0014 | -76.7773 |
| La Vega | town | 4.9972 | -74.3375 |
| La Vega | town | 4.9997 | -74.3395 |
| La Victoria | town | 4.5232 | -76.0358 |
| La Victoria | town | 5.5235 | -74.2347 |
| La Victoria | town | 7.0336 | -71.4369 |
| La Virginia | town | 4.8996 | -75.8826 |
| Labateca | town | 7.2991 | -72.4958 |
| Labranzagrande | town | 5.5629 | -72.5780 |
| Landázuri | town | 6.2205 | -73.8114 |
| Lebrija | town | 7.1138 | -73.2174 |
| Leiva | town | 1.9356 | -77.3068 |
| Lejanías | town | 3.5265 | -74.0226 |
| Lenguazaque | town | 5.3072 | -73.7141 |
| Leticia | town | -4.2099 | -69.9380 |
| Libertad | town | 9.8971 | -75.5737 |
| Liborina | town | 6.6781 | -75.8112 |
| Linares | town | 1.3517 | -77.5235 |
| Llorente | town | 1.3917 | -78.5218 |
| Loma de Simon | town | 9.2264 | -74.4640 |
| Lorica | town | 9.2395 | -75.8140 |
| Los Córdobas | town | 8.8941 | -76.3553 |
| Los Palmitos | town | 9.3805 | -75.2681 |
| Los Patios | town | 7.8342 | -72.5059 |
| Los Santos | town | 6.7559 | -73.1018 |
| Lourdes | town | 7.9444 | -72.8335 |
| Luruaco | town | 10.6104 | -75.1428 |
| Luruaco | town | 10.6109 | -75.1422 |
| Lérida | town | 4.8610 | -74.9109 |
| Líbano | town | 4.9229 | -75.0648 |
| López de Micay | town | 2.8476 | -77.2478 |
| Macanal | town | 4.9723 | -73.3200 |
| Macaravita | town | 6.5062 | -72.5929 |
| Maceo | town | 6.5535 | -74.7878 |
| Machetá | town | 5.0819 | -73.6066 |
| Madrid | town | 4.7367 | -74.2655 |
| Magüí Payán | town | 1.7666 | -78.1836 |
| Mahates | town | 10.2343 | -75.1869 |
| Maicao | town | 11.3773 | -72.2388 |
| Malambo | town | 10.8653 | -74.7746 |
| Manatí | town | 10.4470 | -74.9594 |
| Manaure | town | 11.7771 | -72.4469 |
| Manaure Balcón del Cesar | town | 10.3910 | -73.0271 |
| Manta | town | 5.0087 | -73.5391 |
| Manzanares | town | 5.2532 | -75.1544 |
| Maní | town | 4.8182 | -72.2804 |
| Mapiripán | town | 2.8934 | -72.1320 |
| Mariangola | town | 10.1824 | -73.5866 |
| Marinilla | town | 6.1736 | -75.3346 |
| Maripí | town | 5.5504 | -74.0034 |
| Mariquita | town | 5.1974 | -74.8940 |
| Marmato | town | 5.4754 | -75.5988 |
| Maroa | town | 2.7178 | -67.5585 |
| Marquetalia | town | 5.2966 | -75.0546 |
| Marsella | town | 4.9368 | -75.7390 |
| Marulanda | town | 5.2841 | -75.2606 |
| María la Baja | town | 9.9840 | -75.3020 |
| Matanza | town | 7.3231 | -73.0156 |
| Mayapo | town | 11.6479 | -72.7826 |
| Medialuna | town | 10.5134 | -74.5037 |
| Medina | town | 4.5106 | -73.3507 |
| Melgar | town | 4.2040 | -74.6429 |
| Mercaderes | town | 1.8004 | -77.1659 |
| Mesetas | town | 3.3840 | -74.0439 |
| Milán | town | 1.2901 | -75.5076 |
| Miraflores | town | 1.3369 | -71.9515 |
| Miraflores | town | 5.1955 | -73.1440 |
| Miranda | town | 3.2511 | -76.2292 |
| Mistrató | town | 5.2958 | -75.8826 |
| Mocoa | town | 1.1466 | -76.6482 |
| Mogotes | town | 6.4771 | -72.9707 |
| Molagavita | town | 6.6737 | -72.8091 |
| Molagavita | town | 6.6741 | -72.8093 |
| Momil | town | 9.2378 | -75.6764 |
| Mongua | town | 5.7553 | -72.7983 |
| Monguí | town | 5.7222 | -72.8494 |
| Moniquirá | town | 5.8763 | -73.5732 |
| Montebello | town | 5.9459 | -75.5247 |
| Montecristo | town | 8.2956 | -74.4739 |
| Montenegro | town | 4.5664 | -75.7507 |
| Monterrey | town | 4.8763 | -72.8969 |
| Morales | town | 2.7561 | -76.6299 |
| Morales | town | 8.2764 | -73.8680 |
| Morelia | town | 1.4875 | -75.7249 |
| Morroa | town | 9.3344 | -75.3054 |
| Mosquera | town | 2.5079 | -78.4517 |
| Mosquera | town | 4.7002 | -74.2385 |
| Motavita | town | 5.5763 | -73.3674 |
| Moñitos | town | 9.2460 | -76.1316 |
| MUNICIPIO DE BELEN NARIÑO | town | 1.5958 | -77.0164 |
| Municipio de El Playon | town | 7.4707 | -73.2028 |
| Murillo | town | 4.8746 | -75.1711 |
| Murindó | town | 6.9782 | -76.8192 |
| Musichi | town | 11.7277 | -72.5466 |
| Mutatá | town | 7.2441 | -76.4365 |
| Mutiscua | town | 7.3009 | -72.7467 |
| Muzo | town | 5.5321 | -74.1028 |
| Málaga | town | 6.6997 | -72.7325 |
| Nariño | town | 1.2907 | -77.3579 |
| Nariño | town | 4.3981 | -74.8279 |
| Nariño | town | 5.6092 | -75.1762 |
| Natagaima | town | 3.6242 | -75.0931 |
| Nechí | town | 8.0938 | -74.7752 |
| Necoclí | town | 8.4243 | -76.7840 |
| Neira | town | 5.1674 | -75.5210 |
| Nemocón | town | 5.0674 | -73.8770 |
| Nilo | town | 4.3066 | -74.6198 |
| Nimaima | town | 5.1254 | -74.3854 |
| Nobsa | town | 5.7706 | -72.9398 |
| Nocaima | town | 5.0698 | -74.3775 |
| Norcasia | town | 5.5759 | -74.8882 |
| Nueva Granada | town | 9.8018 | -74.3924 |
| Nuevo Colón | town | 5.3550 | -73.4572 |
| Nunchía | town | 5.6381 | -72.1947 |
| Nuquí | town | 5.7074 | -77.2711 |
| Nátaga | town | 2.5459 | -75.8092 |
| Ocamonte | town | 6.3407 | -73.1220 |
| Oiba | town | 6.2642 | -73.2988 |
| Oicatá | town | 5.5944 | -73.3081 |
| Olaya | town | 6.6282 | -75.8123 |
| Onzaga | town | 6.3439 | -72.8166 |
| Onzaga | town | 6.3441 | -72.8164 |
| Oporapa | town | 2.0236 | -75.9951 |
| Orito | town | 0.6686 | -76.8749 |
| Orocué | town | 4.7895 | -71.3406 |
| Ortega | town | 3.9340 | -75.2213 |
| Ospina | town | 1.0587 | -77.5657 |
| Otanche | town | 5.6600 | -74.1817 |
| Ovejas | town | 9.5267 | -75.2294 |
| Pachavita | town | 5.1405 | -73.3982 |
| Pacho | town | 5.1291 | -74.1590 |
| Pacho | town | 5.1302 | -74.1583 |
| Paicol | town | 2.4487 | -75.7747 |
| Pailitas | town | 8.9590 | -73.6217 |
| Paimadó | town | 5.4838 | -76.7396 |
| Paime | town | 5.3708 | -74.1528 |
| Paipa | town | 5.7813 | -73.1176 |
| Paispamba | town | 2.2541 | -76.6150 |
| Pajarito | town | 5.2932 | -72.7028 |
| Palermo | town | 2.8897 | -75.4347 |
| Palestina | town | 1.7229 | -76.1312 |
| Palestina | town | 5.0204 | -75.6223 |
| Palmar | town | 6.5386 | -73.2917 |
| Palmar de Varela | town | 10.7410 | -74.7534 |
| Palmas del Socorro | town | 6.4066 | -73.2879 |
| Palocabildo | town | 5.1220 | -75.0222 |
| Pandi | town | 4.1922 | -74.4860 |
| Panqueba | town | 6.4427 | -72.4590 |
| Paraiso Nuevo | town | 2.6067 | -75.2149 |
| Paratebueno | town | 4.3765 | -73.2125 |
| Pasacaballos | town | 10.2860 | -75.5182 |
| Pasca | town | 4.3078 | -74.3002 |
| Pauna | town | 5.6565 | -73.9789 |
| Pauna | town | 5.6574 | -73.9789 |
| Paya | town | 5.6250 | -72.4234 |
| Paz de Ariporo | town | 5.8815 | -71.8929 |
| Paz de Río | town | 5.9853 | -72.7491 |
| Pedraza | town | 10.1902 | -74.9142 |
| Pelaya | town | 8.6877 | -73.6643 |
| Pensilvania | town | 5.3834 | -75.1610 |
| Peque | town | 7.0216 | -75.9095 |
| Pesca | town | 5.5583 | -73.0515 |
| Peñoncito | town | 9.2746 | -74.4662 |
| Piamonte | town | 1.1185 | -76.3265 |
| Pichinde | town | 3.4382 | -76.6154 |
| Pichindé | town | 3.4377 | -76.6151 |
| Piedecuesta | town | 6.9875 | -73.0504 |
| Piedras | town | 4.5430 | -74.8789 |
| Piendamó | town | 2.6404 | -76.5326 |
| Pijiño del Carmen | town | 9.3304 | -74.4535 |
| Pinchote | town | 6.5323 | -73.1732 |
| Pinillos | town | 8.9153 | -74.4621 |
| Piojó | town | 10.7484 | -75.1082 |
| Pisba | town | 5.7198 | -72.4859 |
| Pital | town | 2.2662 | -75.8054 |
| Pizarro | town | 4.9538 | -77.3668 |
| Planadas | town | 3.1974 | -75.6446 |
| Planeta Rica | town | 8.4077 | -75.5841 |
| Policarpa | town | 1.6287 | -77.4595 |
| Polonuevo | town | 10.7778 | -74.8537 |
| Ponedera | town | 10.6396 | -74.7502 |
| Pore | town | 5.7275 | -71.9928 |
| Potosí | town | 0.8072 | -77.5730 |
| Pradera | town | 3.4197 | -76.2424 |
| Providencia | town | 1.2392 | -77.5974 |
| Pueblito Los Andes | town | 9.5807 | -74.3543 |
| Pueblo Bello | town | 10.4119 | -73.5910 |
| Pueblo Nuevo | town | 8.5009 | -75.5080 |
| Pueblo Rico | town | 5.2216 | -76.0302 |
| Pueblorrico | town | 5.7908 | -75.8419 |
| Puebloviejo | town | 10.9939 | -74.2828 |
| Puente Nacional | town | 5.8771 | -73.6791 |
| Puerres | town | 0.8856 | -77.5019 |
| Puerto Alegría | town | -1.0049 | -74.0136 |
| Puerto Arica | town | -2.1476 | -71.7540 |
| Puerto Asís | town | 0.4980 | -76.4951 |
| Puerto Berrío | town | 6.4899 | -74.4021 |
| Puerto Boyacá | town | 5.9756 | -74.5883 |
| Puerto Caicedo | town | 0.6842 | -76.6044 |
| Puerto Colombia | town | 10.9891 | -74.9554 |
| Puerto Concordia | town | 2.6236 | -72.7586 |
| Puerto El Carmen de Putumayo | town | 0.1168 | -75.8650 |
| Puerto Escondido | town | 9.0143 | -76.2626 |
| Puerto Gaitán | town | 4.3121 | -72.0829 |
| Puerto Guzmán | town | 0.9649 | -76.4078 |
| Puerto Jordán | town | 6.6890 | -71.3434 |
| Puerto Leguízamo | town | -0.1950 | -74.7807 |
| Puerto Libertador | town | 7.8900 | -75.6696 |
| Puerto Lleras | town | 3.2697 | -73.3756 |
| Puerto Lopez | town | 4.0879 | -72.9599 |
| Puerto López | town | 4.0850 | -72.9585 |
| Puerto Nare | town | 6.1877 | -74.5829 |
| Puerto Nariño | town | -3.7799 | -70.3640 |
| Puerto Nariño | town | -3.7799 | -70.3637 |
| Puerto Parra | town | 6.6515 | -74.0564 |
| Puerto Páez | town | 6.2161 | -67.4499 |
| Puerto Páez | town | 6.2179 | -67.4501 |
| Puerto Rico | town | 1.9094 | -75.1531 |
| Puerto Rico | town | 2.9402 | -73.2051 |
| Puerto Rondón | town | 6.2777 | -71.1000 |
| Puerto Salgar | town | 5.4637 | -74.6501 |
| Puerto Santander | town | 8.3547 | -72.4146 |
| Puerto Tejada | town | 3.2289 | -76.4192 |
| Puerto Triunfo | town | 5.8689 | -74.6408 |
| Puerto Wilches | town | 7.3480 | -73.8980 |
| Pulí | town | 4.6809 | -74.7135 |
| Pupiales | town | 0.8708 | -77.6419 |
| Purificación | town | 3.8582 | -74.9308 |
| Purísima | town | 9.2375 | -75.7236 |
| Pácora | town | 5.5272 | -75.4594 |
| Páez | town | 5.1020 | -73.0522 |
| Quetame | town | 4.3307 | -73.8629 |
| Quimbaya | town | 4.6224 | -75.7631 |
| Quinchía | town | 5.3376 | -75.7295 |
| Quipile | town | 4.7439 | -74.5337 |
| Quípama | town | 5.5230 | -74.1813 |
| Ragonvalia | town | 7.5779 | -72.4766 |
| Ramiriquí | town | 5.4005 | -73.3359 |
| Recetor | town | 5.2298 | -72.7602 |
| Regidor | town | 8.6651 | -73.8225 |
| Remedios | town | 7.0285 | -74.6952 |
| Remolino | town | 10.7020 | -74.7170 |
| Remolino del Caguán | town | 0.5888 | -74.4046 |
| Repelón | town | 10.4950 | -75.1245 |
| Restrepo | town | 4.2597 | -73.5655 |
| Ricaurte | town | 1.2132 | -77.9945 |
| Ricaurte | town | 4.2777 | -74.7718 |
| Rionegro | town | 7.2646 | -73.1503 |
| Riosucio | town | 5.4210 | -75.7031 |
| Riosucio | town | 7.4366 | -77.1123 |
| Risaralda | town | 5.1635 | -75.7674 |
| Rivera | town | 2.7776 | -75.2572 |
| Roldanillo | town | 4.4091 | -76.1544 |
| Roncesvalles | town | 4.0111 | -75.6052 |
| Rondón | town | 5.3582 | -73.2083 |
| Rosas | town | 2.2621 | -76.7393 |
| Rovira | town | 4.2393 | -75.2400 |
| Rozo | town | 3.6148 | -76.3860 |
| Río Viejo | town | 8.5870 | -73.8389 |
| Sabana de Torres | town | 7.3939 | -73.4999 |
| Sabanagrande | town | 10.7896 | -74.7559 |
| Sabanalarga | town | 4.8564 | -73.0391 |
| Sabanalarga | town | 6.8487 | -75.8166 |
| Sabanalarga | town | 10.6307 | -74.9209 |
| Sabaneta | town | 6.1515 | -75.6154 |
| Saboyá | town | 5.6970 | -73.7657 |
| Saco | town | 10.8044 | -75.0846 |
| Sahagún | town | 8.9473 | -75.4435 |
| Saladoblanco | town | 1.9936 | -76.0446 |
| Salahonda (Francisco Pizarro) | town | 2.0399 | -78.6581 |
| Salamina | town | 5.4078 | -75.4881 |
| Salamina | town | 10.4903 | -74.7938 |
| Salazar de Las Palmas | town | 7.7730 | -72.8121 |
| Saldaña | town | 3.9293 | -75.0148 |
| Salento | town | 4.6373 | -75.5698 |
| Salgar | town | 5.9631 | -75.9791 |
| Samacá | town | 5.4918 | -73.4853 |
| Samaniego | town | 1.3390 | -77.5934 |
| Samaná | town | 5.4128 | -74.9920 |
| Sampués | town | 9.1846 | -75.3802 |
| San Agustín | town | 1.8795 | -76.2681 |
| San Agustín | town | 1.8821 | -76.2729 |
| San Alberto | town | 7.7611 | -73.3933 |
| San Andres | town | 3.0481 | -75.0156 |
| San Andrés | town | 6.8101 | -72.8506 |
| San Andrés de Cuerquia | town | 6.9149 | -75.6764 |
| San Andrés de Sotavento | town | 9.1458 | -75.5091 |
| San Antonio | town | 3.9142 | -75.4794 |
| San Antonio de Palmito | town | 9.3318 | -75.5423 |
| San Antonio de Pescado | town | 2.0709 | -75.6836 |
| San Antonio de Pescado | town | 2.0720 | -75.6827 |
| San Antonio del Estrecho | town | -2.4503 | -72.6685 |
| San Antonio del Tequendama | town | 4.6161 | -74.3517 |
| San Benito | town | 6.1253 | -73.5097 |
| San Benito | town | 6.1268 | -73.5092 |
| San Benito Abad | town | 8.9294 | -75.0269 |
| San Bernardo | town | 1.5159 | -77.0458 |
| San Bernardo | town | 4.1783 | -74.4223 |
| San Bernardo | town | 8.6769 | -73.7264 |
| San Bernardo del Viento | town | 9.3532 | -75.9537 |
| San Calixto | town | 8.4029 | -73.2076 |
| San Carlos | town | 6.1887 | -74.9921 |
| San Carlos | town | 8.7962 | -75.6996 |
| San Carlos de Guaroa | town | 3.7109 | -73.2445 |
| San Carlos de Río Negro | town | 1.9232 | -67.0607 |
| San Cayetano | town | 5.3333 | -74.0242 |
| San Cayetano | town | 7.8775 | -72.6244 |
| San Cristóbal | town | 10.3940 | -75.0651 |
| San Diego | town | 10.3326 | -73.1797 |
| San Eduardo | town | 5.2235 | -73.0772 |
| San Estanislao | town | 10.3992 | -75.1506 |
| San Fernando | town | 9.2121 | -74.3216 |
| San Fernando de Atabapo | town | 4.0421 | -67.6946 |
| San Francisco | town | 1.1749 | -76.8789 |
| San Francisco | town | 4.9749 | -74.2896 |
| San Francisco | town | 5.9649 | -75.1022 |
| San Francisco del Rayo | town | 8.1215 | -75.7597 |
| San Gil | town | 6.5553 | -73.1312 |
| San Jacinto | town | 9.8296 | -75.1219 |
| San Jacinto del Cauca | town | 8.2525 | -74.7178 |
| San Jerónimo | town | 6.4427 | -75.7279 |
| San Joaquín | town | 6.4276 | -72.8676 |
| San José | town | 1.4744 | -77.0813 |
| San José | town | 5.0805 | -75.7923 |
| San José de la Montaña | town | 6.8510 | -75.6826 |
| San José de Miranda | town | 6.6584 | -72.7335 |
| San José de Miranda | town | 6.6586 | -72.7333 |
| San José de Pare | town | 6.0176 | -73.5478 |
| San José de Telembí | town | 1.6968 | -78.2451 |
| San José del Fragua | town | 1.3314 | -75.9728 |
| San Juan de Arama | town | 3.3712 | -73.8722 |
| San Juan de Betulia | town | 9.2735 | -75.2431 |
| San Juan de Rioseco | town | 4.8455 | -74.6225 |
| San Juan de Urabá | town | 8.7610 | -76.5284 |
| San Juan del Cesar | town | 10.7735 | -73.0019 |
| San Juan Nepomuceno | town | 9.9512 | -75.0794 |
| San Juanito | town | 4.4586 | -73.6772 |
| San Lorenzo | town | 1.5031 | -77.2153 |
| San Luis | town | 4.1341 | -75.0947 |
| San Luis | town | 6.0428 | -74.9944 |
| San Luis de Gaceno | town | 4.8206 | -73.1679 |
| San Luis de Palenque | town | 5.4220 | -71.7314 |
| San Luis Robles | town | 1.6843 | -78.6867 |
| San Marcos | town | 1.7420 | -75.9649 |
| San Martín | town | 3.6944 | -73.6953 |
| San Martín | town | 8.0019 | -73.5122 |
| San Martín de Loba | town | 8.9370 | -74.0384 |
| San Mateo | town | 6.4018 | -72.5560 |
| San Miguel | town | 6.5756 | -72.6443 |
| San Miguel | town | 6.5759 | -72.6456 |
| San Miguel de Sema | town | 5.5190 | -73.7230 |
| San Onofre | town | 9.7386 | -75.5234 |
| San Pablo | town | 1.6684 | -77.0110 |
| San Pablo | town | 1.6699 | -77.0125 |
| San Pablo | town | 7.4772 | -73.9235 |
| San Pablo | town | 8.5538 | -73.2374 |
| San Pablo de Borbur | town | 5.6517 | -74.0697 |
| San Pedro | town | 3.9956 | -76.2280 |
| San Pedro | town | 9.3962 | -75.0639 |
| San Pedro de Cartago | town | 1.5525 | -77.1200 |
| San Pedro de los Milagros | town | 6.4618 | -75.5561 |
| San Pedro de Urabá | town | 8.2779 | -76.3831 |
| San Pelayo | town | 8.9572 | -75.8375 |
| San Rafael | town | 6.2955 | -75.0280 |
| San Rafael de Guanapalo | town | 5.3575 | -71.8116 |
| San Rafael de Lebrija | town | 7.6074 | -73.5764 |
| San Rafael del Caraparaná | town | -1.6868 | -73.2385 |
| San Roque | town | 6.4851 | -75.0195 |
| San Roque | town | 9.2905 | -73.5143 |
| San Sebastián | town | 1.8387 | -76.7698 |
| San Sebastián de Buenavista | town | 9.2398 | -74.3516 |
| San Vicente de Chucurí | town | 6.8811 | -73.4106 |
| San Vicente del Caguán | town | 2.1131 | -74.7697 |
| San Vicente Ferrer | town | 6.2827 | -75.3318 |
| San Ángel | town | 10.0311 | -74.2143 |
| Sandoná | town | 1.2864 | -77.4711 |
| Santa Ana | town | 9.3229 | -74.5697 |
| Santa Bárbara | town | 5.8744 | -75.5680 |
| Santa Bárbara | town | 6.9898 | -72.9075 |
| Santa Bárbara (Iscuandé) | town | 2.4487 | -77.9797 |
| Santa Catalina | town | 10.6044 | -75.2880 |
| Santa Cruz | town | 10.5730 | -75.2129 |
| Santa Cruz | town | 10.5743 | -75.2143 |
| Santa Fé de Antioquia | town | 6.5564 | -75.8278 |
| Santa Helena del Opón | town | 6.3388 | -73.6164 |
| Santa Isabel | town | 4.7144 | -75.0988 |
| Santa Lucía | town | 10.3244 | -74.9611 |
| Santa María | town | 2.9375 | -75.5867 |
| Santa María | town | 4.8614 | -73.2619 |
| Santa Rosa | town | 1.6245 | -77.0673 |
| Santa Rosa | town | 1.7018 | -76.5726 |
| Santa Rosa de Cabal | town | 4.8651 | -75.6212 |
| Santa Rosa de Lima | town | 10.4459 | -75.3695 |
| Santa Rosa de Osos | town | 6.6453 | -75.4615 |
| Santa Rosa de Viterbo | town | 5.8745 | -72.9824 |
| Santa Rosalía | town | 5.1413 | -70.8574 |
| Santa Sofía | town | 5.7136 | -73.6031 |
| Santa Teresita | town | 9.2480 | -74.4749 |
| Santana | town | 6.0575 | -73.4822 |
| Santander de Quilichao | town | 3.0076 | -76.4857 |
| Santiago | town | 1.1468 | -77.0025 |
| Santiago | town | 7.8644 | -72.7166 |
| Santiago Apóstol | town | 9.0052 | -74.9192 |
| Santo Domingo | town | 6.4712 | -75.1644 |
| Santo Tomás | town | 10.7602 | -74.7562 |
| Santuario | town | 5.0732 | -75.9625 |
| Sapuyes | town | 1.0377 | -77.6209 |
| Saravena | town | 6.9529 | -71.8774 |
| Saravena | town | 6.9565 | -71.8755 |
| Sardinata | town | 8.0841 | -72.8001 |
| Sasaima | town | 4.9646 | -74.4331 |
| Sativanorte | town | 6.1319 | -72.7076 |
| Sativasur | town | 6.0935 | -72.7127 |
| Segovia | town | 7.0817 | -74.7009 |
| Sesquilé | town | 5.0448 | -73.7956 |
| Sevilla | town | 4.2645 | -75.9344 |
| Siachoque | town | 5.5131 | -73.2449 |
| Sibaté | town | 4.4916 | -74.2594 |
| Sibundoy | town | 1.2054 | -76.9160 |
| Silos | town | 7.2054 | -72.7565 |
| Silvania | town | 2.2986 | -75.5079 |
| Silvania | town | 4.4048 | -74.3872 |
| Silvia | town | 2.6115 | -76.3784 |
| Simacota | town | 6.4435 | -73.3374 |
| Simijaca | town | 5.5024 | -73.8522 |
| Simijaca Centro | town | 5.5059 | -73.8518 |
| Simití | town | 7.9552 | -73.9449 |
| Sincé | town | 9.2440 | -75.1474 |
| Sitionuevo | town | 10.7770 | -74.7206 |
| Soatá | town | 6.3352 | -72.6804 |
| Socha | town | 5.9975 | -72.6911 |
| Socorro | town | 6.4705 | -73.2623 |
| Socotá | town | 6.0412 | -72.6366 |
| Solano | town | 0.6988 | -75.2537 |
| Soledad | town | 10.9150 | -74.7821 |
| Solita | town | 0.8767 | -75.6190 |
| Somondoco | town | 4.9860 | -73.4326 |
| Sonsón | town | 5.7107 | -75.3103 |
| Sopetrán | town | 6.5010 | -75.7425 |
| Soplaviento | town | 10.3895 | -75.1369 |
| Sopó | town | 4.9079 | -73.9402 |
| Sora | town | 5.5668 | -73.4499 |
| Soracá | town | 5.5011 | -73.3329 |
| Sotaquirá | town | 5.7655 | -73.2478 |
| Sotomayor (Los Andes) | town | 1.4933 | -77.5211 |
| Suaita | town | 6.1028 | -73.4417 |
| Suaita | town | 6.1033 | -73.4402 |
| Suan | town | 10.3335 | -74.8802 |
| Suaza | town | 1.9773 | -75.7946 |
| Subachoque | town | 4.9280 | -74.1740 |
| Sucre | town | 2.0382 | -76.9250 |
| Sucre | town | 5.9188 | -73.7913 |
| Sucre | town | 8.8120 | -74.7210 |
| Suesca | town | 5.1033 | -73.7990 |
| Supatá | town | 5.0630 | -74.2344 |
| Supía | town | 5.4557 | -75.6495 |
| Suratá | town | 7.3665 | -72.9847 |
| Susa | town | 5.4550 | -73.8154 |
| Susacón | town | 6.2311 | -72.6904 |
| Sutamarchán | town | 5.6205 | -73.6204 |
| Sutatausa | town | 5.2469 | -73.8543 |
| Sutatenza | town | 5.0231 | -73.4508 |
| Suárez | town | 2.9543 | -76.6949 |
| Suárez | town | 4.0485 | -74.8330 |
| Sácama | town | 6.0989 | -72.2488 |
| Sáchica | town | 5.5845 | -73.5428 |
| Tabatinga | town | -4.2327 | -69.9263 |
| Tabatinga | town | -4.2301 | -69.9290 |
| Tabio | town | 4.9164 | -74.0991 |
| Tacamocho | town | 9.4779 | -74.8010 |
| Tadó | town | 5.2634 | -76.5621 |
| Tamalameque | town | 8.8568 | -73.8157 |
| Tame | town | 6.4615 | -71.7314 |
| Taminango | town | 1.5696 | -77.2773 |
| Tangua | town | 1.0944 | -77.3948 |
| Taraira | town | -0.5630 | -69.6341 |
| Tarapacá | town | -2.8917 | -69.7423 |
| Tarapacá | town | -2.8913 | -69.7416 |
| Tarazá | town | 7.5805 | -75.3999 |
| Tarqui | town | 2.1137 | -75.8252 |
| Tarso | town | 5.8641 | -75.8218 |
| Tasco | town | 5.9100 | -72.7812 |
| Tauramena | town | 5.0134 | -72.7507 |
| Tausa | town | 5.1968 | -73.8860 |
| Tello | town | 3.0672 | -75.1393 |
| Tena | town | 4.6555 | -74.3893 |
| Tenerife | town | 9.9003 | -74.8590 |
| Tenjo | town | 4.8713 | -74.1473 |
| Tenza | town | 5.0767 | -73.4198 |
| Teorama | town | 8.4363 | -73.2877 |
| Teruel | town | 2.7416 | -75.5683 |
| Tesalia | town | 2.4856 | -75.7273 |
| Tibacuy | town | 4.3477 | -74.4527 |
| Tibaná | town | 5.3180 | -73.3966 |
| Tibasosa | town | 5.7456 | -73.0036 |
| Tibirita | town | 5.0521 | -73.5050 |
| Tierra Bomba | town | 10.3802 | -75.5753 |
| Tierradentro | town | 7.8144 | -75.8794 |
| Timaná | town | 1.9739 | -75.9319 |
| Timaná | town | 1.9745 | -75.9321 |
| Timba | town | 3.1151 | -76.6265 |
| Timbiquí | town | 2.7705 | -77.6643 |
| Timbío | town | 2.3528 | -76.6830 |
| Tinjacá | town | 5.5796 | -73.6467 |
| Tipacoque | town | 6.4212 | -72.6914 |
| Tiquisio | town | 8.5561 | -74.2632 |
| Titiribí | town | 6.0634 | -75.7937 |
| Toca | town | 5.5651 | -73.1847 |
| Tocaima | town | 4.4552 | -74.6345 |
| Tocancipá | town | 4.9657 | -73.9137 |
| Togüí | town | 5.9378 | -73.5131 |
| Toledo | town | 7.0110 | -75.6921 |
| Toledo | town | 7.3105 | -72.4838 |
| Toluviejo | town | 9.4535 | -75.4393 |
| Tona | town | 7.2024 | -72.9660 |
| Topaipí | town | 5.3354 | -74.3027 |
| Toribío | town | 2.9555 | -76.2687 |
| Tota | town | 5.5610 | -72.9859 |
| Totoró | town | 2.5109 | -76.4012 |
| Tres Esquinas | town | 2.3133 | -75.5045 |
| Trinidad | town | 5.4068 | -71.6624 |
| Tubará | town | 10.8741 | -74.9779 |
| Tuchín | town | 9.1865 | -75.5551 |
| Tulcán | town | 0.8116 | -77.7172 |
| Tununguá | town | 5.7300 | -73.9330 |
| Turbaco | town | 10.3306 | -75.4127 |
| Turbaná | town | 10.2724 | -75.4432 |
| Turmequé | town | 5.3231 | -73.4914 |
| Turmequé | town | 5.3241 | -73.4906 |
| Tuta | town | 5.6902 | -73.2277 |
| Támara | town | 5.8296 | -72.1640 |
| Támesis | town | 5.6653 | -75.7140 |
| Tópaga | town | 5.7689 | -72.8320 |
| Túquerres | town | 1.0877 | -77.6188 |
| Ubalá | town | 4.7456 | -73.5330 |
| Ubaque | town | 4.4823 | -73.9349 |
| Ubaté | town | 5.3086 | -73.8143 |
| Une | town | 4.4034 | -74.0247 |
| Unguía | town | 8.0412 | -77.0934 |
| Uramita | town | 6.8993 | -76.1742 |
| Uribe | town | 3.2413 | -74.3511 |
| Uribia | town | 11.7149 | -72.2658 |
| Urrao | town | 6.3169 | -76.1345 |
| Urumita | town | 10.5556 | -73.0125 |
| Usiacurí | town | 10.7424 | -74.9779 |
| Valdivia | town | 7.1655 | -75.4386 |
| Valencia | town | 8.2591 | -76.1481 |
| Valle de San José | town | 6.4480 | -73.1443 |
| Valle de San Juan | town | 4.2004 | -75.1181 |
| Valparaíso | town | 1.1961 | -75.7060 |
| Valparaíso | town | 5.6154 | -75.6247 |
| Vegachí | town | 6.7716 | -74.7973 |
| Venadillo | town | 4.7191 | -74.9297 |
| Venecia | town | 4.0892 | -74.4792 |
| Venecia | town | 5.9635 | -75.7339 |
| Ventaquemada | town | 5.3666 | -73.5216 |
| vereda pueblo nuevo | town | 3.4239 | -76.6262 |
| Vergara | town | 5.1184 | -74.3452 |
| Versalles | town | 4.5735 | -76.1981 |
| Vetas | town | 7.3097 | -72.8711 |
| Vianí | town | 4.8743 | -74.5624 |
| Victoria | town | 5.3168 | -74.9120 |
| Vigía del Fuerte | town | 6.5896 | -76.8962 |
| Vijes | town | 3.7004 | -76.4429 |
| Villa Caro | town | 7.9139 | -72.9725 |
| Villa Carola | town | 4.8375 | -72.9569 |
| Villa de Leyva | town | 5.6338 | -73.5240 |
| Villa del Rosario | town | 7.8319 | -72.4717 |
| Villa Rica | town | 3.1765 | -76.4638 |
| Villagarzón | town | 1.0307 | -76.6169 |
| Villagómez | town | 5.2732 | -74.1952 |
| Villahermosa | town | 5.0308 | -75.1165 |
| Villamaría | town | 5.0450 | -75.5151 |
| Villanueva | town | 4.6148 | -72.9254 |
| Villanueva | town | 6.6712 | -73.1754 |
| Villanueva | town | 10.4444 | -75.2730 |
| Villanueva | town | 10.6047 | -72.9820 |
| Villapinzón | town | 5.2166 | -73.5962 |
| Villapinzón | town | 5.2191 | -73.5919 |
| Villarrica | town | 3.9355 | -74.6003 |
| Villeta | town | 5.0113 | -74.4702 |
| Viotá | town | 4.4389 | -74.5234 |
| Viracachá | town | 5.4350 | -73.2962 |
| Vista Hermosa | town | 3.1252 | -73.7528 |
| Viterbo | town | 5.0619 | -75.8735 |
| Vélez | town | 6.0124 | -73.6730 |
| Yacopí | town | 5.4588 | -74.3376 |
| Yacuanquer | town | 1.1159 | -77.4018 |
| Yaguará | town | 2.6629 | -75.5160 |
| Yalí | town | 6.6754 | -74.8423 |
| Yarumal | town | 6.9626 | -75.4166 |
| Yolombó | town | 6.5981 | -75.0108 |
| Yondó | town | 7.0044 | -73.9114 |
| Yumbo | town | 3.5835 | -76.4952 |
| Zambrano | town | 9.7415 | -74.8178 |
| Zapatoca | town | 6.8145 | -73.2686 |
| Zapatoca | town | 6.8167 | -73.2686 |
| Zaragoza | town | 7.4925 | -74.8682 |
| Zarzal | town | 4.3939 | -76.0707 |
| Zetaquira | town | 5.2819 | -73.1678 |
| Zipacón | town | 4.7606 | -74.3803 |
| Zipaquirá | town | 5.0235 | -74.0040 |
| Zulia | town | 5.6151 | -74.0446 |
| Zuluaga | town | 2.2516 | -75.5262 |
| Ábrego | town | 8.0819 | -73.2209 |
| Íquira | town | 2.6499 | -75.6352 |
| Útica | town | 5.1879 | -74.4815 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
