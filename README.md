```
package com.flightreservation.service.impl;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.flightreservation.dao.BookingDAO;
import com.flightreservation.dao.FlightDAO;
import com.flightreservation.dao.TicketDAO;
import com.flightreservation.model.Booking;
import com.flightreservation.model.Flight;
import com.flightreservation.model.Ticket;
import com.flightreservation.service.BookingService;

@Service
public class BookingServiceImpl implements BookingService {

    @Autowired
    private BookingDAO bookingDAO;

    @Autowired
    private FlightDAO flightDAO;

    @Autowired
    private TicketDAO ticketDAO;

    @Override
    public Long saveBooking(Booking booking) {
        return bookingDAO.saveBooking(booking);
    }

    @Override
    @Transactional
    public Long bookFlight(Booking booking, List<Ticket> tickets) {

        Flight flight = flightDAO.findById(booking.getFlightId());

        if (flight == null) {
            throw new IllegalArgumentException("Flight not found.");
        }

        if (tickets == null || tickets.isEmpty()) {
            throw new IllegalArgumentException(
                    "Passenger details are required.");
        }

        int passengerCount = tickets.size();

        if (flight.getAvailableSeats() < passengerCount) {
            throw new IllegalStateException(
                    "Not enough seats available.");
        }

        Long bookingId = bookingDAO.saveBooking(booking);

        if (bookingId == null) {
            throw new IllegalStateException(
                    "Booking could not be saved.");
        }

        // Calculate the next available seat index
        int seatIndex = flight.getCapacity()
                - flight.getAvailableSeats();

        // Generate and save tickets with seat numbers
        for (Ticket ticket : tickets) {

            ticket.setBookingId(bookingId);

            int row = (seatIndex / 6) + 1;
            char column = (char) ('A' + (seatIndex % 6));

            String seatNumber = row + String.valueOf(column);

            ticket.setSeatNo(seatNumber);

            int result = ticketDAO.saveTicket(ticket);

            if (result <= 0) {
                throw new IllegalStateException(
                        "Ticket could not be generated.");
            }

            seatIndex++;
        }

        // Update remaining seats
        int remainingSeats = flight.getAvailableSeats()
                - passengerCount;

        int updated = flightDAO.updateAvailableSeats(
                flight.getFlightId(), remainingSeats);

        if (updated <= 0) {
            throw new IllegalStateException(
                    "Seat availability update failed.");
        }

        return bookingId;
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
    public int updateBookingStatus(
            Long bookingId, String bookingStatus) {

        return bookingDAO.updateBookingStatus(
                bookingId, bookingStatus);
    }
}
