```
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>

<!DOCTYPE html>
<html>
<head>
    <title>User Registration</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f5f9;
            margin: 0;
            padding: 30px;
        }

        .container {
            width: 400px;
            margin: 70px auto;
            background: white;
            padding: 25px;
            border-radius: 8px;
        }

        h2 {
            text-align: center;
            color: #1d3557;
        }

        label {
            display: block;
            margin-top: 15px;
            font-weight: bold;
        }

        input {
            width: 100%;
            padding: 10px;
            margin-top: 5px;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 12px;
            margin-top: 20px;
            background-color: #1d3557;
            color: white;
            border: none;
            cursor: pointer;
        }

        .error {
            color: red;
            text-align: center;
        }

        .login-link {
            text-align: center;
            margin-top: 20px;
        }

        a {
            color: #1d3557;
            text-decoration: none;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Create Account</h2>

    <p class="error">${error}</p>

    <form:form
        action="${pageContext.request.contextPath}/signup"
        method="post"
        modelAttribute="signupForm">

        <label>Email</label>

        <form:input
            path="email"
            type="email"
            placeholder="Enter your email"
            required="true"/>

        <label>Password</label>

        <form:password
            path="password"
            placeholder="Create your password"
            required="true"/>

        <button type="submit">Register</button>

    </form:form>

    <div class="login-link">
        Already have an account?
        <a href="${pageContext.request.contextPath}/login">
            Login
        </a>
    </div>

</div>

</body>
</html>
