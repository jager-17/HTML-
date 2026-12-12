```

package com.flightreservation.contoller;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

import jakarta.servlet.http.HttpSession;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;

import com.flightreservation.form.BookingForm;
import com.flightreservation.form.PassengerForm;
import com.flightreservation.model.Booking;
import com.flightreservation.model.Flight;
import com.flightreservation.model.Ticket;
import com.flightreservation.service.BookingService;
import com.flightreservation.service.FlightService;

@Controller
@RequestMapping("/booking")
public class BookingController {

    @Autowired
    private FlightService flightService;

    @Autowired
    private BookingService bookingService;

    // Display booking form
    @GetMapping("/form")
    public String showBookingForm(
            @RequestParam("flightId") Long flightId,
            @RequestParam("passengerCount") int passengerCount,
            HttpSession session,
            Model model) {

        // Check login before opening booking form
        Long userId = (Long) session.getAttribute("userId");

        if (userId == null) {
            return "redirect:/login";
        }

        Flight flight = flightService.findById(flightId);

        if (flight == null || passengerCount <= 0
                || flight.getAvailableSeats() < passengerCount) {
            return "redirect:/flights/search";
        }

        BookingForm bookingForm = new BookingForm();
        bookingForm.setFlightId(flightId);
        bookingForm.setPassengerCount(passengerCount);

        for (int i = 0; i < passengerCount; i++) {
            bookingForm.getPassengers().add(new PassengerForm());
        }

        model.addAttribute("flight", flight);
        model.addAttribute("bookingForm", bookingForm);

        return "user/booking-form";
    }

    // Process flight booking
    @PostMapping("/confirm")
    public String confirmBooking(
            @ModelAttribute("bookingForm") BookingForm bookingForm,
            HttpSession session,
            Model model) {

        Long userId = (Long) session.getAttribute("userId");

        if (userId == null) {
            return "redirect:/login";
        }

        Flight flight = flightService.findById(
                bookingForm.getFlightId());

        if (flight == null) {
            return "redirect:/flights/search";
        }

        List<PassengerForm> passengers =
                bookingForm.getPassengers();

        if (passengers == null || passengers.isEmpty()
                || passengers.size() != bookingForm.getPassengerCount()
                || passengers.size() > flight.getAvailableSeats()) {

            model.addAttribute("flight", flight);
            model.addAttribute("bookingForm", bookingForm);
            model.addAttribute("error",
                    "Invalid passenger details or seat count.");

            return "user/booking-form";
        }

        BigDecimal totalAmount =
                BigDecimal.valueOf(flight.getPricePerSeat())
                .multiply(BigDecimal.valueOf(
                        bookingForm.getPassengerCount()));

        Booking booking = new Booking();
        booking.setUserId(userId);
        booking.setFlightId(flight.getFlightId());
        booking.setTotalAmount(totalAmount);

        List<Ticket> tickets = new ArrayList<>();

        for (PassengerForm passenger : passengers) {

            if (passenger.getPassengerName() == null
                    || passenger.getPassengerName().isBlank()
                    || passenger.getGender() == null
                    || passenger.getGender().isBlank()
                    || passenger.getAge() <= 0) {

                model.addAttribute("flight", flight);
                model.addAttribute("bookingForm", bookingForm);
                model.addAttribute("error",
                        "Please enter valid passenger details.");

                return "user/booking-form";
            }

            Ticket ticket = new Ticket();

            ticket.setPassengerName(
                    passenger.getPassengerName());

            ticket.setGender(passenger.getGender());
            ticket.setAge(passenger.getAge());
            ticket.setJourneyDate(flight.getJourneyDate());
            ticket.setSeatNo("TO BE ASSIGNED");

            tickets.add(ticket);
        }

        try {

            Long bookingId =
                    bookingService.bookFlight(booking, tickets);

            model.addAttribute("bookingId", bookingId);
            model.addAttribute("tickets", tickets);
            model.addAttribute("booking", booking);

            return "user/booking-confirmation";

        } catch (IllegalArgumentException
                | IllegalStateException e) {

            model.addAttribute("flight", flight);
            model.addAttribute("bookingForm", bookingForm);
            model.addAttribute("error", e.getMessage());

            return "user/booking-form";
        }
    }

    // Display My Bookings
    @GetMapping("/my-bookings")
    public String showMyBookings(
            HttpSession session,
            Model model) {

        Long userId = (Long) session.getAttribute("userId");

        if (userId == null) {
            return "redirect:/login";
        }

        List<Booking> bookings =
                bookingService.findByUserId(userId);

        model.addAttribute("bookings", bookings);

        return "user/my-bookings";
    }
}
