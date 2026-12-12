```
<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       https://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/context
       https://www.springframework.org/schema/context/spring-context.xsd
       http://www.springframework.org/schema/mvc
       https://www.springframework.org/schema/mvc/spring-mvc.xsd">

    <!-- Scan the actual controller package -->
    <context:component-scan base-package="com.flightreservation.contoller"/>

    <!-- Enable Spring MVC annotations -->
    <mvc:annotation-driven/>

    <!-- JSP View Resolver -->
    <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/views/"/>
        <property name="suffix" value=".jsp"/>
    </bean>

</beans>


package com.flightreservation.contoller;

import jakarta.servlet.http.HttpSession;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class UserController {

    @GetMapping("/user/dashboard")
    public String showUserDashboard(HttpSession session) {

        Long userId = (Long) session.getAttribute("userId");

        String role = (String) session.getAttribute("userRole");

        if (userId == null) {
            return "redirect:/login";
        }

        if (!"USER".equalsIgnoreCase(role)) {
            return "redirect:/login";
        }

        return "user/user-dashboard";
    }

    @GetMapping("/logout")
    public String logout(HttpSession session) {

        session.invalidate();

        return "redirect:/login";
    }
}




package com.flightreservation.contoller;

import java.sql.Date;
import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import com.flightreservation.form.FlightSearchForm;
import com.flightreservation.model.Flight;
import com.flightreservation.service.FlightService;

@Controller
@RequestMapping("/flights")
public class FlightController {

    @Autowired
    private FlightService flightService;

    // Display flight search page
    @GetMapping("/search")
    public String showSearchPage(Model model) {

        model.addAttribute("flightSearchForm", new FlightSearchForm());

        return "user/search-flights";
    }

    // Process flight search
    @PostMapping("/search")
    public String searchFlights(
            @ModelAttribute("flightSearchForm") FlightSearchForm flightSearchForm,
            Model model) {

        if (flightSearchForm.getSource() == null
                || flightSearchForm.getSource().isBlank()
                || flightSearchForm.getDestination() == null
                || flightSearchForm.getDestination().isBlank()
                || flightSearchForm.getJourneyDate() == null
                || flightSearchForm.getJourneyDate().isBlank()) {

            model.addAttribute("error", "Please enter all flight search details.");

            return "user/search-flights";
        }

        if (flightSearchForm.getSource()
                .equalsIgnoreCase(flightSearchForm.getDestination())) {

            model.addAttribute("error",
                    "Source and destination cannot be the same.");

            return "user/search-flights";
        }

        try {

            Date journeyDate =
                    Date.valueOf(flightSearchForm.getJourneyDate());

            List<Flight> flights = flightService.searchFlights(
                    flightSearchForm.getSource(),
                    flightSearchForm.getDestination(),
                    journeyDate);

            model.addAttribute("flights", flights);

            if (flights == null || flights.isEmpty()) {
                model.addAttribute("message",
                        "No flights available for the selected route and date.");
            }

            return "user/search-flights";

        } catch (IllegalArgumentException e) {

            model.addAttribute("error",
                    "Please enter a valid journey date.");

            return "user/search-flights";
        }
    }
}




