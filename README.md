```

<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
<%@ taglib prefix="c" uri="jakarta.tags.core" %>

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Search Flights</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f6f9;
            margin: 0;
            padding: 30px;
        }

        .container {
            width: 85%;
            max-width: 1000px;
            margin: 30px auto;
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        h2, h3 {
            text-align: center;
            color: #172b4d;
        }

        .form-group {
            margin-bottom: 18px;
        }

        label {
            display: block;
            margin-bottom: 7px;
            font-weight: bold;
        }

        input {
            width: 100%;
            padding: 11px;
            border: 1px solid #ccc;
            border-radius: 4px;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 12px;
            background-color: #102b60;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background-color: #1c4388;
        }

        .message {
            margin-top: 20px;
            padding: 12px;
            text-align: center;
            border-radius: 4px;
        }

        .error {
            color: #b00020;
            background-color: #ffe6e6;
        }

        .success {
            color: #155724;
            background-color: #e6f4ea;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        th, td {
            border: 1px solid #ddd;
            padding: 12px;
            text-align: center;
        }

        th {
            background-color: #102b60;
            color: white;
        }

        tr:nth-child(even) {
            background-color: #f2f2f2;
        }

        .back-link {
            display: block;
            text-align: center;
            margin-top: 25px;
            color: #102b60;
            text-decoration: none;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Search Flights</h2>

    <!-- Flight Search Form -->
    <form:form
        action="${pageContext.request.contextPath}/flights/search"
        method="post"
        modelAttribute="flightSearchForm">

        <div class="form-group">
            <label>Source</label>
            <form:input
                path="source"
                placeholder="Enter source city"
                required="required"/>
        </div>

        <div class="form-group">
            <label>Destination</label>
            <form:input
                path="destination"
                placeholder="Enter destination city"
                required="required"/>
        </div>

        <div class="form-group">
            <label>Journey Date</label>
            <form:input
                path="journeyDate"
                type="date"
                required="required"/>
        </div>

        <button type="submit">Search Flights</button>

    </form:form>

    <!-- Error Message -->
    <c:if test="${not empty error}">
        <div class="message error">
            ${error}
        </div>
    </c:if>

    <!-- No Flight Available Message -->
    <c:if test="${not empty message}">
        <div class="message error">
            ${message}
        </div>
    </c:if>

    <!-- Available Flights -->
    <c:if test="${not empty flights}">

        <h3>Available Flights</h3>

        <table>
            <thead>
                <tr>
                    <th>Flight Number</th>
                    <th>Source</th>
                    <th>Destination</th>
                    <th>Departure</th>
                    <th>Arrival</th>
                    <th>Journey Date</th>
                    <th>Price</th>
                    <th>Available Seats</th>
                </tr>
            </thead>

            <tbody>
                <c:forEach var="flight" items="${flights}">
                    <tr>
                        <td>${flight.flightNumber}</td>
                        <td>${flight.source}</td>
                        <td>${flight.destination}</td>
                        <td>${flight.departureTime}</td>
                        <td>${flight.arrivalTime}</td>
                        <td>${flight.journeyDate}</td>
                        <td>${flight.pricePerSeat}</td>
                        <td>${flight.availableSeats}</td>
                    </tr>
                </c:forEach>
            </tbody>
        </table>

    </c:if>

    <a class="back-link"
       href="${pageContext.request.contextPath}/user/dashboard">
        Back to Dashboard
    </a>

</div>

</body>
</html>


INSERT INTO users (email, password, role)
VALUES ('admin@flightreservation.com', 'Admin@123', 'ADMIN');



