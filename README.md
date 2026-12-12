```
<%@ page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Flight Reservation System</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #f2f6fc;
        }

        .navbar {
            background-color: #142d4e;
            color: white;
            padding: 18px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .navbar h2 {
            margin: 0;
        }

        .navbar a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
        }

        .container {
            width: 70%;
            margin: 90px auto;
            text-align: center;
        }

        .container h1 {
            color: #142d4e;
            font-size: 34px;
        }

        .container p {
            color: #555;
            margin-bottom: 35px;
        }

        .search-box {
            background-color: white;
            padding: 35px;
            border-radius: 10px;
            box-shadow: 0 3px 12px rgba(0, 0, 0, 0.1);
        }

        .search-box form {
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .search-box input {
            padding: 13px;
            width: 30%;
            border: 1px solid #ccc;
            border-radius: 5px;
            box-sizing: border-box;
        }

        .search-box button {
            padding: 13px 25px;
            background-color: #1769aa;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        .search-box button:hover {
            background-color: #104d80;
        }

        .footer {
            text-align: center;
            padding: 20px;
            color: #666;
        }
    </style>
</head>

<body>

    <div class="navbar">

        <h2>Flight Reservation</h2>

        <div>
            <a href="${pageContext.request.contextPath}/login">Login</a>

            <a href="${pageContext.request.contextPath}/signup">Sign Up</a>
        </div>

    </div>

    <div class="container">

        <h1>Find Your Next Flight</h1>

        <p>Search flights and plan your journey with us.</p>

        <div class="search-box">

            <form action="${pageContext.request.contextPath}/flights/search"
                  method="post">

                <input type="text"
                       name="source"
                       placeholder="Enter Source"
                       required>

                <input type="text"
                       name="destination"
                       placeholder="Enter Destination"
                       required>

                <input type="date"
                       name="journeyDate"
                       required>

                <button type="submit">Search Flights</button>

            </form>

        </div>

    </div>

    <div class="footer">
        <p>Flight Reservation System</p>
    </div>

</body>
</html>
