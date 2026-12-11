
package com.flightreservation.model;

import java.math.BigDecimal;
import java.sql.Timestamp;

public class Booking {

    private Long bookingId;
    private Long userId;
    private Long flightId;
    private Timestamp bookingDate;
    private BigDecimal totalAmount;
    private String bookingStatus;

    // Default Constructor
    public Booking() {
    }

    // Parameterized Constructor
    public Booking(Long bookingId, Long userId, Long flightId,
                   Timestamp bookingDate, BigDecimal totalAmount,
                   String bookingStatus) {

        this.bookingId = bookingId;
        this.userId = userId;
        this.flightId = flightId;
        this.bookingDate = bookingDate;
        this.totalAmount = totalAmount;
        this.bookingStatus = bookingStatus;
    }

    public Long getBookingId() {
        return bookingId;
    }

    public void setBookingId(Long bookingId) {
        this.bookingId = bookingId;
    }

    public Long getUserId() {
        return userId;
    }

    public void setUserId(Long userId) {
        this.userId = userId;
    }

    public Long getFlightId() {
        return flightId;
    }

    public void setFlightId(Long flightId) {
        this.flightId = flightId;
    }

    public Timestamp getBookingDate() {
        return bookingDate;
    }

    public void setBookingDate(Timestamp bookingDate) {
        this.bookingDate = bookingDate;
    }

    public BigDecimal getTotalAmount() {
        return totalAmount;
    }

    public void setTotalAmount(BigDecimal totalAmount) {
        this.totalAmount = totalAmount;
    }

    public String getBookingStatus() {
        return bookingStatus;
    }

    public void setBookingStatus(String bookingStatus) {
        this.bookingStatus = bookingStatus;
    }
}
