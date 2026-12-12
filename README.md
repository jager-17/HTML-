```
package com.flightreservation.dao.impl;

import java.sql.Date;
import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.stereotype.Repository;

import com.flightreservation.dao.FlightDAO;
import com.flightreservation.model.Flight;

@Repository
public class FlightDAOImpl implements FlightDAO {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    // Save a new flight
    @Override
    public int saveFlight(Flight flight) {

        String sql = "INSERT INTO flights "
                + "(flight_number, source, destination, departure_time, "
                + "arrival_time, capacity, price_per_seat, journey_date, available_seats) "
                + "VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)";

        return jdbcTemplate.update(
                sql,
                flight.getFlightNumber(),
                flight.getSource(),
                flight.getDestination(),
                flight.getDepartureTime(),
                flight.getArrivalTime(),
                flight.getCapacity(),
                flight.getPricePerSeat(),
                flight.getJourneyDate(),
                flight.getAvailableSeats()
        );
    }

    // Find flight by ID
    @Override
    public Flight findById(Long flightId) {

        String sql = "SELECT * FROM flights WHERE flight_id = ?";

        List<Flight> flights = jdbcTemplate.query(
                sql,
                flightRowMapper,
                flightId
        );

        return flights.isEmpty() ? null : flights.get(0);
    }

    // Find all flights
    @Override
    public List<Flight> findAllFlights() {

        String sql = "SELECT * FROM flights";

        return jdbcTemplate.query(sql, flightRowMapper);
    }

    // Search flights by source, destination and journey date
    @Override
    public List<Flight> searchFlights(
            String source,
            String destination,
            Date journeyDate) {

        String sql = "SELECT * FROM flights "
                + "WHERE source = ? AND destination = ? "
                + "AND journey_date = ?";

        return jdbcTemplate.query(
                sql,
                flightRowMapper,
                source,
                destination,
                journeyDate
        );
    }

    // Update available seats
    @Override
    public int updateAvailableSeats(Long flightId, int seats) {

        String sql = "UPDATE flights SET available_seats = ? "
                + "WHERE flight_id = ?";

        return jdbcTemplate.update(sql, seats, flightId);
    }

    // Map database records to Flight objects
    private final RowMapper<Flight> flightRowMapper = (rs, rowNum) -> {

        Flight flight = new Flight();

        flight.setFlightId(rs.getLong("flight_id"));
        flight.setFlightNumber(rs.getString("flight_number"));
        flight.setSource(rs.getString("source"));
        flight.setDestination(rs.getString("destination"));
        flight.setDepartureTime(rs.getString("departure_time"));
        flight.setArrivalTime(rs.getString("arrival_time"));
        flight.setCapacity(rs.getInt("capacity"));
        flight.setPricePerSeat(rs.getDouble("price_per_seat"));
        flight.setJourneyDate(rs.getDate("journey_date"));
        flight.setAvailableSeats(rs.getInt("available_seats"));

        return flight;
    };
}
