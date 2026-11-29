## 29 Nov
- Added Kafka (KRaft) and Debezium Connect to infra/docker-compose.yml.
- Added infra/connector.json and registered a Postgres connector on the source database.
- Verified: rows in shop.orders arrive as JSON events on the Kafka topic prod.public.orders (op "r" for the snapshot row, op "c" for a live insert).