# ANDEC Connect

ANDEC Connect is a responsive automotive marketplace prototype for South African suppliers, workshops, independent mechanics, vehicle owners and fleet operators.

## Working prototype features

- Search automotive parts by province, customer city and part name or part number.
- Compare demo supplier listings with ZAR prices, stock quantities and locations.
- Select collection, delivery or installation after choosing a part.
- Discover workshop services based on the customer's city/province and the selected supplier's location.
- Workshop city and province matching are used as a demonstration; exact real-world distances are not calculated.
- Register parts suppliers, workshops or combined businesses.
- Store businesses, inventory, workshop services and quotation/booking requests in browser `localStorage`.
- Add, edit and remove inventory and workshop services.
- Submit and review demonstration quotation/booking requests.
- View request confirmation details with a clear "not accepted" disclaimer.
- Use realistic Gauteng demo listings for Benoni, Kempton Park, Boksburg and Germiston.

## Working data keys

- `andecInventory`: marketplace inventory.
- `andecBusinesses`: registered business records.
- `andecServices`: workshop service records.
- `andecRequests`: submitted demonstration requests.
- `andecSuppliers`: compatibility records for previously registered suppliers.
- `andecSupplierParts`: compatibility key retained for earlier inventory prototypes.

Business records include `countryCode`, `currency` and `verificationStatus` fields so future country, currency and verification integrations can be added without changing the registration shape. Current demo records use South Africa (`ZA`) and ZAR.

## Prototype limitations

This is a front-end demonstration, not a production marketplace:

- Business registration details are self-declared and are not independently verified.
- Supplier and workshop data is demo data or browser-local information.
- Distance matching is limited to city and province names.
- Quotation and booking requests are not transmitted to any business and are not accepted bookings.
- No live inventory, payments, SMS/email delivery, authentication, maps or GPS coordinates are included.

## Planned production features

- Formal business verification and document review.
- User accounts, supplier and workshop dashboards, and role-based permissions.
- Backend database, APIs and synchronization across devices.
- Live supplier inventory and workshop calendars.
- GPS coordinates, map results and real distance calculations.
- Multi-country registration, regional tax rules and localized currencies.
- Delivery providers, payment processing and booking confirmation workflows.

## Running

Open `index.html` directly in a browser or serve the folder with any static web server.
