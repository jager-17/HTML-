
package com.flightreservation.controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;

import com.flightreservation.model.Flight;
import com.flightreservation.service.FlightService;
import com.flightreservation.form.BookingForm;

@Controller
@RequestMapping("/booking")
public class BookingController {

    @Autowired
    private FlightService flightService;

    // Display booking form
    @GetMapping("/form")
    public String showBookingForm(
            @RequestParam("flightId") Long flightId,
            @RequestParam("passengerCount") int passengerCount,
            Model model) {

        Flight flight = flightService.findById(flightId);

        if (flight == null) {
            return "redirect:/flights/search";
        }

        BookingForm bookingForm = new BookingForm();
        bookingForm.setFlightId(flightId);
        bookingForm.setPassengerCount(passengerCount);

        model.addAttribute("flight", flight);
        model.addAttribute("bookingForm", bookingForm);

        return "user/booking-form";
    }
}
