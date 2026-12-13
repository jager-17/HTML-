```

package com.flightreservation.contoller;

import static org.junit.Assert.assertEquals;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import jakarta.servlet.http.HttpSession;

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
public class LoginControllerTest {

    @Mock
    private UserService userService;

    @Mock
    private HttpSession session;

    @Mock
    private Model model;

    @InjectMocks
    private LoginController loginController;

    private User user;

    @Before
    public void setUp() {

        user = new User();

        user.setUserId(1L);
        user.setEmail("test@gmail.com");
        user.setPassword("test123");
        user.setRole("USER");
    }

    // Test 1: Show Login Page
    @Test
    public void testShowLoginPage() {

        String result = loginController.showLoginPage();

        assertEquals("auth/login", result);
    }

    // Test 2: Successful USER Login
    @Test
    public void testLoginUserSuccessfully() {

        when(userService.findByEmail("test@gmail.com"))
                .thenReturn(user);

        String result = loginController.loginUser(
                "test@gmail.com",
                "test123",
                "USER",
                session,
                model
        );

        assertEquals("redirect:/user/dashboard", result);

        verify(session).setAttribute("userId", 1L);
        verify(session).setAttribute("userRole", "USER");
    }

    // Test 3: Successful ADMIN Login
    @Test
    public void testAdminLoginSuccessfully() {

        user.setRole("ADMIN");

        when(userService.findByEmail("test@gmail.com"))
                .thenReturn(user);

        String result = loginController.loginUser(
                "test@gmail.com",
                "test123",
                "ADMIN",
                session,
                model
        );

        assertEquals("redirect:/admin/dashboard", result);

        verify(session).setAttribute("userId", 1L);
        verify(session).setAttribute("userRole", "ADMIN");
    }

    // Test 4: Invalid Password
    @Test
    public void testLoginWithInvalidPassword() {

        when(userService.findByEmail("test@gmail.com"))
                .thenReturn(user);

        String result = loginController.loginUser(
                "test@gmail.com",
                "wrong123",
                "USER",
                session,
                model
        );

        assertEquals("auth/login", result);

        verify(model).addAttribute(
                "errorMessage",
                "Invalid Email, Password or Role!"
        );
    }

    // Test 5: User Does Not Exist
    @Test
    public void testLoginWithInvalidEmail() {

        when(userService.findByEmail("wrong@gmail.com"))
                .thenReturn(null);

        String result = loginController.loginUser(
                "wrong@gmail.com",
                "test123",
                "USER",
                session,
                model
        );

        assertEquals("auth/login", result);

        verify(model).addAttribute(
                "errorMessage",
                "Invalid Email, Password or Role!"
        );
    }

    // Test 6: Incorrect Role
    @Test
    public void testLoginWithIncorrectRole() {

        when(userService.findByEmail("test@gmail.com"))
                .thenReturn(user);

        String result = loginController.loginUser(
                "test@gmail.com",
                "test123",
                "ADMIN",
                session,
                model
        );

        assertEquals("auth/login", result);

        verify(model).addAttribute(
                "errorMessage",
                "Invalid Email, Password or Role!"
        );
    }
}
