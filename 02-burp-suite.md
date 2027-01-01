# Burp Suite – Complete Documentation

## 1. Introduction

Burp Suite is a web application security testing platform developed by PortSwigger.

It is used by penetration testers and security researchers to identify and analyse security vulnerabilities in web applications.

Burp Suite works as an intercepting proxy between a web browser and a web server, allowing testers to inspect HTTP and HTTPS communication.

## 2. Main Features of Burp Suite

Burp Suite provides several tools for web application security testing.

### 1. Proxy
- Intercepts HTTP and HTTPS requests and responses.
- Allows testers to inspect browser-server communication.
- Provides HTTP history to review captured traffic.
- Helps understand how a web application handles requests.

### 2. Repeater
- Allows users to resend HTTP requests manually.
- Helps modify request parameters and headers.
- Allows comparison of different server responses.
- Useful for investigating application behaviour.

### 3. Intruder
- Automates customised HTTP request testing.
- Supports payload positions and payload lists.
- Helps test how applications respond to different inputs.
- Must only be used within authorised testing environments.

### 4. Decoder
- Encodes and decodes different types of data.
- Supports URL encoding, Base64 and other formats.
- Helps understand encoded information in HTTP requests.

### 5. Comparer
- Compares two pieces of data.
- Identifies differences between HTTP requests and responses.
- Useful when analysing changes in application behaviour.

### 6. Sequencer
- Analyses the quality and randomness of session tokens.
- Helps assess whether generated tokens have predictable patterns.

### 7. Logger
- Records HTTP requests and responses generated during testing.
- Helps review testing activity.

## 3. How Burp Suite Works

Burp Suite acts as an intermediary between the browser and the web server.

Basic communication flow:

Browser → Burp Suite Proxy → Web Server

The server's response travels back through Burp Suite to the browser.

This allows a tester to inspect communication during authorised testing.

## 4. HTTP Request Analysis

An HTTP request generally contains:

- Request method
- URL or request path
- HTTP version
- Headers
- Cookies
- Optional request body

Example:

GET /login HTTP/1.1

Host: example.com

User-Agent: Mozilla/5.0

## 5. HTTP Response Analysis

An HTTP response generally contains:

- HTTP version
- Status code
- Response headers
- Optional response body

Common status codes:

- 200 – OK
- 301 – Moved Permanently
- 302 – Found
- 400 – Bad Request
- 401 – Unauthorized
- 403 – Forbidden
- 404 – Not Found
- 500 – Internal Server Error



## 6. Practical Learning Experience

### PortSwigger Web Security Academy

**Topic:** Burp Suite documentation

**Learning areas:**
- Understanding Burp Suite.
- Learning its main tools.
- Understanding Proxy and Repeater.
- Analysing HTTP requests and responses.

### TryHackMe

**Room:** Burp Suite: Repeater

**Status:** Completed

**Practical concepts:**
- Using the Repeater tool.
- Reviewing HTTP requests.
- Modifying requests in a training environment.
- Sending requests again.
- Analysing server responses.

## TryHackMe Lab Evidence

![Burp Suite Repeater Lab](assest/burp-suite-lab.png)

## 7. Importance in Web Penetration Testing

Burp Suite is useful for:

- Inspecting web application traffic.
- Analysing authentication behaviour.
- Understanding session management.
- Testing input validation.
- Investigating access-control behaviour.
- Supporting authorised vulnerability assessments.

## 8. Key Learning Outcomes

After studying Burp Suite, I understood:

- The purpose of an intercepting proxy.
- How browser and server communication works.
- The main tools available in Burp Suite.
- How to inspect HTTP requests and responses.
- How to use Repeater for manual testing.
- How Burp Suite supports web application security assessments.



