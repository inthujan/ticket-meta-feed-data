# Geografiska referenser

Adressfälten avser närliggande geografiska referensorter och postnummerområden. De är inte verifierade postadresser för hotellen. Hotellets latitude/longitude kommer oförändrade från Ticket. Källa, licens, referenskoordinater och avstånd sparas i snapshot.json.

Ingen omvänd geokodningstjänst tar emot hotellens koordinater. Öppna geografiska filer hämtas per land och matchningen sker lokalt. Referenspunkter längre än 35 km godtas inte. Saknade data stoppar exporten; inga postnummer hittas på. Referensfilerna cachas i högst 30 dagar och ingår inte i kodrepot.

- **GeoNames**: orter, administrativa regioner och postnummer. [GeoNames](https://www.geonames.org/), [postal data](https://download.geonames.org/export/zip/readme.txt), [geographic data](https://download.geonames.org/export/dump/readme.txt). Licens: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Koordinater för postnummer kan vara beräknade. För Storbritannien används den fullständiga postnummerfilen.
- **Open Data Mauritius / MDPA**: [Postcodes and Localities in Mauritius](https://data.govmu.org/dataset/postcodes-and-localities-mauritius). Licens: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Officiella ort- och postnummeruppgifter sammanförs med GeoNames ortkoordinater. De bearbetade geografiska referenserna för Mauritius distribueras under CC BY-SA 4.0.
- **Mentat Innovations, grpostcodes**: [Grekiska postnummer och referenskoordinater](https://github.com/MentatInnovations/grpostcodes), licens [Apache-2.0](https://github.com/MentatInnovations/grpostcodes/blob/master/LICENSE). Uppgifterna sammanförs med GeoNames administrativa ortdata. Originalets licenstext medföljer i GEOGRAPHY-LICENSE.txt.

Urvalet av närmaste referenspunkt och sammanföringen av källorna har utförts för detta feedprojekt. Varje post redovisar sin faktiska källa. Källornas geografiska uppgifter kan vara ofullständiga eller inaktuella; granska Metas geografiska matchning före annonsering.
