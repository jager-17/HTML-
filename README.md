```

package com.flightreservation.contoller;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertNull;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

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

    @Test
    public void testShowSignupPage() {

        String result = signupController.showSignupPage(model);

        assertEquals("auth/signup", result);

        verify(model).addAttribute(
                "user", 
                org.mockito.ArgumentMatchers.any(User.class)
        );
    }

    @Test
    public void testRegisterUserSuccessfully() {

        when(userService.findByEmail("test@gmail.com"))
                .thenReturn(null);

        String result = signupController.registerUser(user, model);

        assertEquals("redirect:/login", result);

        verify(userService).saveUser(user);
    }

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

        verify(userService, org.mockito.Mockito.never())
                .saveUser(user);
    }
}
