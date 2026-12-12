
```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="jakarta.tags.core" %>

<!DOCTYPE html>
<html>
<head>
    <title>Booking Confirmation</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f5f9;
            margin: 0;
            padding: 30px;
        }

        .container {
            width: 700px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 8px;
        }

        h2 {
            text-align: center;
            color: green;
        }

        .booking-details {
            background: #eef4ff;
            padding: 15px;
            border-radius: 5px;
            margin-bottom: 20px;
        }

        .ticket {
            border: 1px solid #ccc;
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 5px;
        }

        .ticket h3 {
            color: #1d3557;
        }

        .button {
            display: block;
            text-align: center;
            background: #1d3557;
            color: white;
            padding: 12px;
            margin-top: 15px;
            text-decoration: none;
            border-radius: 4px;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Booking Successful!</h2>

    <p style="text-align:center;">
        Your flight has been booked successfully.
    </p>

    <div class="booking-details">

        <h3>Booking Details</h3>

        <p>
            <strong>Booking ID:</strong>
            ${bookingId}
        </p>

        <p>
            <strong>Booking Status:</strong>
            ${booking.bookingStatus}
        </p>

        <p>
            <strong>Total Amount:</strong>
            ₹${booking.totalAmount}
        </p>

    </div>

    <h3>Passenger Tickets</h3>

    <c:forEach items="${tickets}" var="ticket">

        <div class="ticket">

            <h3>Ticket Details</h3>

            <p>
                <strong>PNR Number:</strong>
                ${ticket.pnrNo}
            </p>

            <p>
                <strong>Passenger Name:</strong>
                ${ticket.passengerName}
            </p>

            <p>
                <strong>Gender:</strong>
                ${ticket.gender}
            </p>

            <p>
                <strong>Age:</strong>
                ${ticket.age}
            </p>

            <p>
                <strong>Journey Date:</strong>
                ${ticket.journeyDate}
            </p>

            <p>
                <strong>Seat Number:</strong>
                ${ticket.seatNo}
            </p>

        </div>

    </c:forEach>

    <a class="button"
       href="${pageContext.request.contextPath}/tickets/my-tickets">
        View My Tickets
    </a>

    <a class="button"
       href="${pageContext.request.contextPath}/flights/search">
        Book Another Flight
    </a>

</div>

</body>
</html>
