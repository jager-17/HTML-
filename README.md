
package com.flightreservation.form;

import java.util.ArrayList;
import java.util.List;

public class BookingForm {

    private Long flightId;
    private int passengerCount;

    private List<PassengerForm> passengers = new ArrayList<>();

    public Long getFlightId() {
        return flightId;
    }

    public void setFlightId(Long flightId) {
        this.flightId = flightId;
    }

    public int getPassengerCount() {
        return passengerCount;
    }

    public void setPassengerCount(int passengerCount) {
        this.passengerCount = passengerCount;
    }

    public List<PassengerForm> getPassengers() {
        return passengers;
    }

    public void setPassengers(List<PassengerForm> passengers) {
        this.passengers = passengers;
    }
}



package com.flightreservation.service;

import java.util.List;

import com.flightreservation.model.Booking;
import com.flightreservation.model.Ticket;

public interface BookingService {

    Long saveBooking(Booking booking);

    Long bookFlight(Booking booking, List<Ticket> tickets);

    Booking findById(Long bookingId);

    List<Booking> findByUserId(Long userId);

    List<Booking> findAllBookings();

    int updateBookingStatus(Long bookingId, String bookingStatus);
}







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
            throw new IllegalArgumentException("Passenger details are required.");
        }

        int passengerCount = tickets.size();

        if (flight.getAvailableSeats() < passengerCount) {
            throw new IllegalStateException("Not enough seats available.");
        }

        Long bookingId = bookingDAO.saveBooking(booking);

        if (bookingId == null) {
            throw new IllegalStateException("Booking could not be saved.");
        }

        for (Ticket ticket : tickets) {

            ticket.setBookingId(bookingId);

            int result = ticketDAO.saveTicket(ticket);

            if (result <= 0) {
                throw new IllegalStateException("Ticket could not be generated.");
            }
        }

        int remainingSeats =
                flight.getAvailableSeats() - passengerCount;

        int updated = flightDAO.updateAvailableSeats(
                flight.getFlightId(), remainingSeats);

        if (updated <= 0) {
            throw new IllegalStateException("Seat availability update failed.");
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
    public int updateBookingStatus(Long bookingId, String bookingStatus) {
        return bookingDAO.updateBookingStatus(bookingId, bookingStatus);
    }
}
