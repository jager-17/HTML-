```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="jakarta.tags.core" %>

<!DOCTYPE html>
<html>
<head>
    <title>Manage Flights</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f5f9;
            margin: 0;
            padding: 30px;
        }

        .container {
            max-width: 1200px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 8px;
        }

        h2 {
            text-align: center;
            color: #1d3557;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        th, td {
            border: 1px solid #ddd;
            padding: 10px;
            text-align: center;
        }

        th {
            background-color: #1d3557;
            color: white;
        }

        tr:nth-child(even) {
            background-color: #f2f5f9;
        }

        .empty {
            text-align: center;
            padding: 20px;
            color: #777;
        }

        .button {
            display: inline-block;
            padding: 10px 15px;
            background-color: #1d3557;
            color: white;
            text-decoration: none;
            border-radius: 5px;
            margin-top: 15px;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Manage Flights</h2>

    <a class="button"
       href="${pageContext.request.contextPath}/admin/add-flight">
        Add New Flight
    </a>

    <c:choose>

        <c:when test="${not empty flights}">

            <table>

                <tr>
                    <th>Flight ID</th>
                    <th>Flight Number</th>
                    <th>Source</th>
                    <th>Destination</th>
                    <th>Departure</th>
                    <th>Arrival</th>
                    <th>Journey Date</th>
                    <th>Capacity</th>
                    <th>Available Seats</th>
                    <th>Price Per Seat</th>
                </tr>

                <c:forEach items="${flights}" var="flight">

                    <tr>
                        <td>${flight.flightId}</td>
                        <td>${flight.flightNumber}</td>
                        <td>${flight.source}</td>
                        <td>${flight.destination}</td>
                        <td>${flight.departureTime}</td>
                        <td>${flight.arrivalTime}</td>
                        <td>${flight.journeyDate}</td>
                        <td>${flight.capacity}</td>
                        <td>${flight.availableSeats}</td>
                        <td>₹${flight.pricePerSeat}</td>
                    </tr>

                </c:forEach>

            </table>

        </c:when>

        <c:otherwise>

            <p class="empty">No flights available.</p>

        </c:otherwise>

    </c:choose>

    <a class="button"
       href="${pageContext.request.contextPath}/admin/dashboard">
        Back to Dashboard
    </a>

</div>

</body>
</html>
