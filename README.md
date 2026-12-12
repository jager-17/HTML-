```
USE flight_reservation;

DESCRIBE tickets;

ALTER TABLE tickets
ADD COLUMN journey_date DATE;

DESCRIBE tickets;

SELECT DATABASE();

SHOW CREATE TABLE tickets;

SELECT * FROM tickets;
