package com.flightreservation.service.impl;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.flightreservation.dao.TicketDAO;
import com.flightreservation.model.Ticket;
import com.flightreservation.service.TicketService;

@Service
public class TicketServiceImpl implements TicketService {

    @Autowired
    private TicketDAO ticketDAO;

    @Override
    public int saveTicket(Ticket ticket) {
        return ticketDAO.saveTicket(ticket);
    }

    @Override
    public Ticket findById(Long pnrNo) {
        return ticketDAO.findById(pnrNo);
    }

    @Override
    public List<Ticket> findByBookingId(Long bookingId) {
        return ticketDAO.findByBookingId(bookingId);
    }

    @Override
    public List<Ticket> findByUserId(Long userId) {
        return ticketDAO.findByUserId(userId);
    }

    @Override
    public int cancelTicket(Long pnrNo) {
        return ticketDAO.cancelTicket(pnrNo);
    }
}
