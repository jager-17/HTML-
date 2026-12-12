```



package com.flightreservation.model;

import java.sql.Date;

import org.springframework.format.annotation.DateTimeFormat;

public class Flight {

    private Long flightId;
    private String flightNumber;
    private String source;
    private String destination;
    private String departureTime;
    private String arrivalTime;
    private int capacity;
    private double pricePerSeat;

    @DateTimeFormat(pattern = "yyyy-MM-dd")
    private Date journeyDate;

    private int availableSeats;

    public Flight() {
    }

    public Flight(Long flightId, String flightNumber, String source,
                  String destination, String departureTime,
                  String arrivalTime, int capacity, double pricePerSeat) {

        this.flightId = flightId;
        this.flightNumber = flightNumber;
        this.source = source;
        this.destination = destination;
        this.departureTime = departureTime;
        this.arrivalTime = arrivalTime;
        this.capacity = capacity;
        this.pricePerSeat = pricePerSeat;
    }

    public Flight(Long flightId, String flightNumber, String source,
                  String destination, String departureTime,
                  String arrivalTime, int capacity, double pricePerSeat,
                  Date journeyDate, int availableSeats) {

        this.flightId = flightId;
        this.flightNumber = flightNumber;
        this.source = source;
        this.destination = destination;
        this.departureTime = departureTime;
        this.arrivalTime = arrivalTime;
        this.capacity = capacity;
        this.pricePerSeat = pricePerSeat;
        this.journeyDate = journeyDate;
        this.availableSeats = availableSeats;
    }

    public Long getFlightId() {
        return flightId;
    }

    public void setFlightId(Long flightId) {
        this.flightId = flightId;
    }

    public String getFlightNumber() {
        return flightNumber;
    }

    public void setFlightNumber(String flightNumber) {
        this.flightNumber = flightNumber;
    }

    public String getSource() {
        return source;
    }

    public void setSource(String source) {
        this.source = source;
    }

    public String getDestination() {
        return destination;
    }

    public void setDestination(String destination) {
        this.destination = destination;
    }

    public String getDepartureTime() {
        return departureTime;
    }

    public void setDepartureTime(String departureTime) {
        this.departureTime = departureTime;
    }

    public String getArrivalTime() {
        return arrivalTime;
    }

    public void setArrivalTime(String arrivalTime) {
        this.arrivalTime = arrivalTime;
    }

    public int getCapacity() {
        return capacity;
    }

    public void setCapacity(int capacity) {
        this.capacity = capacity;
    }

    public double getPricePerSeat() {
        return pricePerSeat;
    }

    public void setPricePerSeat(double pricePerSeat) {
        this.pricePerSeat = pricePerSeat;
    }

    public Date getJourneyDate() {
        return journeyDate;
    }

    public void setJourneyDate(Date journeyDate) {
        this.journeyDate = journeyDate;
    }

    public int getAvailableSeats() {
        return availableSeats;
    }

    public void setAvailableSeats(int availableSeats) {
        this.availableSeats = availableSeats;
    }
}




<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
<%@ taglib prefix="c" uri="jakarta.tags.core" %>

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

        .success {
            color: green;
            text-align: center;
        }

        .error {
            color: red;
            text-align: center;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Add New Flight</h2>

    <c:if test="${not empty successMessage}">
        <p class="success">${successMessage}</p>
    </c:if>

    <c:if test="${not empty errorMessage}">
        <p class="error">${errorMessage}</p>
    </c:if>

    <form:form
        action="${pageContext.request.contextPath}/admin/add-flight"
        method="post"
        modelAttribute="flight">

        <label>Flight Number</label>
        <form:input path="flightNumber" required="required"/>

        <label>Source</label>
        <form:input path="source" required="required"/>

        <label>Destination</label>
        <form:input path="destination" required="required"/>

        <label>Departure Time</label>
        <form:input path="departureTime"
                    type="time"
                    required="required"/>

        <label>Arrival Time</label>
        <form:input path="arrivalTime"
                    type="time"
                    required="required"/>

        <label>Journey Date</label>
        <form:input path="journeyDate"
                    type="date"
                    required="required"/>

        <label>Total Capacity</label>
        <form:input path="capacity"
                    type="number"
                    min="1"
                    required="required"/>

        <label>Price Per Seat (₹)</label>
        <form:input path="pricePerSeat"
                    type="number"
                    step="0.01"
                    min="0"
                    required="required"/>

        <button type="submit">Add Flight</button>

    </form:form>

    <a class="back"
       href="${pageContext.request.contextPath}/admin/dashboard">
        Back to Dashboard
    </a>

</div>

</body>
</html>




package com.flightreservation.contoller;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

import jakarta.servlet.http.HttpSession;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;

import com.flightreservation.form.BookingForm;
import com.flightreservation.form.PassengerForm;
import com.flightreservation.model.Booking;
import com.flightreservation.model.Flight;
import com.flightreservation.model.Ticket;
import com.flightreservation.service.BookingService;
import com.flightreservation.service.FlightService;

@Controller
@RequestMapping("/booking")
public class BookingController {

    @Autowired
    private FlightService flightService;

    @Autowired
    private BookingService bookingService;

    // Display booking form
    @GetMapping("/form")
    public String showBookingForm(
            @RequestParam("flightId") Long flightId,
            @RequestParam("passengerCount") int passengerCount,
            Model model) {

        Flight flight = flightService.findById(flightId);

        if (flight == null || passengerCount <= 0
                || flight.getAvailableSeats() < passengerCount) {
            return "redirect:/flights/search";
        }

        BookingForm bookingForm = new BookingForm();
        bookingForm.setFlightId(flightId);
        bookingForm.setPassengerCount(passengerCount);

        for (int i = 0; i < passengerCount; i++) {
            bookingForm.getPassengers().add(new PassengerForm());
        }

        model.addAttribute("flight", flight);
        model.addAttribute("bookingForm", bookingForm);

        return "user/booking-form";
    }

    // Process flight booking
    @PostMapping("/confirm")
    public String confirmBooking(
            @ModelAttribute("bookingForm") BookingForm bookingForm,
            HttpSession session,
            Model model) {

        Long userId = (Long) session.getAttribute("userId");

        if (userId == null) {
            return "redirect:/login";
        }

        Flight flight = flightService.findById(
                bookingForm.getFlightId());

        if (flight == null) {
            return "redirect:/flights/search";
        }

        List<PassengerForm> passengers =
                bookingForm.getPassengers();

        if (passengers == null || passengers.isEmpty()
                || passengers.size() != bookingForm.getPassengerCount()
                || passengers.size() > flight.getAvailableSeats()) {

            model.addAttribute("flight", flight);
            model.addAttribute("bookingForm", bookingForm);
            model.addAttribute("error",
                    "Invalid passenger details or seat count.");

            return "user/booking-form";
        }

        BigDecimal totalAmount =
                BigDecimal.valueOf(flight.getPricePerSeat())
                .multiply(BigDecimal.valueOf(
                        bookingForm.getPassengerCount()));

        Booking booking = new Booking();
        booking.setUserId(userId);
        booking.setFlightId(flight.getFlightId());
        booking.setTotalAmount(totalAmount);

        List<Ticket> tickets = new ArrayList<>();

        for (PassengerForm passenger : passengers) {

            if (passenger.getPassengerName() == null
                    || passenger.getPassengerName().isBlank()
                    || passenger.getGender() == null
                    || passenger.getGender().isBlank()
                    || passenger.getAge() <= 0) {

                model.addAttribute("flight", flight);
                model.addAttribute("bookingForm", bookingForm);
                model.addAttribute("error",
                        "Please enter valid passenger details.");

                return "user/booking-form";
            }

            Ticket ticket = new Ticket();

            ticket.setPassengerName(
                    passenger.getPassengerName());

            ticket.setGender(passenger.getGender());
            ticket.setAge(passenger.getAge());
            ticket.setJourneyDate(flight.getJourneyDate());
            ticket.setSeatNo("TO BE ASSIGNED");

            tickets.add(ticket);
        }

        try {
            Long bookingId =
                    bookingService.bookFlight(booking, tickets);

            model.addAttribute("bookingId", bookingId);
            model.addAttribute("tickets", tickets);
            model.addAttribute("booking", booking);

            return "user/booking-confirmation";

        } catch (IllegalArgumentException
                | IllegalStateException e) {

            model.addAttribute("flight", flight);
            model.addAttribute("bookingForm", bookingForm);
            model.addAttribute("error", e.getMessage());

            return "user/booking-form";
        }
    }

    // Display My Bookings
    @GetMapping("/my-bookings")
    public String showMyBookings(
            HttpSession session,
            Model model) {

        Long userId = (Long) session.getAttribute("userId");

        if (userId == null) {
            return "redirect:/login";
        }

        List<Booking> bookings =
                bookingService.findByUserId(userId);

        model.addAttribute("bookings", bookings);

        return "user/my-bookings";
    }
}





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

        .empty {
            text-align: center;
            color: #555;
            margin: 30px 0;
        }

        .back {
            display: block;
            text-align: center;
            margin-top: 20px;
            color: #1d3557;
            text-decoration: none;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>My Bookings</h2>

    <c:choose>

        <c:when test="${not empty bookings}">

            <table>
                <thead>
                    <tr>
                        <th>Booking ID</th>
                        <th>Flight ID</th>
                        <th>Booking Date</th>
                        <th>Total Amount (₹)</th>
                        <th>Status</th>
                    </tr>
                </thead>

                <tbody>
                    <c:forEach items="${bookings}" var="booking">
                        <tr>
                            <td>${booking.bookingId}</td>
                            <td>${booking.flightId}</td>
                            <td>${booking.bookingDate}</td>
                            <td>${booking.totalAmount}</td>
                            <td>${booking.bookingStatus}</td>
                        </tr>
                    </c:forEach>
                </tbody>
            </table>

        </c:when>

        <c:otherwise>

            <p class="empty">No bookings yet.</p>

        </c:otherwise>

    </c:choose>

    <a class="back"
       href="${pageContext.request.contextPath}/user/dashboard">
        Back to Dashboard
    </a>

</div>

</body>
</html>



