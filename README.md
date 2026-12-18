```


package com.deloitte.response;

public class ApiResponse<T> {

    private boolean success;
    private String message;
    private T data;

    public ApiResponse() {
    }

    public ApiResponse(boolean success, String message, T data) {
        this.success = success;
        this.message = message;
        this.data = data;
    }

    public boolean isSuccess() {
        return success;
    }

    public void setSuccess(boolean success) {
        this.success = success;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }

    public T getData() {
        return data;
    }

    public void setData(T data) {
        this.data = data;
    }
}






package com.deloitte.service;

import com.deloitte.dto.IssueResponse;
import com.deloitte.dto.ProjectRequest;
import com.deloitte.dto.ProjectResponse;

import java.util.List;

public interface ProjectService {

    ProjectResponse createProject(ProjectRequest request);

    List<ProjectResponse> getAllProjects();

    ProjectResponse getProjectById(Long projectId);

    ProjectResponse updateProject(Long projectId, ProjectRequest request);

    void deleteProject(Long projectId);

    List<IssueResponse> getIssuesByProjectId(Long projectId);

    List<ProjectResponse> getProjectsByOwnerId(Long ownerId);
}






package com.deloitte.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.cloud.openfeign.EnableFeignClients;

@Configuration
@EnableFeignClients(basePackages = "com.deloitte.client")
public class OpenFeignConfig {
}






