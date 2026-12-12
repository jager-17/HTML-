```

package com.flightreservation.contoller;

import java.beans.PropertyEditorSupport;
import java.sql.Date;
import java.time.LocalDate;
import java.util.List;

import jakarta.servlet.http.HttpSession;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.WebDataBinder;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.InitBinder;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.mvc.support.RedirectAttributes;

import com.flightreservation.model.Flight;
import com.flightreservation.service.FlightService;

@Controller
@RequestMapping("/admin")
public class AdminController {

    @Autowired
    private FlightService flightService;

    // Convert HTML date input into java.sql.Date
    @InitBinder
    public void initBinder(WebDataBinder binder) {

        binder.registerCustomEditor(Date.class,
                new PropertyEditorSupport() {

                    @Override
                    public void setAsText(String text) {

                        if (text == null || text.trim().isEmpty()) {
                            setValue(null);
                        } else {
                            setValue(Date.valueOf(
                                    LocalDate.parse(text.trim())));
                        }
                    }

                    @Override
                    public String getAsText() {

                        Date date = (Date) getValue();

                        return date == null ? "" : date.toString();
                    }
                });
    }

    // Admin Dashboard
    @GetMapping("/dashboard")
    public String showDashboard(HttpSession session) {

        String role = (String) session.getAttribute("userRole");

        if (role == null || !role.equals("ADMIN")) {
            return "redirect:/login";
        }

        return "admin/admin-dashboard";
    }

    // Display All Flights
    @GetMapping("/flights")
    public String viewAllFlights(HttpSession session, Model model) {

        String role = (String) session.getAttribute("userRole");

        if (role == null || !role.equals("ADMIN")) {
            return "redirect:/login";
        }

        List<Flight> flights = flightService.findAllFlights();

        model.addAttribute("flights", flights);

        return "admin/view-flights";
    }

    // Display Add Flight Form
    @GetMapping("/add-flight")
    public String showAddFlightForm(HttpSession session, Model model) {

        String role = (String) session.getAttribute("userRole");

        if (role == null || !role.equals("ADMIN")) {
            return "redirect:/login";
        }

        model.addAttribute("flight", new Flight());

        return "admin/add-flight";
    }

    // Save New Flight
    @PostMapping("/add-flight")
    public String addFlight(
            @ModelAttribute("flight") Flight flight,
            HttpSession session,
            RedirectAttributes redirectAttributes) {

        String role = (String) session.getAttribute("userRole");

        if (role == null || !role.equals("ADMIN")) {
            return "redirect:/login";
        }

        // Initially, all seats are available
        flight.setAvailableSeats(flight.getCapacity());

        int result = flightService.saveFlight(flight);

        if (result > 0) {

            redirectAttributes.addFlashAttribute(
                    "successMessage",
                    "Flight added successfully!");

        } else {

            redirectAttributes.addFlashAttribute(
                    "errorMessage",
                    "Unable to add flight. Please try again.");
        }

        return "redirect:/admin/flights";
    }
}
