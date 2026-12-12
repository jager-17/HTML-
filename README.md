@Override
public int saveFlight(Flight flight) {

    String sql = "INSERT INTO flights "
            + "(flight_number, source, destination, departure_time, "
            + "arrival_time, capacity, price_per_seat, journey_date, available_seats) "
            + "VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)";

    return jdbcTemplate.update(sql,
            flight.getFlightNumber(),
            flight.getSource(),
            flight.getDestination(),
            flight.getDepartureTime(),
            flight.getArrivalTime(),
            flight.getCapacity(),
            flight.getPricePerSeat(),
            flight.getJourneyDate(),
            flight.getAvailableSeats());
}
