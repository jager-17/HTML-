```

package com.flightreservation.contoller;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;
import static org.mockito.Mockito.eq;
import static org.mockito.Mockito.any;

import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;

import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.MockitoJUnitRunner;

import org.springframework.ui.Model;

import com.flightreservation.model.User;
import com.flightreservation.service.UserService;

@RunWith(MockitoJUnitRunner.class)
public class SignupControllerTest {

    @Mock
    private UserService userService;

    @Mock
    private Model model;

    @InjectMocks
    private SignupController signupController;

    private User user;

    @Before
    public void setUp() {

        user = new User();

        user.setEmail("test@gmail.com");
        user.setPassword("test123");
        user.setRole("USER");
    }

    // Test 1: Show Signup Page
    @Test
    public void testShowSignupPage() {

        String result = signupController.showSignupPage(model);

        assertEquals("auth/signup", result);

        verify(model).addAttribute(
                eq("user"),
                any(User.class)
        );
    }

    // Test 2: Successful User Registration
    @Test
    public void testRegisterUserSuccessfully() {

        when(userService.findByEmail("test@gmail.com"))
                .thenReturn(null);

        String result = signupController.registerUser(user, model);

        assertEquals("redirect:/login", result);

        verify(userService).saveUser(user);
    }

    // Test 3: Registration With Existing Email
    @Test
    public void testRegisterUserWithExistingEmail() {

        when(userService.findByEmail("test@gmail.com"))
                .thenReturn(user);

        String result = signupController.registerUser(user, model);

        assertEquals("auth/signup", result);

        verify(model).addAttribute(
                "errorMessage",
                "Email already registered!"
        );
    }
}
