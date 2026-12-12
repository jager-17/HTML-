BigDecimal totalAmount = BigDecimal.valueOf(flight.getPricePerSeat())
        .multiply(BigDecimal.valueOf(passengers.size()));
