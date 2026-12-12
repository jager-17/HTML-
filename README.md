```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>

<!DOCTYPE html>
<html>
<head>
    <title>Search Flights</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f5f9;
            margin: 0;
            padding: 30px;
        }

        .container {
            width: 450px;
            margin: 50px auto;
            background-color: white;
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
            margin-top: 5px;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 12px;
            margin-top: 20px;
            background-color: #1d3557;
            color: white;
            border: none;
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

    <h2>Search Flights</h2>

    <p class="error">${error}</p>

    <form:form
        action="${pageContext.request.contextPath}/flights/search"
        method="post"
        modelAttribute="flightSearchForm">

        <label>Source City</label>
        <form:input
            path="source"
            placeholder="Enter departure city"
            required="true"/>

        <label>Destination City</label>
        <form:input
            path="destination"
            placeholder="Enter destination city"
            required="true"/>

        <label>Journey Date</label>
        <form:input
            path="journeyDate"
            type="date"
            required="true"/>

        <button type="submit">Search Flights</button>

    </form:form>

</div>

</body>
</html>
