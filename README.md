```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>

<!DOCTYPE html>
<html>
<head>
    <title>Admin Dashboard</title>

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

    <h2>Admin Dashboard</h2>

    <p>Welcome to the Flight Reservation System Admin Panel.</p>

    <div class="menu">

        <a href="${pageContext.request.contextPath}/admin/flights">
            View All Flights
        </a>

        <a href="${pageContext.request.contextPath}/admin/add-flight">
            Add New Flight
        </a>

        <a href="${pageContext.request.contextPath}/logout">
            Logout
        </a>

    </div>

</div>

</body>
</html>
