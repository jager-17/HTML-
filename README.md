```
DELETE FROM users
WHERE email = 'admin@flightreservation.com'
AND role = 'ADMIN';


package com.flightreservation.contoller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.ModelAttribute;

import com.flightreservation.model.User;
import com.flightreservation.service.UserService;

@Controller
public class SignupController {

    @Autowired
    private UserService userService;

    @GetMapping("/signup")
    public String showSignupPage(Model model) {
        model.addAttribute("user", new User());
        return "auth/signup";
    }

    @PostMapping("/signup")
    public String registerUser(@ModelAttribute("user") User user,
                               Model model) {

        if (userService.findByEmail(user.getEmail()) != null) {
            model.addAttribute("errorMessage",
                    "Email already registered!");
            return "auth/signup";
        }

        userService.saveUser(user);

        return "redirect:/login";
    }
}



<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
<%@ taglib prefix="c" uri="jakarta.tags.core" %>

<!DOCTYPE html>
<html>
<head>
    <title>Register - Flight Reservation</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
        }

        .container {
            width: 350px;
            margin: 100px auto;
            padding: 25px;
            background: white;
            border-radius: 8px;
        }

        h2 {
            text-align: center;
        }

        input, select {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 10px;
            background-color: #007bff;
            color: white;
            border: none;
            cursor: pointer;
        }

        .error {
            color: red;
            text-align: center;
        }

        p {
            text-align: center;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Register</h2>

    <c:if test="${not empty errorMessage}">
        <p class="error">${errorMessage}</p>
    </c:if>

    <form:form action="${pageContext.request.contextPath}/signup"
               method="post"
               modelAttribute="user">

        <form:input path="email"
                    type="email"
                    placeholder="Enter Email"
                    required="required"/>

        <form:input path="password"
                    type="password"
                    placeholder="Enter Password"
                    required="required"/>

        <form:select path="role" required="required">
            <form:option value="" label="Select Role"/>
            <form:option value="USER" label="USER"/>
            <form:option value="ADMIN" label="ADMIN"/>
        </form:select>

        <button type="submit">Register</button>

    </form:form>

    <p>
        Already have an account?
        <a href="${pageContext.request.contextPath}/login">Login</a>
    </p>

</div>

</body>
</html>





package com.flightreservation.contoller;

import jakarta.servlet.http.HttpSession;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;

import com.flightreservation.model.User;
import com.flightreservation.service.UserService;

@Controller
public class LoginController {

    @Autowired
    private UserService userService;

    @GetMapping("/login")
    public String showLoginPage() {
        return "auth/login";
    }

    @PostMapping("/login")
    public String loginUser(
            @RequestParam("email") String email,
            @RequestParam("password") String password,
            @RequestParam("role") String role,
            HttpSession session,
            Model model) {

        User user = userService.findByEmail(email);

        if (user != null
                && user.getPassword().equals(password)
                && user.getRole().equals(role)) {

            session.setAttribute("userId", user.getUserId());
            session.setAttribute("userRole", user.getRole());

            if (role.equals("ADMIN")) {
                return "redirect:/admin/dashboard";
            } else {
                return "redirect:/user/dashboard";
            }
        }

        model.addAttribute("errorMessage",
                "Invalid Email, Password or Role!");

        return "auth/login";
    }
}





<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="c" uri="jakarta.tags.core" %>

<!DOCTYPE html>
<html>
<head>
    <title>Login - Flight Reservation</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
        }

        .container {
            width: 350px;
            margin: 100px auto;
            padding: 25px;
            background: white;
            border-radius: 8px;
        }

        h2 {
            text-align: center;
        }

        input, select {
            width: 100%;
            padding: 10px;
            margin: 10px 0;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 10px;
            background-color: #007bff;
            color: white;
            border: none;
            cursor: pointer;
        }

        .error {
            color: red;
            text-align: center;
        }

        p {
            text-align: center;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Login</h2>

    <c:if test="${not empty errorMessage}">
        <p class="error">${errorMessage}</p>
    </c:if>

    <form action="${pageContext.request.contextPath}/login"
          method="post">

        <input type="email"
               name="email"
               placeholder="Enter Email"
               required>

        <input type="password"
               name="password"
               placeholder="Enter Password"
               required>

        <select name="role" required>
            <option value="">Select Role</option>
            <option value="USER">USER</option>
            <option value="ADMIN">ADMIN</option>
        </select>

        <button type="submit">Login</button>

    </form>

    <p>
        Don't have an account?
        <a href="${pageContext.request.contextPath}/signup">Register</a>
    </p>

</div>

</body>
</html>








