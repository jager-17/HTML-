
package com.flightreservation.dao.impl;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

import com.flightreservation.dao.BookingDAO;
import com.flightreservation.model.Booking;

@Repository
public class BookingDAOImpl implements BookingDAO {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Override
    public int saveBooking(Booking booking) {

        String sql = "INSERT INTO bookings "
                + "(user_id, flight_id, total_amount) "
                + "VALUES (?, ?, ?)";

        return jdbcTemplate.update(sql,
                booking.getUserId(),
                booking.getFlightId(),
                booking.getTotalAmount());
    }

    @Override
    public Booking findById(Long bookingId) {

        String sql = "SELECT * FROM bookings WHERE booking_id = ?";

        List<Booking> bookings = jdbcTemplate.query(sql,
                (rs, rowNum) -> {
                    Booking booking = new Booking();

                    booking.setBookingId(rs.getLong("booking_id"));
                    booking.setUserId(rs.getLong("user_id"));
                    booking.setFlightId(rs.getLong("flight_id"));
                    booking.setBookingDate(rs.getTimestamp("booking_date"));
                    booking.setTotalAmount(rs.getBigDecimal("total_amount"));
                    booking.setBookingStatus(rs.getString("booking_status"));

                    return booking;
                }, bookingId);

        return bookings.isEmpty() ? null : bookings.get(0);
    }

    @Override
    public List<Booking> findByUserId(Long userId) {

        String sql = "SELECT * FROM bookings WHERE user_id = ?";

        return jdbcTemplate.query(sql,
                (rs, rowNum) -> {
                    Booking booking = new Booking();

                    booking.setBookingId(rs.getLong("booking_id"));
                    booking.setUserId(rs.getLong("user_id"));
                    booking.setFlightId(rs.getLong("flight_id"));
                    booking.setBookingDate(rs.getTimestamp("booking_date"));
                    booking.setTotalAmount(rs.getBigDecimal("total_amount"));
                    booking.setBookingStatus(rs.getString("booking_status"));

                    return booking;
                }, userId);
    }

    @Override
    public List<Booking> findAllBookings() {

        String sql = "SELECT * FROM bookings";

        return jdbcTemplate.query(sql,
                (rs, rowNum) -> {
                    Booking booking = new Booking();

                    booking.setBookingId(rs.getLong("booking_id"));
                    booking.setUserId(rs.getLong("user_id"));
                    booking.setFlightId(rs.getLong("flight_id"));
                    booking.setBookingDate(rs.getTimestamp("booking_date"));
                    booking.setTotalAmount(rs.getBigDecimal("total_amount"));
                    booking.setBookingStatus(rs.getString("booking_status"));

                    return booking;
                });
    }

    @Override
    public int updateBookingStatus(Long bookingId, String bookingStatus) {

        String sql = "UPDATE bookings SET booking_status = ? "
                + "WHERE booking_id = ?";

        return jdbcTemplate.update(sql, bookingStatus, bookingId);
    }
}
