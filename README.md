```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>

<!DOCTYPE html>
<html>
<head>
    <title>Add New Flight</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f5f9;
            margin: 0;
            padding: 30px;
        }

        .container {
            max-width: 550px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 8px;
        }

        h2 {
            text-align: center;
            color: #1d3557;
        }

        label {
            display: block;
            margin-top: 15px;
            font-weight: bold;
        }

        input {
            width: 100%;
            padding: 10px;
            margin-top: 6px;
            box-sizing: border-box;
            border: 1px solid #ccc;
            border-radius: 4px;
        }

        button {
            width: 100%;
            padding: 12px;
            margin-top: 20px;
            background-color: #1d3557;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        .back {
            display: block;
            text-align: center;
            margin-top: 15px;
            color: #1d3557;
            text-decoration: none;
        }

        .error {
            color: red;
            margin-top: 10px;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Add New Flight</h2>

    <form:form action="${pageContext.request.contextPath}/admin/add-flight"
               method="post"
               modelAttribute="flight">

        <label>Flight Number</label>
        <form:input path="flightNumber" required="required"/>

        <label>Source</label>
        <form:input path="source" required="required"/>

        <label>Destination</label>
        <form:input path="destination" required="required"/>

        <label>Departure Time</label>
        <form:input path="departureTime" required="required"/>

        <label>Arrival Time</label>
        <form:input path="arrivalTime" required="required"/>

        <label>Journey Date</label>
        <form:input path="journeyDate" required="required"/>

        <label>Total Capacity</label>
        <form:input path="capacity" type="number" required="required"/>

        <label>Price Per Seat (₹)</label>
        <form:input path="pricePerSeat" type="number"
                    step="0.01" required="required"/>

        <button type="submit">Add Flight</button>

    </form:form>

    <a class="back"
       href="${pageContext.request.contextPath}/admin/dashboard">
        Back to Dashboard
    </a>

</div>

</body>
</html>
