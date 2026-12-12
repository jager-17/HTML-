```
SELECT TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME
FROM information_schema.columns
WHERE TABLE_NAME = 'tickets'
AND COLUMN_NAME = 'journey_date';


package com.flightreservation.dao.impl;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

import com.flightreservation.dao.TicketDAO;
import com.flightreservation.model.Ticket;

@Repository
public class TicketDAOImpl implements TicketDAO {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    // Save Ticket
    @Override
    public int saveTicket(Ticket ticket) {

        String sql = "INSERT INTO tickets "
                + "(booking_id, passenger_name, gender, age, journey_date, seat_no) "
                + "VALUES (?, ?, ?, ?, ?, ?)";

        return jdbcTemplate.update(
                sql,
                ticket.getBookingId(),
                ticket.getPassengerName(),
                ticket.getGender(),
                ticket.getAge(),
                ticket.getJourneyDate(),
                ticket.getSeatNo()
        );
    }

    // Find Ticket By PNR Number
    @Override
    public Ticket findById(Long pnrNo) {

        String sql = "SELECT * FROM tickets WHERE pnr_no = ?";

        List<Ticket> tickets = jdbcTemplate.query(sql, (rs, rowNum) -> {

            Ticket ticket = new Ticket();

            ticket.setPnrNo(rs.getLong("pnr_no"));
            ticket.setBookingId(rs.getLong("booking_id"));
            ticket.setPassengerName(rs.getString("passenger_name"));
            ticket.setGender(rs.getString("gender"));
            ticket.setAge(rs.getInt("age"));
            ticket.setJourneyDate(rs.getDate("journey_date"));
            ticket.setSeatNo(rs.getString("seat_no"));

            return ticket;

        }, pnrNo);

        return tickets.isEmpty() ? null : tickets.get(0);
    }

    // Find Tickets By Booking ID
    @Override
    public List<Ticket> findByBookingId(Long bookingId) {

        String sql = "SELECT * FROM tickets WHERE booking_id = ?";

        return jdbcTemplate.query(sql, (rs, rowNum) -> {

            Ticket ticket = new Ticket();

            ticket.setPnrNo(rs.getLong("pnr_no"));
            ticket.setBookingId(rs.getLong("booking_id"));
            ticket.setPassengerName(rs.getString("passenger_name"));
            ticket.setGender(rs.getString("gender"));
            ticket.setAge(rs.getInt("age"));
            ticket.setJourneyDate(rs.getDate("journey_date"));
            ticket.setSeatNo(rs.getString("seat_no"));

            return ticket;

        }, bookingId);
    }

    // Find Tickets By User ID
    @Override
    public List<Ticket> findByUserId(Long userId) {

        String sql = "SELECT t.* FROM tickets t "
                + "INNER JOIN bookings b ON t.booking_id = b.booking_id "
                + "WHERE b.user_id = ?";

        return jdbcTemplate.query(sql, (rs, rowNum) -> {

            Ticket ticket = new Ticket();

            ticket.setPnrNo(rs.getLong("pnr_no"));
            ticket.setBookingId(rs.getLong("booking_id"));
            ticket.setPassengerName(rs.getString("passenger_name"));
            ticket.setGender(rs.getString("gender"));
            ticket.setAge(rs.getInt("age"));
            ticket.setJourneyDate(rs.getDate("journey_date"));
            ticket.setSeatNo(rs.getString("seat_no"));

            return ticket;

        }, userId);
    }

    // Cancel Ticket
    @Override
    public int cancelTicket(Long pnrNo) {

        String sql = "DELETE FROM tickets WHERE pnr_no = ?";

        return jdbcTemplate.update(sql, pnrNo);
    }
}
