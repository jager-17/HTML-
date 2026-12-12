
USE flight_reservation;

SHOW COLUMNS FROM tickets LIKE 'journey_date';

ALTER TABLE tickets
ADD COLUMN journey_date DATE NOT NULL;



SELECT DATABASE();

DESCRIBE tickets;


SELECT DATABASE();

SHOW TABLES;

DESCRIBE tickets;
