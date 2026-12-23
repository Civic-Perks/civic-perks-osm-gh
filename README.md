# Ghana — OpenStreetMap places and cities

The named places and the cities of **Ghana** (GH), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 62,440 places in 5 part(s) of this repository
- 9,555 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 4,377 transport stops and 583 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **14 cities**, **550 towns** and 8,991 smaller settlements, 9,555 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Accra | city | 5.5571 | -0.2012 |
| Bolgatanga | city | 10.7854 | -0.8487 |
| Cape Coast | city | 5.1081 | -1.2417 |
| Ho | city | 6.6127 | 0.4689 |
| Koforidua | city | 6.1003 | -0.2615 |
| Kumasi | city | 6.6986 | -1.6233 |
| Obuasi | city | 6.2115 | -1.6894 |
| Sekondi-Takoradi | city | 4.9275 | -1.7490 |
| Sunyani | city | 7.3384 | -2.3309 |
| Tamale | city | 9.4052 | -0.8424 |
| Techiman | city | 7.5850 | -1.9364 |
| Tema | city | 5.6596 | -0.0097 |
| Wa | city | 10.0623 | -2.5054 |
| Yendi | city | 9.4466 | -0.0035 |
| Abaasa | town | 5.3653 | -0.9475 |
| Abakoase | town | 6.4194 | -0.6314 |
| Abasi | town | 6.8952 | -1.2357 |
| Abenaso | town | 6.2175 | -0.7432 |
| Abetifi | town | 6.6724 | -0.7438 |
| Abeyee | town | 5.1438 | -1.4793 |
| Abirem | town | 6.3017 | -1.0066 |
| Ablekuma | town | 5.6279 | -0.3135 |
| Aboabo | town | 6.1186 | -0.2351 |
| Aboadze | town | 4.9727 | -1.6501 |
| Abokobi | town | 5.7328 | -0.2059 |
| Abokyea | town | 5.7726 | -2.7445 |
| Abomosu | town | 6.3025 | -0.7252 |
| Abrem | town | 5.1863 | -1.4268 |
| Abuakwa | town | 6.6986 | -1.7145 |
| Abuesi | town | 4.9830 | -1.6370 |
| Abura | town | 4.9091 | -2.0570 |
| Abura Dunkwa | town | 5.3403 | -1.1713 |
| Aburi | town | 5.8475 | -0.1753 |
| Acherensua | town | 6.9794 | -2.2946 |
| Achiase | town | 5.8354 | -0.9967 |
| Achimfo | town | 5.7829 | -2.7254 |
| Achimota | town | 5.6242 | -0.2277 |
| Ada Foah | town | 5.7816 | 0.6332 |
| Ada Kasseh | town | 5.8975 | 0.5219 |
| Adafienu | town | 6.0912 | 1.1370 |
| Adamsu | town | 7.7439 | -2.8092 |
| Adansi Asokwa | town | 6.2467 | -1.5084 |
| Adeiso | town | 5.7971 | -0.4872 |
| Adenta | town | 5.7042 | -0.1691 |
| Adidome | town | 6.0731 | 0.5031 |
| Adiembra | town | 4.9410 | -1.7349 |
| Adjen Kotoku | town | 5.7363 | -0.3606 |
| Adoagyiri | town | 5.8185 | -0.3551 |
| Adukrom | town | 6.0164 | -0.0766 |
| Adweso | town | 6.0633 | -0.2493 |
| Afienya | town | 5.7981 | 0.0052 |
| Aflao | town | 6.1161 | 1.1914 |
| Afosu | town | 6.3739 | -0.9980 |
| Afosua | town | 5.6388 | -1.4537 |
| Agbozume | town | 6.0785 | 1.0345 |
| Agogo | town | 6.8009 | -1.0847 |
| Agogoso | town | 6.6063 | -2.0660 |
| Agona | town | 6.9327 | -1.4900 |
| Agona Nsaba | town | 5.6451 | -0.7501 |
| Agona Swedru | town | 5.5344 | -0.7008 |
| Agona-Nkwanta | town | 4.8902 | -1.9664 |
| Agordeke | town | 7.0565 | 0.1196 |
| Agormanya | town | 6.1491 | 0.0159 |
| Agorweme | town | 6.0795 | 0.8531 |
| Agyemandiem | town | 6.5807 | -2.7941 |
| Ahamasu | town | 7.7293 | 0.5522 |
| Ahenkro | town | 7.1132 | 0.3221 |
| Ahiatroga | town | 6.8099 | -0.6133 |
| Aiyinasi | town | 5.0420 | -2.4628 |
| Ajumako | town | 5.4279 | -0.9585 |
| Akatsi | town | 6.1310 | 0.7982 |
| Akim Abodom | town | 6.1607 | -0.8187 |
| Akim Oda | town | 5.9204 | -0.9854 |
| Akosombo | town | 6.2698 | 0.0509 |
| Akotombra Nkwanta | town | 5.9779 | -2.9423 |
| Akplabanya | town | 5.7892 | 0.3540 |
| Akposo Kabo | town | 7.6182 | 0.3881 |
| Akposokubi | town | 7.5650 | 0.4003 |
| Akrodie | town | 6.6943 | -2.5544 |
| Akrofuom | town | 6.1191 | -1.6532 |
| Akrokerri | town | 6.2985 | -1.6289 |
| Akropong | town | 5.9706 | -0.0892 |
| Akropong | town | 6.7418 | -1.7306 |
| Akropong | town | 7.5077 | -1.6992 |
| Akroso | town | 5.7721 | -0.7680 |
| Akumadan | town | 7.3972 | -1.9544 |
| Akuse | town | 6.1002 | 0.1275 |
| Akwamu Abuakwa | town | 6.2563 | 0.0804 |
| Akwatia | town | 6.0422 | -0.7971 |
| Akwidaa | town | 4.7602 | -2.0345 |
| Amaamaso | town | 6.3287 | -0.9948 |
| Amanfrom | town | 6.2321 | -0.7727 |
| Amantin | town | 5.1235 | -1.8536 |
| Amantin | town | 7.5422 | -1.2030 |
| Amasaman | town | 5.7033 | -0.2991 |
| Ammasu | town | 7.2235 | -2.7860 |
| Amoanda | town | 5.4569 | -1.9105 |
| Amoya | town | 6.2431 | -2.9385 |
| Angu | town | 5.0496 | -1.7741 |
| Ankaako | town | 5.3864 | -1.4460 |
| Anloga | town | 5.7937 | 0.8985 |
| Antubia | town | 6.3217 | -2.8448 |
| Anweam New Town | town | 6.2308 | -0.9450 |
| Anyaman | town | 5.7923 | 0.3721 |
| Anyano | town | 4.9004 | -2.0902 |
| Anyanui | town | 5.7827 | 0.7257 |
| Anyinasu | town | 7.2370 | -1.5770 |
| Anyinasuso | town | 6.9561 | -2.0960 |
| Apam | town | 5.2833 | -0.7380 |
| Apesika | town | 7.9981 | -1.5447 |
| Asamankese | town | 5.8610 | -0.6579 |
| Asankrangwa | town | 5.8087 | -2.4353 |
| Asawinso | town | 6.4243 | -2.7091 |
| Asempanaye | town | 6.5017 | -2.9074 |
| Asesewa | town | 6.3969 | -0.1423 |
| Ashaiman | town | 5.6944 | -0.0295 |
| Asiwa | town | 6.4268 | -1.3314 |
| Asokore | town | 6.8449 | -1.3869 |
| Asonkore | town | 6.2025 | -1.6042 |
| Assin Bereku | town | 5.8678 | -1.3390 |
| Assin Fosu | town | 5.7005 | -1.2769 |
| Assin Manso | town | 5.5226 | -1.1654 |
| Assin Nsuta | town | 5.6267 | -1.2292 |
| Assin Ochiso | town | 5.4705 | -1.0867 |
| Asukawkaw | town | 7.6825 | 0.3666 |
| Asumura | town | 6.7005 | -2.7611 |
| Asuofia | town | 6.7689 | -1.6840 |
| Asutsuare | town | 6.0925 | 0.1950 |
| Atebubu | town | 7.7535 | -0.9878 |
| Ateiku | town | 5.5623 | -1.6907 |
| Atronie | town | 7.1533 | -2.4048 |
| Aviefe | town | 6.6674 | 0.4753 |
| Awaso | town | 6.2425 | -2.2846 |
| Awudome Tsito | town | 6.5426 | 0.2888 |
| Awutu Bereku | town | 5.5126 | -0.5127 |
| Axim | town | 4.8654 | -2.2422 |
| Ayanfuri | town | 5.9602 | -1.8951 |
| Babianiha | town | 7.2857 | -2.9686 |
| Badu | town | 7.6946 | -2.2328 |
| Baifikrom | town | 5.2916 | -1.0141 |
| Bamiankor | town | 5.0141 | -2.1660 |
| Banda | town | 8.2967 | -0.0924 |
| Banso | town | 5.1185 | -2.2382 |
| Barekese | town | 6.8503 | -1.7342 |
| Barniekrom | town | 6.8794 | -1.9533 |
| Battor | town | 6.0692 | 0.4042 |
| Bawdie | town | 5.6355 | -2.0962 |
| Bawdua | town | 6.0540 | -0.7948 |
| Bawjiase | town | 5.6837 | -0.5562 |
| Bawku | town | 11.0608 | -0.2423 |
| Bazua | town | 11.0023 | -0.3558 |
| Bechem | town | 7.0878 | -2.0246 |
| Bedabour | town | 6.7292 | -2.5362 |
| Begoro | town | 6.3848 | -0.3763 |
| Bekwai | town | 6.4567 | -1.5837 |
| Benso | town | 5.1604 | -1.8938 |
| Bepoh | town | 5.6029 | -2.0606 |
| Beposo | town | 6.9811 | -1.3523 |
| Berekum | town | 7.4505 | -2.5825 |
| Bibiani | town | 6.4529 | -2.3150 |
| Big Ada | town | 5.8170 | 0.6149 |
| Bimbilla | town | 8.8593 | 0.0557 |
| BimponAgya | town | 5.6681 | -1.5424 |
| Biseasi | town | 5.4589 | -0.9760 |
| Biung | town | 10.6821 | -0.6676 |
| Blonya | town | 6.1005 | 0.1809 |
| Boako | town | 6.3980 | -2.5676 |
| Bodomase | town | 6.8955 | -1.2514 |
| Bodomasi | town | 6.8953 | -1.2528 |
| Bogoso | town | 5.5687 | -2.0055 |
| Boinso | town | 5.5549 | -2.7212 |
| Bokuruwa | town | 6.6707 | -0.6939 |
| Bole | town | 9.0325 | -2.4895 |
| Bomini | town | 7.7280 | -1.6555 |
| Bonakye | town | 8.4006 | 0.4076 |
| Bongo | town | 10.9091 | -0.8075 |
| Bonsawire | town | 5.2379 | -1.9598 |
| Bonyere | town | 5.0180 | -2.7212 |
| Borae | town | 8.1601 | -0.0421 |
| Bornikope | town | 5.8446 | 0.4020 |
| Bosuso | town | 6.2938 | -0.4115 |
| Breman Asikuma | town | 5.5816 | -0.9990 |
| Breman Brakwa | town | 5.7059 | -0.9897 |
| Buduburam | town | 5.5235 | -0.4776 |
| Bugubelle | town | 10.5773 | -1.9741 |
| Buipe | town | 8.7894 | -1.4682 |
| Bunkpurugu | town | 10.5188 | 0.0963 |
| Busua | town | 4.8067 | -1.9389 |
| Busunya | town | 7.6887 | -1.6593 |
| Buya | town | 8.3566 | -0.0619 |
| Chamba | town | 8.6949 | -0.1371 |
| Charia | town | 10.1107 | -2.5746 |
| Chereponi | town | 10.1385 | 0.2900 |
| Chinderi | town | 8.1427 | -0.1530 |
| Chiraa | town | 7.3948 | -2.1822 |
| Chirifoyili | town | 9.4869 | -1.1381 |
| Daboase | town | 5.1390 | -1.6598 |
| Daboya | town | 9.5303 | -1.3837 |
| Dadease | town | 6.3306 | -1.9808 |
| Dadieso | town | 5.8679 | -1.9934 |
| Dadieso | town | 6.1156 | -3.0343 |
| Daffiamah | town | 10.4203 | -2.5620 |
| Daffor | town | 6.5856 | 0.2836 |
| Dallung | town | 9.6247 | -1.0068 |
| Dama Nkwanta | town | 7.9858 | -1.0918 |
| Damang | town | 5.5142 | -1.8635 |
| Damanko | town | 8.6919 | 0.1812 |
| Dambai | town | 8.0676 | 0.1795 |
| Damongo | town | 9.0851 | -1.8201 |
| Darkuman | town | 5.7894 | -0.3122 |
| Datano | town | 6.2636 | -2.4900 |
| Debibi | town | 7.8960 | -2.5418 |
| Denu | town | 6.1013 | 1.1477 |
| Derma | town | 7.2108 | -1.9416 |
| Diari | town | 9.8692 | -0.8721 |
| Diaso | town | 6.1531 | -2.1530 |
| Dixcove | town | 4.7948 | -1.9464 |
| Dodi Papase | town | 7.7277 | 0.5106 |
| Dodowa | town | 5.8800 | -0.1047 |
| Dome | town | 5.6554 | -0.2329 |
| Domeabra | town | 6.7224 | -1.1397 |
| Donkorkrom | town | 7.0471 | -0.0810 |
| Donkro Nkwanta | town | 7.4306 | -1.6583 |
| Dorbor | town | 8.0893 | -2.5164 |
| Dormaa Ahenkro | town | 7.2712 | -2.8733 |
| Doung | town | 10.3411 | -2.5500 |
| Drobo | town | 7.5846 | -2.7858 |
| Duadaso | town | 7.9032 | -2.6306 |
| Duayaw Nkwanta | town | 7.1723 | -2.1027 |
| Dunkwa-on-Offin | town | 5.9679 | -1.7873 |
| Duu | town | 10.5004 | -0.9884 |
| Dwaben | town | 5.7961 | -0.3137 |
| Dzodze | town | 6.2338 | 0.9940 |
| Ebenezer | town | 6.7066 | -2.7861 |
| Effiduase | town | 6.8506 | -1.3954 |
| Efutu | town | 5.2022 | -1.3204 |
| Ehiamankyene | town | 6.3262 | -0.3198 |
| Ejisu | town | 6.7140 | -1.4666 |
| Ejura | town | 7.3847 | -1.3559 |
| Ekoso | town | 5.9098 | -0.7243 |
| Ekumfi Narkwa | town | 5.2085 | -0.9336 |
| Ekye Amanfrom | town | 6.7510 | -0.5016 |
| Elmina | town | 5.0859 | -1.3506 |
| Elubo | town | 5.2889 | -2.7725 |
| Enchi | town | 5.8232 | -2.8237 |
| Eshiem | town | 5.0059 | -1.7367 |
| Esiam | town | 5.4119 | -0.9830 |
| Esiama | town | 4.9366 | -2.3478 |
| Essam | town | 6.6664 | -3.1078 |
| Essarkyir | town | 5.3175 | -0.8916 |
| Esuaso | town | 5.1975 | -1.9323 |
| Fawumang | town | 6.9661 | -1.9278 |
| Fenyi Yokoe | town | 6.2224 | 1.0394 |
| Feyito | town | 5.9659 | 0.5324 |
| Fiapre | town | 7.3628 | -2.3471 |
| Fiaso | town | 7.5788 | -1.8146 |
| Foase | town | 6.6353 | -1.7538 |
| Fomena | town | 6.2810 | -1.5125 |
| Funsi | town | 10.2947 | -1.9687 |
| Gagbiri | town | 10.9006 | -0.1166 |
| Galalie | town | 5.8275 | -2.0942 |
| Gambaga | town | 10.5309 | -0.4382 |
| Garu | town | 10.8532 | -0.1759 |
| Gbawe | town | 5.5849 | -0.3128 |
| Gbimsi | town | 10.3966 | -0.7854 |
| Gbintiri | town | 10.1331 | 0.0635 |
| Gbintiri | town | 10.3071 | -0.0993 |
| Gblornu | town | 6.1018 | 0.1739 |
| Gbulung | town | 9.4872 | -1.0112 |
| Goaso | town | 6.8036 | -2.5172 |
| Goi | town | 5.7934 | 0.4125 |
| Goka | town | 7.7590 | -2.6549 |
| Gomoa Afransi | town | 5.5084 | -0.7485 |
| Gouloungoussi | town | 11.1177 | -0.1038 |
| Gushegu | town | 9.9185 | -0.2165 |
| Gyankobo | town | 5.3996 | -1.4583 |
| Half Assini | town | 5.0514 | -2.8852 |
| Hamile | town | 10.9937 | -2.7507 |
| Han | town | 10.6899 | -2.4432 |
| Hiawa | town | 5.6206 | -2.1632 |
| Hohoe | town | 7.1532 | 0.4777 |
| Huni Valley | town | 5.4714 | -1.9144 |
| Hwidiem | town | 6.9340 | -2.3596 |
| Insu | town | 5.5913 | -1.9342 |
| Jacobu | town | 6.3455 | -1.6717 |
| Jamasi | town | 6.9733 | -1.4744 |
| Janga | town | 10.0301 | -0.9760 |
| Jasikan | town | 7.4112 | 0.4706 |
| Jaway Wharf | town | 5.0863 | -2.9412 |
| Jeffisi | town | 10.7786 | -2.2660 |
| Jema | town | 7.8987 | -1.7697 |
| Jinijini | town | 7.4445 | -2.6501 |
| Jirapa | town | 10.5366 | -2.7009 |
| Juaben | town | 6.8156 | -1.4215 |
| Juansa | town | 6.7162 | -1.1301 |
| Juapong | town | 6.2545 | 0.1353 |
| Juaso | town | 6.5834 | -1.1194 |
| Jukwa | town | 5.2578 | -1.3388 |
| Kade | town | 6.1000 | -0.8383 |
| Kadjebi | town | 7.5259 | 0.4761 |
| Kajaji | town | 7.7842 | -0.2280 |
| Kaleo | town | 10.1738 | -2.5406 |
| Kamompa | town | 8.0592 | -1.2710 |
| Kaparigu | town | 10.2951 | -0.6345 |
| Karaga | town | 9.9268 | -0.4317 |
| Kasapin | town | 6.9428 | -2.8071 |
| Kasoa | town | 5.5326 | -0.4375 |
| Katanga | town | 10.8071 | -0.7830 |
| Kayoro | town | 10.9741 | -1.3325 |
| Kejeberi | town | 4.9095 | -1.8345 |
| Kenyasi | town | 6.9781 | -2.3836 |
| Keta | town | 5.9216 | 0.9911 |
| Kete Krachi | town | 7.7984 | -0.0491 |
| Kibi | town | 6.1657 | -0.5503 |
| Kintampo | town | 8.0537 | -1.7289 |
| Klo-Agogo | town | 6.2501 | -0.2249 |
| Kofiase | town | 7.1406 | -1.4879 |
| Koluedor | town | 5.8832 | 0.4263 |
| Komenda | town | 5.0519 | -1.4899 |
| Konongo | town | 6.6231 | -1.2148 |
| Kpalbe | town | 9.1151 | -0.5529 |
| Kpandai | town | 8.4636 | -0.0120 |
| Kpando | town | 6.9972 | 0.2937 |
| Kpando Fesi | town | 7.0367 | 0.2990 |
| Kpasenkpe | town | 10.4432 | -1.0492 |
| Kpassa | town | 8.4893 | 0.3095 |
| Kpatinga | town | 9.7700 | -0.2739 |
| Kpedze | town | 6.8417 | 0.4962 |
| Kpendua | town | 9.5059 | -1.2629 |
| Kpetoe | town | 6.5472 | 0.6972 |
| Kpeve | town | 6.6852 | 0.3327 |
| Kpone | town | 5.6897 | 0.0570 |
| Kpong | town | 6.1574 | 0.0604 |
| Kpongu | town | 9.9959 | -2.5138 |
| Kpotame | town | 5.9830 | 0.5263 |
| Krobo | town | 6.1300 | 0.0012 |
| Krobo | town | 6.2360 | -0.7888 |
| Kukuom | town | 6.6943 | -2.4433 |
| Kumawu | town | 6.9105 | -1.2779 |
| Kumbungu | town | 9.5591 | -0.9467 |
| Kunso | town | 6.8284 | -1.8888 |
| Kuntanase | town | 6.5408 | -1.4768 |
| Kwabenakwa | town | 6.2150 | -1.5898 |
| Kwahu Kotoso | town | 6.7348 | -0.6408 |
| Kwahu Nkwatia | town | 6.6318 | -0.7410 |
| Kwahu Pepease | town | 6.6930 | -0.7344 |
| Kwamang | town | 6.2086 | -0.7188 |
| Kwame Boye | town | 6.8607 | -0.6665 |
| Kwame Danso | town | 7.7321 | -0.6766 |
| Kwamikrom | town | 7.2919 | 0.3227 |
| Kwapong | town | 6.6167 | -2.4788 |
| Kwasi Fante | town | 7.0324 | -0.4864 |
| Kwawu | town | 5.6691 | -2.7442 |
| Kwawufoso | town | 6.8217 | -0.3804 |
| Kwesimintsim | town | 4.9141 | -1.7869 |
| Kyekyewere | town | 5.5039 | -1.8807 |
| Kyeremasu | town | 7.2630 | -2.7585 |
| La | town | 5.5602 | -0.1576 |
| Langbensi | town | 10.4035 | -0.5613 |
| Larabanga | town | 9.2194 | -1.8585 |
| Lawra | town | 10.6428 | -2.8931 |
| Legon | town | 5.6477 | -0.1960 |
| Lemu Ntrubuso | town | 7.7595 | -0.6153 |
| Loagri | town | 10.2562 | -1.1851 |
| Lungni | town | 8.5530 | -0.0064 |
| Maame Krobo | town | 6.9523 | -0.4385 |
| Madina | town | 5.6865 | -0.1677 |
| Mafi Kumase | town | 6.2714 | 0.5709 |
| Mampon | town | 6.1430 | 0.0076 |
| Mampong | town | 7.0561 | -1.4042 |
| Mamponteng | town | 6.7865 | -1.5664 |
| Manfe | town | 6.6036 | -0.5627 |
| Mankessim | town | 5.2672 | -1.0180 |
| Mankranso | town | 6.8184 | -1.8626 |
| Manso | town | 5.0876 | -1.8381 |
| Manso | town | 5.9054 | -0.8845 |
| Manso Atwere | town | 6.4574 | -1.8575 |
| Manso Nkwanta | town | 6.4690 | -1.8860 |
| Mantche | town | 10.3422 | 0.3418 |
| Matse | town | 6.6951 | 0.4840 |
| Matsekope | town | 5.8682 | 0.4461 |
| Mayakpongunor | town | 6.1550 | 0.0236 |
| Mayera | town | 7.8615 | -2.6824 |
| Medie | town | 5.7619 | -0.3223 |
| Menji | town | 7.9254 | -2.3820 |
| Mim | town | 6.9028 | -2.5577 |
| Monkaringa | town | 10.0303 | -1.2824 |
| Moseaso | town | 5.7550 | -2.0416 |
| Mpasatia | town | 6.6637 | -1.8426 |
| Mpohor | town | 4.9706 | -1.8928 |
| Mpraeso | town | 6.5966 | -0.7334 |
| Nadowli | town | 10.3720 | -2.6642 |
| Naga | town | 10.6014 | -1.0274 |
| Nakpanduri | town | 10.6322 | -0.1801 |
| Nakpayili | town | 8.7543 | 0.0545 |
| Nalerigu | town | 10.5255 | -0.3702 |
| Nandom | town | 10.8521 | -2.7601 |
| Nankese | town | 6.0918 | -0.3777 |
| Nasuan | town | 10.5139 | -0.1639 |
| Navrongo | town | 10.8928 | -1.0884 |
| New Abirem | town | 6.3443 | -0.9980 |
| New Brosankro | town | 7.0338 | -2.1010 |
| New Edubiase | town | 6.0611 | -1.3918 |
| New Powmu | town | 6.2612 | 0.0802 |
| New Sayereso | town | 6.5957 | -2.7692 |
| New Tafo Akim | town | 6.2223 | -0.3655 |
| New Town | town | 5.0912 | -3.0972 |
| New Yakasi | town | 5.8116 | -2.8638 |
| Nkaseim | town | 6.8633 | -2.4471 |
| Nkawie | town | 6.6679 | -1.8097 |
| Nkawkaw | town | 6.5528 | -0.7698 |
| Nkoranza | town | 7.5625 | -1.7039 |
| Nkrankwanta | town | 7.0257 | -3.0442 |
| Nkroful | town | 4.9677 | -2.3229 |
| Nkwaben | town | 7.4962 | -1.7395 |
| Nkwanta | town | 8.2627 | 0.5214 |
| Nkwantanang | town | 6.1686 | -0.8739 |
| Nsawam | town | 5.8144 | -0.3458 |
| Nsawkaw | town | 7.8759 | -2.3136 |
| Nsoatre | town | 7.4031 | -2.4685 |
| Nsowaakrom | town | 6.7743 | -3.1338 |
| Nsuaem | town | 5.0052 | -2.0283 |
| Nsuaem Kyekyewere | town | 5.4578 | -1.1580 |
| Nsumia | town | 5.7841 | -0.3504 |
| Nsuta | town | 5.2734 | -1.9821 |
| Nsuta | town | 7.0111 | -1.3830 |
| Ntotroso | town | 7.0644 | -2.3186 |
| Ntronang | town | 6.3372 | -1.0773 |
| Nuamakrom | town | 5.6372 | -1.4613 |
| Nuaso | town | 6.1575 | 0.0308 |
| Nungua | town | 5.6011 | -0.0704 |
| Nyakrom | town | 5.6116 | -0.7889 |
| Nyamebekyere | town | 7.0129 | -1.9936 |
| Nyameyeadom | town | 6.7158 | -2.7966 |
| Nyankpala | town | 9.4005 | -0.9815 |
| Nyankumasi Ahenkro | town | 5.3801 | -1.1490 |
| Nyinahin | town | 6.5992 | -2.1168 |
| Odoben | town | 5.6365 | -0.8792 |
| Odornor | town | 6.1450 | 0.0109 |
| Odumase | town | 6.1361 | 0.0053 |
| Odumase | town | 6.6219 | -1.2297 |
| Odumase | town | 7.3683 | -2.3126 |
| Offinso | town | 6.9314 | -1.6671 |
| Okrakwadwo | town | 6.1114 | -0.1074 |
| Old Ningo | town | 5.7499 | 0.1875 |
| Old Ningo | town | 5.7740 | 0.1969 |
| Omanpe | town | 5.6108 | -2.7343 |
| Opong Valley | town | 5.6967 | -1.8470 |
| Oseikojokrom | town | 6.6631 | -3.2348 |
| Owinso | town | 5.7919 | -0.3115 |
| Owlo | town | 10.3884 | -2.5225 |
| Oyarifa | town | 5.7441 | -0.1765 |
| Oyoko | town | 6.1372 | -0.2882 |
| Paga | town | 10.9700 | -1.1017 |
| Pai-Katanga | town | 7.6532 | 0.3383 |
| Pankese | town | 6.5114 | -0.8448 |
| Papaase No.1 | town | 5.6225 | -0.4697 |
| Parambo | town | 8.1337 | -0.7859 |
| Patriensa | town | 6.6620 | -1.1789 |
| Peki | town | 6.5231 | 0.2275 |
| Peposo | town | 5.3297 | -2.1460 |
| Pina | town | 10.8874 | -1.7490 |
| Pokuase | town | 5.6892 | -0.2826 |
| Pokukrom | town | 7.0012 | -1.9534 |
| Pong Tamale | town | 9.6907 | -0.8320 |
| Prampram | town | 5.7149 | 0.1061 |
| Prang | town | 7.9915 | -0.8834 |
| Prestea | town | 5.4337 | -2.1424 |
| Pusiga | town | 11.0854 | -0.1277 |
| Saamang | town | 5.8157 | -2.1290 |
| Saboba | town | 9.7049 | 0.3166 |
| Sakogu | town | 10.5782 | -0.2763 |
| Sakumono | town | 5.6253 | -0.0570 |
| Sakyikrom | town | 5.8103 | -0.3613 |
| Salaga | town | 8.5506 | -0.5196 |
| Saltpond | town | 5.2030 | -1.0574 |
| Sampa | town | 7.9472 | -2.6949 |
| Sandema | town | 10.7354 | -1.2867 |
| Sang | town | 9.4189 | -0.2788 |
| Sankore | town | 6.5021 | -2.5001 |
| Savelugu | town | 9.6261 | -0.8259 |
| Sawaba | town | 8.1268 | -0.7902 |
| Sefwi Akontombra | town | 6.0426 | -2.8760 |
| Sefwi Bekwai | town | 6.1946 | -2.3227 |
| Sefwi Dwenasi | town | 6.2206 | -2.4827 |
| Sefwi Wiawso | town | 6.2053 | -2.4882 |
| Sege | town | 5.8750 | 0.3617 |
| Seikwa | town | 7.7224 | -2.5154 |
| Sekondi | town | 4.9370 | -1.7128 |
| Sekyedumase | town | 7.3111 | -1.5773 |
| Sekyere Kwamang | town | 6.9759 | -1.2715 |
| Senya Beraku | town | 5.3921 | -0.4932 |
| Shama | town | 5.0103 | -1.6290 |
| Shia | town | 6.7913 | 0.5657 |
| Sibi | town | 8.5934 | 0.2371 |
| Soe | town | 10.9627 | -0.7847 |
| Sogakope | town | 5.9989 | 0.5951 |
| Sokpoe | town | 5.9927 | 0.5806 |
| Somanya | town | 6.1048 | -0.0148 |
| Sowutuom | town | 5.6237 | -0.2788 |
| Subi | town | 6.1301 | -0.8351 |
| Suhum | town | 6.0359 | -0.4553 |
| Suma-Ahenkro | town | 7.9169 | -2.7157 |
| Tali | town | 9.4501 | -1.1169 |
| Tampion | town | 9.5826 | -0.6784 |
| Tanoso | town | 6.2462 | -2.4909 |
| Tanoso | town | 7.2780 | -2.2419 |
| Tapa Abotoase | town | 7.4056 | 0.3039 |
| Tapa-Amanfrom | town | 7.4156 | 0.3113 |
| Tarkwa | town | 5.3109 | -1.9924 |
| Tatale | town | 9.3567 | 0.5266 |
| Teacher Mante | town | 5.9030 | -0.3887 |
| Techimantia | town | 7.1844 | -2.0265 |
| Tefle | town | 6.0036 | 0.5621 |
| Tegbi | town | 5.8537 | 0.9734 |
| Tepa | town | 7.0048 | -2.1638 |
| Teshie | town | 5.5822 | -0.1135 |
| Timesu Sisi | town | 6.5151 | -0.1546 |
| Todome | town | 6.6421 | 0.2981 |
| Tojeh | town | 5.9548 | 0.5245 |
| Tokokoe | town | 6.7190 | 0.5583 |
| Tokor | town | 6.1159 | 1.1318 |
| Tokuroano | town | 7.7801 | 0.3123 |
| Tontokrom | town | 6.2493 | -1.9949 |
| Torve | town | 6.0970 | 0.7602 |
| Tsito Awudome | town | 6.5299 | 0.2790 |
| Tuobodom | town | 7.6397 | -1.9039 |
| Twifo Hemang | town | 5.4866 | -1.5319 |
| Twifo Mampong | town | 5.5229 | -1.5558 |
| Twifo Praso | town | 5.6116 | -1.5497 |
| Vakpo | town | 6.8564 | 0.2847 |
| Vume | town | 6.0079 | 0.5540 |
| Walewale | town | 10.3477 | -0.8023 |
| Wamanafo | town | 7.2644 | -2.7164 |
| Wamfie | town | 7.2976 | -2.7008 |
| Wantugu | town | 9.5146 | -1.1469 |
| Wasa Juabo | town | 6.0910 | -2.2136 |
| Wassa Afransie | town | 5.9060 | -2.1276 |
| Wassa Akropong | town | 5.7826 | -2.0862 |
| Wassa Atobiase | town | 5.3586 | -1.5488 |
| Wassa Dunkwa | town | 5.7735 | -2.5322 |
| Wassa Japa | town | 5.8476 | -2.0156 |
| Wawase | town | 5.4157 | -1.4794 |
| Wawaso | town | 7.6578 | 0.4452 |
| Wechiau | town | 9.8296 | -2.6824 |
| Weija | town | 5.5792 | -0.3307 |
| Wenchi | town | 7.7380 | -2.1035 |
| Wenchiki | town | 10.2733 | 0.2083 |
| Wiaga | town | 10.6567 | -1.2630 |
| Winneba | town | 5.3501 | -0.6213 |
| Wompam | town | 5.9739 | -1.8727 |
| Worawora | town | 7.5096 | 0.3752 |
| Wulensi | town | 8.6547 | 0.0013 |
| Wulugu | town | 10.4715 | -0.7921 |
| Yagaba | town | 10.2324 | -1.2836 |
| Yala | town | 10.1268 | -1.8391 |
| Yamfo | town | 7.2213 | -2.2404 |
| Yawhima | town | 7.3446 | -2.2509 |
| Yawmatwa | town | 6.7657 | -3.1885 |
| Yeji | town | 8.2286 | -0.6489 |
| Yoggo | town | 9.4816 | -1.0955 |
| Zabzugu | town | 9.2941 | 0.3671 |
| Zebilla | town | 10.9399 | -0.4830 |
| Zoggu | town | 9.6691 | -0.7174 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
