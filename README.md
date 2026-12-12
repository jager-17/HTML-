```
USE flight_reservation;

DESCRIBE tickets;

ALTER TABLE tickets
ADD COLUMN journey_date DATE;

DESCRIBE tickets;
