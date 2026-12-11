package com.flightreservation.controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;

import com.flightreservation.form.SignupForm;
import com.flightreservation.model.User;
import com.flightreservation.service.UserService;

@Controller
public class SignupController {

    @Autowired
    private UserService userService;

    @GetMapping("/signup")
    public String showSignupPage(Model model) {

        model.addAttribute("signupForm", new SignupForm());

        return "auth/signup";
    }

    @PostMapping("/signup")
    public String registerUser(
            @ModelAttribute("signupForm") SignupForm signupForm,
            Model model) {

        User existingUser = userService.findByEmail(signupForm.getEmail());

        if (existingUser != null) {
            model.addAttribute("errorMessage", "Email is already registered.");
            return "auth/signup";
        }

        User user = new User();

        user.setEmail(signupForm.getEmail());
        user.setPassword(signupForm.getPassword());
        user.setRole("USER");

        int result = userService.saveUser(user);

        if (result > 0) {
            return "redirect:/login";
        }

        model.addAttribute("errorMessage", "Registration failed. Please try again.");

        return "auth/signup";
    }
}
