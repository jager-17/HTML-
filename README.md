
``` <%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
<%@ taglib prefix="c" uri="jakarta.tags.core" %>

<!DOCTYPE html>
<html>
<head>
    <title>Book Flight</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f5f9;
            margin: 0;
            padding: 30px;
        }

        .container {
            width: 650px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 8px;
        }

        h2, h3 {
            text-align: center;
            color: #1d3557;
        }

        .flight-details {
            background: #eef4ff;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 5px;
        }

        .passenger {
            border: 1px solid #ddd;
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 5px;
        }

        label {
            display: block;
            margin-top: 12px;
        }

        input, select {
            width: 100%;
            padding: 9px;
            margin-top: 5px;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 12px;
            background: #1d3557;
            color: white;
            border: none;
            margin-top: 15px;
            cursor: pointer;
        }

        .error {
            color: red;
            text-align: center;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Flight Booking</h2>

    <div class="flight-details">
        <h3>Selected Flight Details</h3>

        <p><strong>Flight Number:</strong> ${flight.flightNumber}</p>
        <p><strong>Source:</strong> ${flight.source}</p>
        <p><strong>Destination:</strong> ${flight.destination}</p>
        <p><strong>Departure:</strong> ${flight.departureTime}</p>
        <p><strong>Arrival:</strong> ${flight.arrivalTime}</p>
        <p><strong>Journey Date:</strong> ${flight.journeyDate}</p>
        <p><strong>Price Per Seat:</strong> ₹${flight.pricePerSeat}</p>
        <p><strong>Available Seats:</strong> ${flight.availableSeats}</p>
    </div>

    <p class="error">${error}</p>

    <form:form
        action="${pageContext.request.contextPath}/booking/confirm"
        method="post"
        modelAttribute="bookingForm">

        <form:hidden path="flightId"/>
        <form:hidden path="passengerCount"/>

        <h3>Passenger Details</h3>

        <c:forEach items="${bookingForm.passengers}"
                   var="passenger"
                   varStatus="status">

            <div class="passenger">

                <h3>Passenger ${status.index + 1}</h3>

                <label>Passenger Name</label>
                <form:input
                    path="passengers[${status.index}].passengerName"
                    required="true"/>

                <label>Gender</label>
                <form:select
                    path="passengers[${status.index}].gender"
                    required="true">

                    <form:option value="" label="Select Gender"/>
                    <form:option value="Male" label="Male"/>
                    <form:option value="Female" label="Female"/>
                    <form:option value="Other" label="Other"/>

                </form:select>

                <label>Age</label>
                <form:input
                    path="passengers[${status.index}].age"
                    type="number"
                    min="1"
                    max="120"
                    required="true"/>

            </div>

        </c:forEach>

        <button type="submit">Confirm Booking</button>

    </form:form>

</div>

</body>
</html>
