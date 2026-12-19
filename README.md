```
package com.deloitte.controller;

import com.deloitte.dto.IssueRequest;
import com.deloitte.dto.IssueResponse;
import com.deloitte.response.ApiResponse;
import com.deloitte.service.IssueService;

import jakarta.validation.Valid;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/issues")
public class IssueController {

    private static final Logger logger =
            LoggerFactory.getLogger(IssueController.class);

    private final IssueService issueService;

    public IssueController(IssueService issueService) {
        this.issueService = issueService;
    }

    @PostMapping
    public ResponseEntity<ApiResponse<IssueResponse>> createIssue(
            @Valid @RequestBody IssueRequest request) {

        logger.info("Received request to create issue");

        IssueResponse response = issueService.createIssue(request);

        logger.info("Issue created successfully with ID: {}", response.getId());

        return ResponseEntity.status(HttpStatus.CREATED)
                .body(new ApiResponse<>(
                        true,
                        "Issue created successfully",
                        response
                ));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<IssueResponse>> getIssueById(
            @PathVariable Long id) {

        logger.info("Fetching issue with ID: {}", id);

        IssueResponse response = issueService.getIssueById(id);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Issue retrieved successfully",
                        response
                )
        );
    }

    @GetMapping
    public ResponseEntity<ApiResponse<List<IssueResponse>>> getAllIssues() {

        logger.info("Fetching all issues");

        List<IssueResponse> response = issueService.getAllIssues();

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Issues retrieved successfully",
                        response
                )
        );
    }

    @PutMapping("/{id}")
    public ResponseEntity<ApiResponse<IssueResponse>> updateIssue(
            @PathVariable Long id,
            @Valid @RequestBody IssueRequest request) {

        logger.info("Received request to update issue with ID: {}", id);

        IssueResponse response = issueService.updateIssue(id, request);

        logger.info("Issue updated successfully with ID: {}", id);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Issue updated successfully",
                        response
                )
        );
    }

    @GetMapping("/project/{projectId}")
    public ResponseEntity<ApiResponse<List<IssueResponse>>> getIssuesByProjectId(
            @PathVariable Long projectId) {

        logger.info("Fetching issues for project ID: {}", projectId);

        List<IssueResponse> response =
                issueService.getIssuesByProjectId(projectId);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Project issues retrieved successfully",
                        response
                )
        );
    }

    @GetMapping("/owner/{ownerId}")
    public ResponseEntity<ApiResponse<List<IssueResponse>>> getIssuesByOwnerId(
            @PathVariable Long ownerId) {

        logger.info("Fetching issues created by owner ID: {}", ownerId);

        List<IssueResponse> response =
                issueService.getIssuesByOwnerId(ownerId);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Owner issues retrieved successfully",
                        response
                )
        );
    }

    @GetMapping("/assignee/{assigneeId}")
    public ResponseEntity<ApiResponse<List<IssueResponse>>> getIssuesByAssigneeId(
            @PathVariable Long assigneeId) {

        logger.info("Fetching issues assigned to user ID: {}", assigneeId);

        List<IssueResponse> response =
                issueService.getIssuesByAssigneeId(assigneeId);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Assignee issues retrieved successfully",
                        response
                )
        );
    }
}




package com.deloitte.service;

import com.deloitte.dto.IssueRequest;
import com.deloitte.dto.IssueResponse;
import com.deloitte.entity.Issue;
import com.deloitte.enums.Status;
import com.deloitte.exception.InvalidIssueException;
import com.deloitte.exception.IssueNotFoundException;
import com.deloitte.repository.IssueRepository;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.List;

@Service
public class IssueServiceImpl implements IssueService {

    private static final Logger logger =
            LoggerFactory.getLogger(IssueServiceImpl.class);

    private final IssueRepository issueRepository;

    public IssueServiceImpl(IssueRepository issueRepository) {
        this.issueRepository = issueRepository;
    }

    @Override
    public IssueResponse createIssue(IssueRequest request) {

        validateIssue(request);

        Issue issue = new Issue();

        issue.setSummary(request.getSummary());
        issue.setDescription(request.getDescription());
        issue.setProjectId(request.getProjectId());
        issue.setAssigneeId(request.getAssigneeId());
        issue.setCreatedBy(request.getCreatedBy());
        issue.setPriority(request.getPriority());

        issue.setStatus(
                request.getStatus() != null
                        ? request.getStatus()
                        : Status.OPEN
        );

        issue.setCreatedAt(
                request.getCreatedAt() != null
                        ? request.getCreatedAt()
                        : LocalDate.now()
        );

        issue.setLastUpdated(LocalDate.now());
        issue.setSprint(request.getSprint());
        issue.setStoryPoint(request.getStoryPoint());
        issue.setTags(request.getTags());
        issue.setType(request.getType());

        Issue savedIssue = issueRepository.save(issue);

        logger.info("Issue created successfully. Issue ID: {}",
                savedIssue.getId());

        return convertToResponse(savedIssue);
    }

    @Override
    public IssueResponse getIssueById(Long id) {

        Issue issue = issueRepository.findById(id)
                .orElseThrow(() -> {
                    logger.warn("Issue not found with ID: {}", id);
                    return new IssueNotFoundException(
                            "Issue not found with ID: " + id
                    );
                });

        return convertToResponse(issue);
    }

    @Override
    public List<IssueResponse> getAllIssues() {

        return issueRepository.findAll()
                .stream()
                .map(this::convertToResponse)
                .toList();
    }

    @Override
    public IssueResponse updateIssue(Long id, IssueRequest request) {

        Issue issue = issueRepository.findById(id)
                .orElseThrow(() -> {
                    logger.warn("Cannot update. Issue not found with ID: {}", id);
                    return new IssueNotFoundException(
                            "Issue not found with ID: " + id
                    );
                });

        if (request.getSummary() != null) {
            issue.setSummary(request.getSummary());
        }

        if (request.getDescription() != null) {
            issue.setDescription(request.getDescription());
        }

        if (request.getProjectId() != null) {
            issue.setProjectId(request.getProjectId());
        }

        if (request.getAssigneeId() != null) {
            issue.setAssigneeId(request.getAssigneeId());
        }

        if (request.getPriority() != null) {
            issue.setPriority(request.getPriority());
        }

        if (request.getStatus() != null) {
            issue.setStatus(request.getStatus());
        }

        if (request.getSprint() != null) {
            issue.setSprint(request.getSprint());
        }

        if (request.getStoryPoint() != null) {
            issue.setStoryPoint(request.getStoryPoint());
        }

        if (request.getTags() != null) {
            issue.setTags(request.getTags());
        }

        if (request.getType() != null) {
            issue.setType(request.getType());
        }

        issue.setLastUpdated(LocalDate.now());

        Issue updatedIssue = issueRepository.save(issue);

        logger.info("Issue updated successfully. Issue ID: {}", id);

        return convertToResponse(updatedIssue);
    }

    @Override
    public List<IssueResponse> getIssuesByProjectId(Long projectId) {

        return issueRepository.findByProjectId(projectId)
                .stream()
                .map(this::convertToResponse)
                .toList();
    }

    @Override
    public List<IssueResponse> getIssuesByOwnerId(Long ownerId) {

        return issueRepository.findByCreatedBy(ownerId)
                .stream()
                .map(this::convertToResponse)
                .toList();
    }

    @Override
    public List<IssueResponse> getIssuesByAssigneeId(Long assigneeId) {

        return issueRepository.findByAssigneeId(assigneeId)
                .stream()
                .map(this::convertToResponse)
                .toList();
    }

    private void validateIssue(IssueRequest request) {

        if (request.getSummary() == null ||
                request.getSummary().isBlank()) {

            logger.warn("Issue validation failed: Summary is missing");

            throw new InvalidIssueException("Summary is required");
        }

        if (request.getProjectId() == null) {
            throw new InvalidIssueException("Project ID is required");
        }

        if (request.getAssigneeId() == null) {
            throw new InvalidIssueException("Assignee ID is required");
        }

        if (request.getCreatedBy() == null) {
            throw new InvalidIssueException(
                    "Created by user ID is required"
            );
        }

        if (request.getPriority() == null) {
            throw new InvalidIssueException("Priority is required");
        }
    }

    private IssueResponse convertToResponse(Issue issue) {

        IssueResponse response = new IssueResponse();

        response.setId(issue.getId());
        response.setSummary(issue.getSummary());
        response.setDescription(issue.getDescription());
        response.setProjectId(issue.getProjectId());
        response.setAssigneeId(issue.getAssigneeId());
        response.setCreatedBy(issue.getCreatedBy());
        response.setPriority(issue.getPriority());
        response.setStatus(issue.getStatus());
        response.setCreatedAt(issue.getCreatedAt());
        response.setLastUpdated(issue.getLastUpdated());
        response.setSprint(issue.getSprint());
        response.setStoryPoint(issue.getStoryPoint());
        response.setTags(issue.getTags());
        response.setType(issue.getType());

        return response;
    }
}









package com.deloitte.exception;

import com.deloitte.response.ErrorResponse;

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

    @ExceptionHandler(IssueNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleIssueNotFound(
            IssueNotFoundException ex) {

        logger.warn("Issue not found: {}", ex.getMessage());

        ErrorResponse error = new ErrorResponse(
                HttpStatus.NOT_FOUND.value(),
                "Issue Not Found",
                ex.getMessage()
        );

        return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
    }

    @ExceptionHandler(InvalidIssueException.class)
    public ResponseEntity<ErrorResponse> handleInvalidIssue(
            InvalidIssueException ex) {

        logger.warn("Invalid issue request: {}", ex.getMessage());

        ErrorResponse error = new ErrorResponse(
                HttpStatus.BAD_REQUEST.value(),
                "Invalid Issue",
                ex.getMessage()
        );

        return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationException(
            MethodArgumentNotValidException ex) {

        String message = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(error ->
                        error.getField() + ": " + error.getDefaultMessage()
                )
                .findFirst()
                .orElse("Validation failed");

        logger.warn("Request validation failed: {}", message);

        ErrorResponse error = new ErrorResponse(
                HttpStatus.BAD_REQUEST.value(),
                "Validation Error",
                message
        );

        return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGlobalException(
            Exception ex) {

        logger.error("Unexpected application error occurred", ex);

        ErrorResponse error = new ErrorResponse(
                HttpStatus.INTERNAL_SERVER_ERROR.value(),
                "Internal Server Error",
                ex.getMessage()
        );

        return new ResponseEntity<>(
                error,
                HttpStatus.INTERNAL_SERVER_ERROR
        );
    }
}
