
package com.flightreservation.controller;

import java.sql.Date;
import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import com.flightreservation.form.FlightSearchForm;
import com.flightreservation.model.Flight;
import com.flightreservation.service.FlightService;

@Controller
@RequestMapping("/flights")
public class FlightController {

    @Autowired
    private FlightService flightService;

    // Display flight search page
    @GetMapping("/search")
    public String showSearchForm(Model model) {

        model.addAttribute("flightSearchForm",
                new FlightSearchForm());

        return "user/flight-search";
    }

    // Search available flights
    @PostMapping("/search")
    public String searchFlights(
            @ModelAttribute("flightSearchForm")
            FlightSearchForm flightSearchForm,
            Model model) {

        if (flightSearchForm.getSource() == null
                || flightSearchForm.getSource().isBlank()
                || flightSearchForm.getDestination() == null
                || flightSearchForm.getDestination().isBlank()
                || flightSearchForm.getJourneyDate() == null
                || flightSearchForm.getJourneyDate().isBlank()) {

            model.addAttribute("error",
                    "Please enter all flight search details.");

            return "user/flight-search";
        }

        if (flightSearchForm.getSource().equalsIgnoreCase(
                flightSearchForm.getDestination())) {

            model.addAttribute("error",
                    "Source and destination cannot be same.");

            return "user/flight-search";
        }

        try {
            Date journeyDate =
                    Date.valueOf(flightSearchForm.getJourneyDate());

            List<Flight> flights =
                    flightService.searchFlights(
                            flightSearchForm.getSource(),
                            flightSearchForm.getDestination(),
                            journeyDate);

            model.addAttribute("flights", flights);

            return "user/flight-results";

        } catch (IllegalArgumentException e) {

            model.addAttribute("error",
                    "Please enter a valid journey date.");

            return "user/flight-search";
        }
    }
}
