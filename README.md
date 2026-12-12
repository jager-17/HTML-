
<c:if test="${not empty error}">
    <p style="color:red;">${error}</p>
</c:if>

<c:if test="${not empty message}">
    <p style="color:orange;">${message}</p>
</c:if>

<c:if test="${not empty flights}">
    <h3>Available Flights</h3>

    <table border="1" cellpadding="8" cellspacing="0">
        <tr>
            <th>Flight Number</th>
            <th>Source</th>
            <th>Destination</th>
            <th>Departure</th>
            <th>Arrival</th>
            <th>Price</th>
            <th>Available Seats</th>
        </tr>

        <c:forEach var="flight" items="${flights}">
            <tr>
                <td>${flight.flightNumber}</td>
                <td>${flight.source}</td>
                <td>${flight.destination}</td>
                <td>${flight.departureTime}</td>
                <td>${flight.arrivalTime}</td>
                <td>${flight.pricePerSeat}</td>
                <td>${flight.availableSeats}</td>
            </tr>
        </c:forEach>
    </table>
</c:if>
