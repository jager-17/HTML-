```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="jakarta.tags.core" %>

<!DOCTYPE html>
<html>
<head>
    <title>My Tickets</title>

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

        .back-link {
            display: inline-block;
            margin-top: 20px;
            padding: 10px 18px;
            background-color: #1d3557;
            color: white;
            text-decoration: none;
            border-radius: 5px;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>My Tickets</h2>

    <c:choose>

        <c:when test="${not empty tickets}">

            <table>
                <tr>
                    <th>PNR Number</th>
                    <th>Booking ID</th>
                    <th>Passenger Name</th>
                    <th>Gender</th>
                    <th>Age</th>
                    <th>Journey Date</th>
                    <th>Seat Number</th>
                </tr>

                <c:forEach items="${tickets}" var="ticket">

                    <tr>
                        <td>${ticket.pnrNo}</td>
                        <td>${ticket.bookingId}</td>
                        <td>${ticket.passengerName}</td>
                        <td>${ticket.gender}</td>
                        <td>${ticket.age}</td>
                        <td>${ticket.journeyDate}</td>
                        <td>${ticket.seatNo}</td>
                    </tr>

                </c:forEach>

            </table>

        </c:when>

        <c:otherwise>

            <p class="empty">You have no booked tickets.</p>

        </c:otherwise>

    </c:choose>

    <a class="back-link"
       href="${pageContext.request.contextPath}/user/dashboard">
        Back to Dashboard
    </a>

</div>

</body>
</html>
