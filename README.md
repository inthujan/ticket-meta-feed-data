# Ticket destinationsfeed

Publika datafiler för Tickets egna flyg + hotell-paket. Skraparens kod ligger i ett separat privat repo.

- [Båda segmenten](https://raw.githubusercontent.com/inthujan/ticket-meta-feed-data/main/data/meta-destinations.csv)
- [Kortresor, 2–6 dagar](https://raw.githubusercontent.com/inthujan/ticket-meta-feed-data/main/data/meta-ticket-kortresa.csv)
- [Paketresor, 6–17 dagar](https://raw.githubusercontent.com/inthujan/ticket-meta-feed-data/main/data/meta-ticket-paketresa.csv)
- [Driftstatus](data/status.json)

Priser avser frånpris per vuxen vid två vuxna. Tillgänglighet och priser kan ändras. Kontrollera sourceGeneratedAt och priceValidUntil i statusfilen. Endast aktiva rader med aktuellt pris ska användas.

Välj den kombinerade filen eller segmentfilerna; importera inte samma poster dubbelt. Import i Meta är ännu inte verifierad.
