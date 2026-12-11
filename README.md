
package com.flightreservation.dao;

import java.util.List;

import com.flightreservation.model.Ticket;

public interface TicketDAO {

    int saveTicket(Ticket ticket);

    Ticket findById(Long pnrNo);

    List<Ticket> findByBookingId(Long bookingId);

    List<Ticket> findByUserId(Long userId);

    int cancelTicket(Long pnrNo);
}
