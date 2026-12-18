```
package com.deloitte;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class IssueServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(IssueServiceApplication.class, args);
    }
}




package com.deloitte.client;

import com.deloitte.response.ApiResponse;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.HttpMethod;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestTemplate;

import java.util.List;
import java.util.Map;

@Component
public class IssueServiceClient {

    private final RestTemplate restTemplate;

    public IssueServiceClient(RestTemplate restTemplate) {
        this.restTemplate = restTemplate;
    }

    public ApiResponse<List<Map<String, Object>>> getIssuesByAssigneeId(
            Long assigneeId) {

        return restTemplate.exchange(
                "http://IssueService/api/issues/assignee/{assigneeId}",
                HttpMethod.GET,
                null,
                new ParameterizedTypeReference<
                        ApiResponse<List<Map<String, Object>>>>() {},
                assigneeId
        ).getBody();
    }
}
