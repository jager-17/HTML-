```
package com.deloitte.service;

import com.deloitte.dto.IssueRequest;
import com.deloitte.dto.IssueResponse;

import java.util.List;

public interface IssueService {

    IssueResponse createIssue(IssueRequest request);

    IssueResponse getIssueById(Long id);

    List<IssueResponse> getAllIssues();

    IssueResponse updateIssue(Long id, IssueRequest request);

    List<IssueResponse> getIssuesByProjectId(Long projectId);

    List<IssueResponse> getIssuesByOwnerId(Long ownerId);

    List<IssueResponse> getIssuesByAssigneeId(Long assigneeId);
}






package com.deloitte.service;

import com.deloitte.dto.IssueRequest;
import com.deloitte.dto.IssueResponse;
import com.deloitte.entity.Issue;
import com.deloitte.enums.Status;
import com.deloitte.exception.InvalidIssueException;
import com.deloitte.exception.IssueNotFoundException;
import com.deloitte.repository.IssueRepository;

import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.List;

@Service
public class IssueServiceImpl implements IssueService {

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

        return convertToResponse(savedIssue);
    }

    @Override
    public IssueResponse getIssueById(Long id) {

        Issue issue = issueRepository.findById(id)
                .orElseThrow(() ->
                        new IssueNotFoundException(
                                "Issue not found with ID: " + id
                        )
                );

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
                .orElseThrow(() ->
                        new IssueNotFoundException(
                                "Issue not found with ID: " + id
                        )
                );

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
            throw new InvalidIssueException("Summary is required");
        }

        if (request.getProjectId() == null) {
            throw new InvalidIssueException("Project ID is required");
        }

        if (request.getAssigneeId() == null) {
            throw new InvalidIssueException("Assignee ID is required");
        }

        if (request.getCreatedBy() == null) {
            throw new InvalidIssueException("Created by user ID is required");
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







package com.deloitte.controller;

import com.deloitte.dto.IssueRequest;
import com.deloitte.dto.IssueResponse;
import com.deloitte.response.ApiResponse;
import com.deloitte.service.IssueService;

import jakarta.validation.Valid;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/issues")
public class IssueController {

    private final IssueService issueService;

    public IssueController(IssueService issueService) {
        this.issueService = issueService;
    }

    // Create Issue
    @PostMapping
    public ResponseEntity<ApiResponse<IssueResponse>> createIssue(
            @Valid @RequestBody IssueRequest request) {

        IssueResponse response = issueService.createIssue(request);

        return ResponseEntity.status(HttpStatus.CREATED)
                .body(new ApiResponse<>(
                        true,
                        "Issue created successfully",
                        response
                ));
    }

    // Get Issue By ID
    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<IssueResponse>> getIssueById(
            @PathVariable Long id) {

        IssueResponse response = issueService.getIssueById(id);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Issue retrieved successfully",
                        response
                )
        );
    }

    // Get All Issues
    @GetMapping
    public ResponseEntity<ApiResponse<List<IssueResponse>>> getAllIssues() {

        List<IssueResponse> response = issueService.getAllIssues();

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Issues retrieved successfully",
                        response
                )
        );
    }

    // Update Issue
    @PutMapping("/{id}")
    public ResponseEntity<ApiResponse<IssueResponse>> updateIssue(
            @PathVariable Long id,
            @RequestBody IssueRequest request) {

        IssueResponse response = issueService.updateIssue(id, request);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Issue updated successfully",
                        response
                )
        );
    }

    // Get Issues By Project ID
    @GetMapping("/project/{projectId}")
    public ResponseEntity<ApiResponse<List<IssueResponse>>> getIssuesByProjectId(
            @PathVariable Long projectId) {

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

    // Get Issues By Owner ID
    @GetMapping("/owner/{ownerId}")
    public ResponseEntity<ApiResponse<List<IssueResponse>>> getIssuesByOwnerId(
            @PathVariable Long ownerId) {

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

    // Get Issues By Assignee ID
    @GetMapping("/assignee/{assigneeId}")
    public ResponseEntity<ApiResponse<List<IssueResponse>>> getIssuesByAssigneeId(
            @PathVariable Long assigneeId) {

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





