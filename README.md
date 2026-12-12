```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>

<!DOCTYPE html>
<html>
<head>
    <title>User Dashboard</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f5f9;
            margin: 0;
            padding: 30px;
        }

        .container {
            max-width: 800px;
            margin: 50px auto;
            background: white;
            padding: 30px;
            border-radius: 8px;
            text-align: center;
        }

        h2 {
            color: #1d3557;
        }

        .menu {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-top: 30px;
        }

        .menu a {
            display: block;
            padding: 14px;
            background-color: #1d3557;
            color: white;
            text-decoration: none;
            border-radius: 5px;
        }

        .menu a:hover {
            background-color: #274c77;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Welcome to Flight Reservation System</h2>

    <p>Manage your flights and bookings from one place.</p>

    <div class="menu">

        <a href="${pageContext.request.contextPath}/flights/search">
            Search Flights
        </a>

        <a href="${pageContext.request.contextPath}/booking/my-bookings">
            My Bookings
        </a>

        <a href="${pageContext.request.contextPath}/tickets/my-tickets">
            View My Tickets
        </a>

        <a href="${pageContext.request.contextPath}/logout">
            Logout
        </a>

    </div>

</div>

</body>
</html>
