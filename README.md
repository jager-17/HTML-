
package com.flightreservation.service.impl;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.flightreservation.dao.BookingDAO;
import com.flightreservation.model.Booking;
import com.flightreservation.service.BookingService;

@Service
public class BookingServiceImpl implements BookingService {

    @Autowired
    private BookingDAO bookingDAO;

    @Override
    public Long saveBooking(Booking booking) {
        return bookingDAO.saveBooking(booking);
    }

    @Override
    public Booking findById(Long bookingId) {
        return bookingDAO.findById(bookingId);
    }

    @Override
    public List<Booking> findByUserId(Long userId) {
        return bookingDAO.findByUserId(userId);
    }

    @Override
    public List<Booking> findAllBookings() {
        return bookingDAO.findAllBookings();
    }

    @Override
    public int updateBookingStatus(Long bookingId, String bookingStatus) {
        return bookingDAO.updateBookingStatus(bookingId, bookingStatus);
    }
}
