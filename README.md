```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>

<div style="background-color:#1d3557; padding:18px; color:white;">

    <h2 style="margin:0;">
        Flight Reservation System
    </h2>

    <p style="margin:5px 0 0;">
        Your Journey, Our Responsibility
    </p>

    <nav style="margin-top:15px;">

        <a href="${pageContext.request.contextPath}/user/dashboard"
           style="color:white; margin-right:20px; text-decoration:none;">
            Home
        </a>

        <a href="${pageContext.request.contextPath}/flights/search"
           style="color:white; margin-right:20px; text-decoration:none;">
            Search Flights
        </a>

        <a href="${pageContext.request.contextPath}/booking/my-bookings"
           style="color:white; margin-right:20px; text-decoration:none;">
            My Bookings
        </a>

        <a href="${pageContext.request.contextPath}/tickets/my-tickets"
           style="color:white; text-decoration:none;">
            My Tickets
        </a>

    </nav>

</div>
