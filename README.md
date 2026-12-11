
package com.flightreservation.model;

import java.sql.Date;

public class Ticket {

    private Long pnrNo;
    private Long bookingId;
    private String passengerName;
    private String gender;
    private int age;
    private Date journeyDate;
    private String seatNo;

    // Default Constructor
    public Ticket() {
    }

    // Parameterized Constructor
    public Ticket(Long pnrNo, Long bookingId, String passengerName,
                  String gender, int age, Date journeyDate, String seatNo) {

        this.pnrNo = pnrNo;
        this.bookingId = bookingId;
        this.passengerName = passengerName;
        this.gender = gender;
        this.age = age;
        this.journeyDate = journeyDate;
        this.seatNo = seatNo;
    }

    public Long getPnrNo() {
        return pnrNo;
    }

    public void setPnrNo(Long pnrNo) {
        this.pnrNo = pnrNo;
    }

    public Long getBookingId() {
        return bookingId;
    }

    public void setBookingId(Long bookingId) {
        this.bookingId = bookingId;
    }

    public String getPassengerName() {
        return passengerName;
    }

    public void setPassengerName(String passengerName) {
        this.passengerName = passengerName;
    }

    public String getGender() {
        return gender;
    }

    public void setGender(String gender) {
        this.gender = gender;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public Date getJourneyDate() {
        return journeyDate;
    }

    public void setJourneyDate(Date journeyDate) {
        this.journeyDate = journeyDate;
    }

    public String getSeatNo() {
        return seatNo;
    }

    public void setSeatNo(String seatNo) {
        this.seatNo = seatNo;
    }
}
