
package com.flightreservation.service.impl;

import java.sql.Date;
import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.flightreservation.dao.FlightDAO;
import com.flightreservation.model.Flight;
import com.flightreservation.service.FlightService;

@Service
public class FlightServiceImpl implements FlightService {

    @Autowired
    private FlightDAO flightDAO;

    @Override
    public int saveFlight(Flight flight) {
        return flightDAO.saveFlight(flight);
    }

    @Override
    public Flight findById(Long flightId) {
        return flightDAO.findById(flightId);
    }

    @Override
    public List<Flight> findAllFlights() {
        return flightDAO.findAllFlights();
    }

    @Override
    public List<Flight> searchFlights(
            String source, String destination, Date journeyDate) {

        return flightDAO.searchFlights(source, destination, journeyDate);
    }

    @Override
    public int updateAvailableSeats(Long flightId, int seats) {
        return flightDAO.updateAvailableSeats(flightId, seats);
    }
}
