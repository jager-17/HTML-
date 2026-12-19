```


package com.deloitte.service;

import java.util.List;
import java.util.Map;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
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

    private static final Logger logger =
            LoggerFactory.getLogger(UserServiceImpl.class);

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

        logger.info("User registration request received");

        if (userRepository.existsByEmail(request.getEmail())) {
            logger.warn("User registration failed: email already exists");

            throw new DuplicateEmailException(
                    "Email is already registered: " + request.getEmail());
        }

        User user = new User();

        user.setName(request.getName());
        user.setEmail(request.getEmail());
        user.setPassword(request.getPassword());
        user.setProfileImage(request.getProfileImage());
        user.setRole(request.getRole());

        User savedUser = userRepository.save(user);

        logger.info("User registered successfully. User ID: {}",
                savedUser.getUserId());

        return convertToResponse(savedUser);
    }

    @Override
    @Transactional(readOnly = true)
    public UserResponse loginUser(UserLoginRequest request) {

        logger.info("User login request received");

        User user = userRepository.findByEmail(request.getEmail())
                .orElseThrow(() -> {
                    logger.warn("Login failed: user not found");
                    return new UserNotFoundException(
                            "User not found with email: " + request.getEmail());
                });

        if (!user.getPassword().equals(request.getPassword())) {
            logger.warn("Login failed: invalid credentials");
            throw new UserNotFoundException("Invalid email or password");
        }

        if (!user.getName().equals(request.getName())
                || !user.getRole().equals(request.getRole())) {

            logger.warn("Login failed: invalid login details");
            throw new UserNotFoundException("Invalid login details");
        }

        logger.info("User login successful. User ID: {}", user.getUserId());

        return convertToResponse(user);
    }

    @Override
    @Transactional(readOnly = true)
    public List<UserResponse> getAllUsers() {

        logger.info("Fetching all users");

        return userRepository.findAll()
                .stream()
                .map(this::convertToResponse)
                .toList();
    }

    @Override
    @Transactional(readOnly = true)
    public UserResponse getUserById(Long userId) {

        logger.info("Fetching user with ID: {}", userId);

        User user = userRepository.findById(userId)
                .orElseThrow(() -> {
                    logger.warn("User not found. ID: {}", userId);
                    return new UserNotFoundException(
                            "User not found with ID: " + userId);
                });

        return convertToResponse(user);
    }

    @Override
    @Transactional(readOnly = true)
    public List<Map<String, Object>> getUserIssues(Long userId) {

        logger.info("Fetching assigned issues for user ID: {}", userId);

        if (!userRepository.existsById(userId)) {
            logger.warn("Cannot fetch issues. User not found. ID: {}", userId);

            throw new UserNotFoundException(
                    "User not found with ID: " + userId);
        }

        try {
            ApiResponse<List<Map<String, Object>>> response =
                    issueServiceClient.getIssuesByAssigneeId(userId);

            if (response == null || response.getData() == null) {
                logger.warn("No issue data returned for user ID: {}", userId);
                return List.of();
            }

            return response.getData();

        } catch (Exception ex) {
            logger.error("Failed to fetch issues for user ID: {}", userId, ex);
            throw ex;
        }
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

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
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

    private static final Logger logger =
            LoggerFactory.getLogger(UserController.class);

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @PostMapping
    public ResponseEntity<ApiResponse<UserResponse>> registerUser(
            @Valid @RequestBody UserRegistrationRequest request) {

        logger.info("Received user registration request");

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

        logger.info("Received user login request");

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

        logger.info("Received request to fetch all users");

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

        logger.info("Received request to fetch user ID: {}", userId);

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

        logger.info("Received request to fetch issues for user ID: {}", userId);

        List<Map<String, Object>> issues = userService.getUserIssues(userId);

        ApiResponse<List<Map<String, Object>>> response = new ApiResponse<>(
                true,
                "User issues retrieved successfully",
                issues
        );

        return ResponseEntity.ok(response);
    }
}








package com.deloitte.exception;

import java.time.LocalDateTime;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger logger =
            LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(DuplicateEmailException.class)
    public ResponseEntity<Map<String, Object>> handleDuplicateEmail(
            DuplicateEmailException ex) {

        logger.warn("Duplicate email exception: {}", ex.getMessage());

        return buildErrorResponse(
                HttpStatus.CONFLICT,
                ex.getMessage()
        );
    }

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<Map<String, Object>> handleUserNotFound(
            UserNotFoundException ex) {

        logger.warn("User not found exception: {}", ex.getMessage());

        return buildErrorResponse(
                HttpStatus.NOT_FOUND,
                ex.getMessage()
        );
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, Object>> handleValidationErrors(
            MethodArgumentNotValidException ex) {

        logger.warn("Request validation failed");

        Map<String, Object> response = new LinkedHashMap<>();

        response.put("timestamp", LocalDateTime.now());
        response.put("status", HttpStatus.BAD_REQUEST.value());
        response.put("error", "Validation Failed");
        response.put(
                "message",
                ex.getBindingResult()
                        .getFieldErrors()
                        .stream()
                        .map(error -> error.getField() + ": "
                                + error.getDefaultMessage())
                        .toList()
        );

        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)
                .body(response);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, Object>> handleGeneralException(
            Exception ex) {

        logger.error("Unexpected application error occurred", ex);

        return buildErrorResponse(
                HttpStatus.INTERNAL_SERVER_ERROR,
                "An unexpected error occurred"
        );
    }

    private ResponseEntity<Map<String, Object>> buildErrorResponse(
            HttpStatus status,
            String message) {

        Map<String, Object> response = new LinkedHashMap<>();

        response.put("timestamp", LocalDateTime.now());
        response.put("status", status.value());
        response.put("error", status.getReasonPhrase());
        response.put("message", message);

        return ResponseEntity
                .status(status)
                .body(response);
    }
}







package com.deloitte.client;

import java.util.List;
import java.util.Map;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpMethod;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestTemplate;

import com.deloitte.response.ApiResponse;

@Component
public class IssueServiceClient {

    private static final Logger logger =
            LoggerFactory.getLogger(IssueServiceClient.class);

    private final RestTemplate restTemplate;

    public IssueServiceClient(RestTemplate restTemplate) {
        this.restTemplate = restTemplate;
    }

    public ApiResponse<List<Map<String, Object>>> getIssuesByAssigneeId(
            Long assigneeId) {

        logger.info("Calling IssueService for assignee ID: {}", assigneeId);

        try {
            ApiResponse<List<Map<String, Object>>> response =
                    restTemplate.exchange(
                            "http://IssueService/api/issues/assignee/{assigneeId}",
                            HttpMethod.GET,
                            null,
                            new ParameterizedTypeReference<
                                    ApiResponse<List<Map<String, Object>>>>() {},
                            assigneeId
                    ).getBody();

            logger.info("IssueService response received for assignee ID: {}",
                    assigneeId);

            return response;

        } catch (Exception ex) {
            logger.error("IssueService call failed for assignee ID: {}",
                    assigneeId, ex);

            throw ex;
        }
    }
}



