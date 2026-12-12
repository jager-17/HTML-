
package com.flightreservation.controller;

import java.util.List;

import jakarta.servlet.http.HttpSession;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import com.flightreservation.model.Ticket;
import com.flightreservation.service.TicketService;

@Controller
@RequestMapping("/tickets")
public class TicketController {

    @Autowired
    private TicketService ticketService;

    // Display tickets of logged-in user
    @GetMapping("/my-tickets")
    public String viewMyTickets(HttpSession session, Model model) {

        Long userId = (Long) session.getAttribute("userId");

        if (userId == null) {
            return "redirect:/login";
        }

        List<Ticket> tickets = ticketService.findByUserId(userId);

        model.addAttribute("tickets", tickets);

        return "user/view-tickets";
    }
}
