```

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
