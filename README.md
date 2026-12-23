
```
import React, { useState } from "react";

function User5() {

    const [issues, setIssues] = useState([]);
    const [message, setMessage] = useState("");

    // GET
    const getIssues = async () => {
        const response = await fetch("http://localhost:8080/api/issues");
        const data = await response.json();

        setIssues(data);
        setMessage("GET successful");
    };

    // POST
    const createIssue = async () => {
        const response = await fetch("http://localhost:8080/api/issues", {
            method: "POST",
            headers: {
                "Content-Type": "application/json"
            },
            body: JSON.stringify({
                summary: "Testing from React",
                description: "Test issue",
                projectId: 1,
                assigneeId: 1,
                createdBy: 1,
                priority: "HIGH",
                status: "OPEN",
                type: "BUG"
            })
        });

        const data = await response.json();
        setMessage(JSON.stringify(data));
    };

    return (
        <div>
            <h2>Issue API Testing</h2>

            <button onClick={getIssues}>GET Issues</button>
            <button onClick={createIssue}>POST Issue</button>

            <p>{message}</p>

            <pre>{JSON.stringify(issues, null, 2)}</pre>
        </div>
    );
}

export default User5;
