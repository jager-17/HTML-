package com.flightreservation.controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;

import com.flightreservation.form.LoginForm;
import com.flightreservation.model.User;
import com.flightreservation.service.UserService;

import jakarta.servlet.http.HttpSession;

@Controller
public class LoginController {

    @Autowired
    private UserService userService;

    @GetMapping("/login")
    public String showLoginPage(Model model) {

        model.addAttribute("loginForm", new LoginForm());

        return "auth/login";
    }

    @PostMapping("/login")
    public String loginUser(
            @ModelAttribute("loginForm") LoginForm loginForm,
            HttpSession session,
            Model model) {

        User user = userService.findByEmail(loginForm.getEmail());

        if (user == null || !user.getPassword().equals(loginForm.getPassword())) {

            model.addAttribute("errorMessage", "Invalid email or password.");

            return "auth/login";
        }

        session.setAttribute("userId", user.getUserId());
        session.setAttribute("userRole", user.getRole());

        if ("ADMIN".equalsIgnoreCase(user.getRole())) {
            return "redirect:/admin/dashboard";
        }

        return "redirect:/user/dashboard";
    }
}
