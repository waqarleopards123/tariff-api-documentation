📦 EPO Rating (Tariff) API Documentation

This API calculates tariff rate for shipments by consuming Leopards calculator logic and adding 30% margin on top of the base tariff.

It supports:

Domestic Shipments (ShipType = 1)
International Shipments (ShipType = 2)

🔗 Base URL
https://mrm.leopardscourier.com/api/client

1️⃣ Tariff Rate API 
Endpoint

GET /ratiff_rate
[Full URL](https://mrm.leopardscourier.com/api/client/ratiff_rate)


https://mrm.leopardscourier.com/api/client/ratiff_rate
📥 Query Parameters
Parameter	Type	Required	Description
ShipType	int	✅	1 = Domestic, 2 = International
OriginCity	int	✅	Origin city ID
Destination	int	✅	Destination city/postal code ID
Service	string	✅	Service code (e.g., GE1, OL1, O, etc.)
FromWeight	float	✅	Weight of shipment

🧮 Tariff Logic
System fetches base tariff from internal rate matrix.
30% is added to the calculated tariff.
Final tariff is rounded up.
Formula
Final Tariff = ceil( BaseTariff + (BaseTariff × 0.30) )

Example

If base tariff from calculator = 1295
30% of 1295 = 388.5
Final Tariff = 1295 + 388.5 = 1683.5 → 1684

🧪 Sample Request (Domestic)
GET /ratiff_rate?ShipType=1&OriginCity=1&Destination=1628&Service=GE1&FromWeight=0.5

🧪 Sample Request (International)
GET /ratiff_rate?ShipType=2&OriginCity=592&Destination=784&Service=IEX&FromWeight=500

✅ Success Response
{
  "status": true,
  "tariff_rate": 1684,
  "fuel_charges": 120
}

❌ Error Responses
Status	Message
404	Zone not found / Rate not found
422	Invalid parameters
500	Internal server error
2️⃣ Get Domestic Services
Endpoint
GET /services/domestic
URL
https://mrm.leopardscourier.com/api/client/services/domestic

Returns list of available domestic services.

3️⃣ Get Origin Cities
Endpoint
GET /get-origin-cities

Returns all origin cities.

4️⃣ Get Destination Cities
Endpoint
GET /get-destination-cities

Returns destination cities/postal codes.

📝 Notes for QA
Verify tariff includes exact 30% of base rate.

Compare response with:

https://pk.leopardscourier.com/api/dynamic_calculator
Ensure rounding is always upward using ceil.
👨‍💻 Maintained By

MRM Development Team – Leopards Courier

If you want, I can also give you:

Postman Collection JSON
Swagger/OpenAPI version of this doc
