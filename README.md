ALTER TABLE flights
ADD COLUMN journey_date DATE NULL,
ADD COLUMN available_seats INT NOT NULL DEFAULT 20;


flight.setJourneyDate(rs.getDate("journey_date"));
flight.setAvailableSeats(rs.getInt("available_seats"));
