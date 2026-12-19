```
package com.deloitte.service;

import com.deloitte.client.IssueServiceClient;
import com.deloitte.dto.IssueResponse;
import com.deloitte.dto.ProjectRequest;
import com.deloitte.dto.ProjectResponse;
import com.deloitte.entity.Project;
import com.deloitte.exception.InvalidProjectException;
import com.deloitte.exception.ProjectNotFoundException;
import com.deloitte.repository.ProjectRepository;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
@Transactional
public class ProjectServiceImpl implements ProjectService {

    private static final Logger logger =
            LoggerFactory.getLogger(ProjectServiceImpl.class);

    private final ProjectRepository projectRepository;
    private final IssueServiceClient issueServiceClient;

    public ProjectServiceImpl(
            ProjectRepository projectRepository,
            IssueServiceClient issueServiceClient) {

        this.projectRepository = projectRepository;
        this.issueServiceClient = issueServiceClient;
    }

    @Override
    public ProjectResponse createProject(ProjectRequest request) {

        logger.info("Creating new project");

        validateProjectDates(request);

        Project project = new Project(
                request.getProjectName(),
                request.getProductOwnerId(),
                request.getStartDate(),
                request.getEndDate()
        );

        Project savedProject = projectRepository.save(project);

        logger.info("Project created successfully with ID: {}",
                savedProject.getProjectId());

        return convertToResponse(savedProject);
    }

    @Override
    @Transactional(readOnly = true)
    public List<ProjectResponse> getAllProjects() {

        return projectRepository.findAll()
                .stream()
                .map(this::convertToResponse)
                .toList();
    }

    @Override
    @Transactional(readOnly = true)
    public ProjectResponse getProjectById(Long projectId) {

        Project project = findProjectById(projectId);

        return convertToResponse(project);
    }

    @Override
    public ProjectResponse updateProject(
            Long projectId,
            ProjectRequest request) {

        logger.info("Updating project with ID: {}", projectId);

        Project project = findProjectById(projectId);

        validateProjectDates(request);

        project.setProjectName(request.getProjectName());
        project.setProductOwnerId(request.getProductOwnerId());
        project.setStartDate(request.getStartDate());
        project.setEndDate(request.getEndDate());

        Project updatedProject = projectRepository.save(project);

        logger.info("Project updated successfully with ID: {}", projectId);

        return convertToResponse(updatedProject);
    }

    @Override
    public void deleteProject(Long projectId) {

        Project project = findProjectById(projectId);

        projectRepository.delete(project);

        logger.info("Project deleted successfully with ID: {}", projectId);
    }

    @Override
    @Transactional(readOnly = true)
    public List<IssueResponse> getIssuesByProjectId(Long projectId) {

        findProjectById(projectId);

        logger.info("Fetching issues for project ID: {}", projectId);

        return issueServiceClient.getIssuesByProjectId(projectId);
    }

    @Override
    @Transactional(readOnly = true)
    public List<ProjectResponse> getProjectsByOwnerId(Long ownerId) {

        return projectRepository.findByProductOwnerId(ownerId)
                .stream()
                .map(this::convertToResponse)
                .toList();
    }

    private Project findProjectById(Long projectId) {

        return projectRepository.findById(projectId)
                .orElseThrow(() -> {
                    logger.warn("Project not found with ID: {}", projectId);

                    return new ProjectNotFoundException(
                            "Project not found with ID: " + projectId
                    );
                });
    }

    private void validateProjectDates(ProjectRequest request) {

        if (request.getStartDate() != null
                && request.getEndDate() != null
                && request.getEndDate().isBefore(request.getStartDate())) {

            throw new InvalidProjectException(
                    "End date cannot be before start date"
            );
        }
    }

    private ProjectResponse convertToResponse(Project project) {

        return new ProjectResponse(
                project.getProjectId(),
                project.getProjectName(),
                project.getProductOwnerId(),
                project.getStartDate(),
                project.getEndDate()
        );
    }
}






package com.deloitte.controller;

import com.deloitte.dto.IssueResponse;
import com.deloitte.dto.ProjectRequest;
import com.deloitte.dto.ProjectResponse;
import com.deloitte.response.ApiResponse;
import com.deloitte.service.ProjectService;

import jakarta.validation.Valid;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/projects")
public class ProjectController {

    private static final Logger logger =
            LoggerFactory.getLogger(ProjectController.class);

    private final ProjectService projectService;

    public ProjectController(ProjectService projectService) {
        this.projectService = projectService;
    }

    @PostMapping
    public ResponseEntity<ApiResponse<ProjectResponse>> createProject(
            @Valid @RequestBody ProjectRequest request) {

        logger.info("Received request to create a project");

        ProjectResponse response = projectService.createProject(request);

        logger.info("Project created successfully");

        return ResponseEntity.status(HttpStatus.CREATED)
                .body(new ApiResponse<>(
                        true,
                        "Project created successfully",
                        response
                ));
    }

    @GetMapping
    public ResponseEntity<ApiResponse<List<ProjectResponse>>> getAllProjects() {

        logger.info("Fetching all projects");

        List<ProjectResponse> projects = projectService.getAllProjects();

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Projects retrieved successfully",
                        projects
                )
        );
    }

    @GetMapping("/{projectId}")
    public ResponseEntity<ApiResponse<ProjectResponse>> getProjectById(
            @PathVariable Long projectId) {

        logger.info("Fetching project with ID: {}", projectId);

        ProjectResponse project = projectService.getProjectById(projectId);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Project retrieved successfully",
                        project
                )
        );
    }

    @PutMapping("/{projectId}")
    public ResponseEntity<ApiResponse<ProjectResponse>> updateProject(
            @PathVariable Long projectId,
            @Valid @RequestBody ProjectRequest request) {

        logger.info("Updating project with ID: {}", projectId);

        ProjectResponse project =
                projectService.updateProject(projectId, request);

        logger.info("Project updated successfully with ID: {}", projectId);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Project updated successfully",
                        project
                )
        );
    }

    @DeleteMapping("/{projectId}")
    public ResponseEntity<ApiResponse<Void>> deleteProject(
            @PathVariable Long projectId) {

        logger.info("Deleting project with ID: {}", projectId);

        projectService.deleteProject(projectId);

        logger.info("Project deleted successfully with ID: {}", projectId);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Project deleted successfully",
                        null
                )
        );
    }

    @GetMapping("/{projectId}/issues")
    public ResponseEntity<ApiResponse<List<IssueResponse>>> getIssuesByProjectId(
            @PathVariable Long projectId) {

        logger.info("Fetching issues for project ID: {}", projectId);

        List<IssueResponse> issues =
                projectService.getIssuesByProjectId(projectId);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Project issues retrieved successfully",
                        issues
                )
        );
    }

    @GetMapping("/owner/{ownerId}")
    public ResponseEntity<ApiResponse<List<ProjectResponse>>> getProjectsByOwnerId(
            @PathVariable Long ownerId) {

        logger.info("Fetching projects for owner ID: {}", ownerId);

        List<ProjectResponse> projects =
                projectService.getProjectsByOwnerId(ownerId);

        return ResponseEntity.ok(
                new ApiResponse<>(
                        true,
                        "Owner projects retrieved successfully",
                        projects
                )
        );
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

    @ExceptionHandler(ProjectNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleProjectNotFound(
            ProjectNotFoundException ex) {

        logger.warn("Project not found: {}", ex.getMessage());

        ErrorResponse response = new ErrorResponse(
                HttpStatus.NOT_FOUND.value(),
                HttpStatus.NOT_FOUND.getReasonPhrase(),
                ex.getMessage()
        );

        return new ResponseEntity<>(response, HttpStatus.NOT_FOUND);
    }

    @ExceptionHandler(InvalidProjectException.class)
    public ResponseEntity<ErrorResponse> handleInvalidProject(
            InvalidProjectException ex) {

        logger.warn("Invalid project request: {}", ex.getMessage());

        ErrorResponse response = new ErrorResponse(
                HttpStatus.BAD_REQUEST.value(),
                HttpStatus.BAD_REQUEST.getReasonPhrase(),
                ex.getMessage()
        );

        return new ResponseEntity<>(response, HttpStatus.BAD_REQUEST);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationException(
            MethodArgumentNotValidException ex) {

        String message = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(error -> error.getField() + ": "
                        + error.getDefaultMessage())
                .findFirst()
                .orElse("Invalid request data");

        logger.warn("Request validation failed: {}", message);

        ErrorResponse response = new ErrorResponse(
                HttpStatus.BAD_REQUEST.value(),
                HttpStatus.BAD_REQUEST.getReasonPhrase(),
                message
        );

        return new ResponseEntity<>(response, HttpStatus.BAD_REQUEST);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGlobalException(
            Exception ex) {

        logger.error("Unexpected error occurred", ex);

        ErrorResponse response = new ErrorResponse(
                HttpStatus.INTERNAL_SERVER_ERROR.value(),
                HttpStatus.INTERNAL_SERVER_ERROR.getReasonPhrase(),
                "An unexpected error occurred"
        );

        return new ResponseEntity<>(
                response,
                HttpStatus.INTERNAL_SERVER_ERROR
        );
    }
}
