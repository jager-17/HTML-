
package com.flightreservation.service;

import java.util.List;

import com.flightreservation.model.Booking;

public interface BookingService {

    int saveBooking(Booking booking);

    Booking findById(Long bookingId);

    List<Booking> findByUserId(Long userId);

    List<Booking> findAllBookings();

    int updateBookingStatus(Long bookingId, String bookingStatus);
}
