
package com.flightreservation.dao.impl;

import java.sql.Statement;
import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

import com.flightreservation.dao.BookingDAO;
import com.flightreservation.model.Booking;

@Repository
public class BookingDAOImpl implements BookingDAO {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Override
    public Long saveBooking(Booking booking) {

        String sql = "INSERT INTO bookings "
                + "(user_id, flight_id, total_amount) "
                + "VALUES (?, ?, ?)";

        KeyHolder keyHolder = new GeneratedKeyHolder();

        int rows = jdbcTemplate.update(connection -> {

            var ps = connection.prepareStatement(
                    sql, Statement.RETURN_GENERATED_KEYS);

            ps.setLong(1, booking.getUserId());
            ps.setLong(2, booking.getFlightId());
            ps.setBigDecimal(3, booking.getTotalAmount());

            return ps;

        }, keyHolder);

        if (rows > 0 && keyHolder.getKey() != null) {
            return keyHolder.getKey().longValue();
        }

        return null;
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
                    booking.setBookingDate(
                            rs.getTimestamp("booking_date"));
                    booking.setTotalAmount(
                            rs.getBigDecimal("total_amount"));
                    booking.setBookingStatus(
                            rs.getString("booking_status"));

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
                    booking.setBookingDate(
                            rs.getTimestamp("booking_date"));
                    booking.setTotalAmount(
                            rs.getBigDecimal("total_amount"));
                    booking.setBookingStatus(
                            rs.getString("booking_status"));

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
                    booking.setBookingDate(
                            rs.getTimestamp("booking_date"));
                    booking.setTotalAmount(
                            rs.getBigDecimal("total_amount"));
                    booking.setBookingStatus(
                            rs.getString("booking_status"));

                    return booking;
                });
    }

    @Override
    public int updateBookingStatus(Long bookingId,
                                   String bookingStatus) {

        String sql = "UPDATE bookings SET booking_status = ? "
                + "WHERE booking_id = ?";

        return jdbcTemplate.update(sql, bookingStatus, bookingId);
    }
}
