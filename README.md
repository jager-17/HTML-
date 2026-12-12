
package com.flightreservation.controller;

import java.util.List;

import jakarta.servlet.http.HttpSession;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import com.flightreservation.model.Flight;
import com.flightreservation.service.FlightService;

@Controller
@RequestMapping("/admin")
public class AdminController {

    @Autowired
    private FlightService flightService;

    // Admin dashboard
    @GetMapping("/dashboard")
    public String showDashboard(HttpSession session) {

        String role = (String) session.getAttribute("userRole");

        if (role == null || !role.equals("ADMIN")) {
            return "redirect:/login";
        }

        return "admin/dashboard";
    }

    // Display all flights
    @GetMapping("/flights")
    public String viewAllFlights(HttpSession session, Model model) {

        String role = (String) session.getAttribute("userRole");

        if (role == null || !role.equals("ADMIN")) {
            return "redirect:/login";
        }

        List<Flight> flights = flightService.findAllFlights();

        model.addAttribute("flights", flights);

        return "admin/manage-flights";
    }
}
