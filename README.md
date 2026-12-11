
package com.flightreservation.service;

import java.sql.Date;
import java.util.List;

import com.flightreservation.model.Flight;

public interface FlightService {

    int saveFlight(Flight flight);

    Flight findById(Long flightId);

    List<Flight> findAllFlights();

    List<Flight> searchFlights(
            String source, String destination, Date journeyDate);

    int updateAvailableSeats(Long flightId, int seats);
}
