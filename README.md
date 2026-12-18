```

package com.deloitte.client;

import com.deloitte.dto.IssueResponse;
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

import java.util.List;

@FeignClient(name = "IssueService")
public interface IssueServiceClient {

    @GetMapping("/api/issues/project/{projectId}")
    List<IssueResponse> getIssuesByProjectId(
            @PathVariable("projectId") Long projectId
    );
}





package com.deloitte.service;

import com.deloitte.client.IssueServiceClient;
import com.deloitte.dto.IssueResponse;
import com.deloitte.dto.ProjectRequest;
import com.deloitte.dto.ProjectResponse;
import com.deloitte.entity.Project;
import com.deloitte.exception.InvalidProjectException;
import com.deloitte.exception.ProjectNotFoundException;
import com.deloitte.repository.ProjectRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
@Transactional
public class ProjectServiceImpl implements ProjectService {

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

        validateProjectDates(request);

        Project project = new Project(
                request.getProjectName(),
                request.getProductOwnerId(),
                request.getStartDate(),
                request.getEndDate()
        );

        Project savedProject = projectRepository.save(project);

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

        Project project = findProjectById(projectId);

        validateProjectDates(request);

        project.setProjectName(request.getProjectName());
        project.setProductOwnerId(request.getProductOwnerId());
        project.setStartDate(request.getStartDate());
        project.setEndDate(request.getEndDate());

        Project updatedProject = projectRepository.save(project);

        return convertToResponse(updatedProject);
    }

    @Override
    public void deleteProject(Long projectId) {

        Project project = findProjectById(projectId);

        projectRepository.delete(project);
    }

    @Override
    @Transactional(readOnly = true)
    public List<IssueResponse> getIssuesByProjectId(Long projectId) {

        findProjectById(projectId);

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
                .orElseThrow(() ->
                        new ProjectNotFoundException(
                                "Project not found with ID: " + projectId
                        )
                );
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

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/projects")
public class ProjectController {

    private final ProjectService projectService;

    public ProjectController(ProjectService projectService) {
        this.projectService = projectService;
    }

    @PostMapping
    public ResponseEntity<ApiResponse<ProjectResponse>> createProject(
            @Valid @RequestBody ProjectRequest request) {

        ProjectResponse response = projectService.createProject(request);

        return ResponseEntity.status(HttpStatus.CREATED)
                .body(new ApiResponse<>(
                        true,
                        "Project created successfully",
                        response
                ));
    }

    @GetMapping
    public ResponseEntity<ApiResponse<List<ProjectResponse>>> getAllProjects() {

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

        ProjectResponse project =
                projectService.updateProject(projectId, request);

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

        projectService.deleteProject(projectId);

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


