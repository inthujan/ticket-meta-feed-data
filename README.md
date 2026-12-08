# Ticket destinationsfeed

Publika datafiler för hela Tickets egna flyg + hotell-utbud. Alla resultatsidor bakom Visa fler resor hämtas för arrangör TICKET. Sökningarna omfattar alla reslängder samt urvalen 2–6 och 6–17 dagar. Identiska erbjudande-ID:n slås ihop. Skraparens kod ligger i ett separat privat repo.

- [Båda segmenten](https://raw.githubusercontent.com/inthujan/ticket-meta-feed-data/main/data/meta-destinations.csv)
- [Kortresor, 2–6 dagar](https://raw.githubusercontent.com/inthujan/ticket-meta-feed-data/main/data/meta-ticket-kortresa.csv)
- [Paketresor, 6–17 dagar](https://raw.githubusercontent.com/inthujan/ticket-meta-feed-data/main/data/meta-ticket-paketresa.csv)
- [Driftstatus](data/status.json)

Priser avser frånpris per vuxen vid två vuxna. Varje post är ett hotellpakets frånpris i en resultatlista; varje möjlig avgångs- och rumskombination i bokningssystemet exporteras inte. Tillgänglighet och priser kan ändras. Kontrollera sourceGeneratedAt, priceValidUntil och coverage i statusfilen. Endast aktiva rader med aktuellt pris ska användas. Priser uppdateras dagligen kl. 07.17 Europe/Stockholm och åldern kontrolleras varje timme. GitHub-körningar kan fördröjas eller utebli.

Välj den kombinerade filen eller segmentfilerna; importera inte samma poster dubbelt. Sexdagarsresor kan förekomma i båda segmentfilerna. Import i Meta är ännu inte verifierad.

Adressuppgifterna är geografiska referensorter och postnummerområden, inte verifierade gatuadresser för hotellen. Koordinater och hotellbilder kommer från Ticket. Geografiska referenser: GeoNames (CC BY 4.0), Open Data Mauritius (CC BY-SA 4.0) och Mentat Innovations / grpostcodes (Apache-2.0). Se [källor och licenser](GEOGRAPHY.md) och [licenstext](GEOGRAPHY-LICENSE.txt).
