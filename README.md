```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="jakarta.tags.core" %>

<!DOCTYPE html>
<html>
<head>
    <title>My Bookings</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f5f9;
            margin: 0;
            padding: 30px;
        }

        .container {
            max-width: 1000px;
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
            padding: 12px;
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
            color: #777;
            padding: 20px;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>My Bookings</h2>

    <c:choose>

        <c:when test="${not empty bookings}">

            <table>
                <tr>
                    <th>Booking ID</th>
                    <th>Flight ID</th>
                    <th>Booking Date</th>
                    <th>Total Amount</th>
                    <th>Status</th>
                </tr>

                <c:forEach items="${bookings}" var="booking">

                    <tr>
                        <td>${booking.bookingId}</td>
                        <td>${booking.flightId}</td>
                        <td>${booking.bookingDate}</td>
                        <td>₹${booking.totalAmount}</td>
                        <td>${booking.bookingStatus}</td>
                    </tr>

                </c:forEach>

            </table>

        </c:when>

        <c:otherwise>

            <p class="empty">No bookings found.</p>

        </c:otherwise>

    </c:choose>

</div>

</body>
</html>
