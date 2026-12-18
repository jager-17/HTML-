```




package com.deloitte.service;

import java.util.List;
import java.util.Map;

import com.deloitte.dto.UserLoginRequest;
import com.deloitte.dto.UserRegistrationRequest;
import com.deloitte.dto.UserResponse;

public interface UserService {

    UserResponse registerUser(UserRegistrationRequest request);

    UserResponse loginUser(UserLoginRequest request);

    List<UserResponse> getAllUsers();

    UserResponse getUserById(Long userId);

    List<Map<String, Object>> getUserIssues(Long userId);
}







package com.deloitte.service;

import java.util.List;
import java.util.Map;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.deloitte.client.IssueServiceClient;
import com.deloitte.dto.UserLoginRequest;
import com.deloitte.dto.UserRegistrationRequest;
import com.deloitte.dto.UserResponse;
import com.deloitte.entity.User;
import com.deloitte.exception.DuplicateEmailException;
import com.deloitte.exception.UserNotFoundException;
import com.deloitte.repository.UserRepository;
import com.deloitte.response.ApiResponse;

@Service
@Transactional
public class UserServiceImpl implements UserService {

    private final UserRepository userRepository;
    private final IssueServiceClient issueServiceClient;

    public UserServiceImpl(
            UserRepository userRepository,
            IssueServiceClient issueServiceClient) {

        this.userRepository = userRepository;
        this.issueServiceClient = issueServiceClient;
    }

    @Override
    public UserResponse registerUser(UserRegistrationRequest request) {

        if (userRepository.existsByEmail(request.getEmail())) {
            throw new DuplicateEmailException(
                    "Email is already registered: " + request.getEmail()
            );
        }

        User user = new User();

        user.setName(request.getName());
        user.setEmail(request.getEmail());
        user.setPassword(request.getPassword());
        user.setProfileImage(request.getProfileImage());
        user.setRole(request.getRole());

        User savedUser = userRepository.save(user);

        return convertToResponse(savedUser);
    }

    @Override
    @Transactional(readOnly = true)
    public UserResponse loginUser(UserLoginRequest request) {

        User user = userRepository.findByEmail(request.getEmail())
                .orElseThrow(() -> new UserNotFoundException(
                        "User not found with email: " + request.getEmail()
                ));

        if (!user.getPassword().equals(request.getPassword())) {
            throw new UserNotFoundException("Invalid email or password");
        }

        if (!user.getName().equals(request.getName())
                || !user.getRole().equals(request.getRole())) {

            throw new UserNotFoundException("Invalid login details");
        }

        return convertToResponse(user);
    }

    @Override
    @Transactional(readOnly = true)
    public List<UserResponse> getAllUsers() {

        return userRepository.findAll()
                .stream()
                .map(this::convertToResponse)
                .toList();
    }

    @Override
    @Transactional(readOnly = true)
    public UserResponse getUserById(Long userId) {

        User user = userRepository.findById(userId)
                .orElseThrow(() -> new UserNotFoundException(
                        "User not found with ID: " + userId
                ));

        return convertToResponse(user);
    }

    @Override
    @Transactional(readOnly = true)
    public List<Map<String, Object>> getUserIssues(Long userId) {

        if (!userRepository.existsById(userId)) {
            throw new UserNotFoundException(
                    "User not found with ID: " + userId
            );
        }

        ApiResponse<List<Map<String, Object>>> response =
                issueServiceClient.getIssuesByAssigneeId(userId);

        if (response == null || response.getData() == null) {
            return List.of();
        }

        return response.getData();
    }

    private UserResponse convertToResponse(User user) {

        return new UserResponse(
                user.getUserId(),
                user.getName(),
                user.getEmail(),
                user.getProfileImage(),
                user.getRole()
        );
    }
}






package com.deloitte.controller;

import java.util.List;
import java.util.Map;

import jakarta.validation.Valid;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import com.deloitte.dto.UserLoginRequest;
import com.deloitte.dto.UserRegistrationRequest;
import com.deloitte.dto.UserResponse;
import com.deloitte.response.ApiResponse;
import com.deloitte.service.UserService;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @PostMapping
    public ResponseEntity<ApiResponse<UserResponse>> registerUser(
            @Valid @RequestBody UserRegistrationRequest request) {

        UserResponse user = userService.registerUser(request);

        ApiResponse<UserResponse> response = new ApiResponse<>(
                true,
                "Your account is created successfully",
                user
        );

        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(response);
    }

    @PostMapping("/login")
    public ResponseEntity<ApiResponse<UserResponse>> loginUser(
            @Valid @RequestBody UserLoginRequest request) {

        UserResponse user = userService.loginUser(request);

        ApiResponse<UserResponse> response = new ApiResponse<>(
                true,
                "Login successful",
                user
        );

        return ResponseEntity.ok(response);
    }

    @GetMapping
    public ResponseEntity<ApiResponse<List<UserResponse>>> getAllUsers() {

        List<UserResponse> users = userService.getAllUsers();

        ApiResponse<List<UserResponse>> response = new ApiResponse<>(
                true,
                "Users retrieved successfully",
                users
        );

        return ResponseEntity.ok(response);
    }

    @GetMapping("/{userId}")
    public ResponseEntity<ApiResponse<UserResponse>> getUserById(
            @PathVariable Long userId) {

        UserResponse user = userService.getUserById(userId);

        ApiResponse<UserResponse> response = new ApiResponse<>(
                true,
                "User retrieved successfully",
                user
        );

        return ResponseEntity.ok(response);
    }

    @GetMapping("/{userId}/issues")
    public ResponseEntity<ApiResponse<List<Map<String, Object>>>> getUserIssues(
            @PathVariable Long userId) {

        List<Map<String, Object>> issues = userService.getUserIssues(userId);

        ApiResponse<List<Map<String, Object>>> response = new ApiResponse<>(
                true,
                "User issues retrieved successfully",
                issues
        );

        return ResponseEntity.ok(response);
    }
}



