# HTTP Fundamentals

## 1. Introduction

HTTP stands for HyperText Transfer Protocol.

It is an application-layer protocol used for communication between a web browser (client) and a web server.

When we open a website, the browser sends an HTTP request to the server, and the server returns an HTTP response.

## 2. HTTP vs HTTPS

**HTTP (HyperText Transfer Protocol)**
- Transfers data between client and server.
- Does not encrypt communication by itself.
- Uses port 80 by default.

**HTTPS (HyperText Transfer Protocol Secure)**
- Uses TLS to encrypt communication.
- Helps protect data during transmission.
- Uses port 443 by default.

## 3. HTTP Request

An HTTP request is a message sent by a client to a server to request a resource or perform an operation.

A request commonly contains:

- Request method
- URL or path
- HTTP version
- Headers
- Optional body

### Example

```http
GET /index.html HTTP/1.1
Host: example.com
Accept: text/html
```

Explanation:
- GET: Requests a resource.
- /index.html: Requested path.
- Host: Specifies the target host.
- Accept: Indicates the preferred response format.

## 4. HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Submit information |
| PUT | Create or replace a resource |
| PATCH | Partially update a resource |
| DELETE | Request deletion of a resource |
| HEAD | Retrieve response headers |
| OPTIONS | Ask which communication options are supported |

## 5. HTTP Response

An HTTP response is the message sent by the server back to the client.

It commonly contains:

- HTTP version
- Status code
- Response headers
- Optional response body

### Example

```http
HTTP/1.1 200 OK
Content-Type: text/html

<h1>Hello World</h1>
```

## 6. HTTP Status Codes

Status codes indicate the result of an HTTP request.

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found (temporary redirect) |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

Status code categories:

- 1xx: Informational
- 2xx: Successful
- 3xx: Redirection
- 4xx: Client errors
- 5xx: Server errors

## 7. HTTP Headers

Headers provide additional information about requests and responses.

Common request headers:
- Host
- User-Agent
- Accept
- Authorization
- Cookie
- Content-Type

Common response headers:
- Server
- Content-Type
- Set-Cookie
- Cache-Control
- Content-Length

## 8. Cookies and Sessions

**Cookies:**
- Small pieces of data stored by the browser.
- Often used to maintain login sessions and preferences.
- Sent to matching websites with requests according to cookie rules.

**Sessions:**
- Used by applications to maintain information about a user's interaction.
- Often managed using a session identifier stored in a cookie.

Security-related cookie attributes:
- HttpOnly
- Secure
- SameSite

## 9. HTTP and Web Security

Understanding HTTP is important in web penetration testing because it helps us understand how web applications exchange information.

Important security topics include:

- Authentication
- Session management
- Access control
- HTTPS configuration
- Security headers
- Input handling

## 10. Tools Used for Learning

- Browser Developer Tools
- Burp Suite Community Edition
- PortSwigger Web Security Academy
- TryHackMe

## 11. Learning Outcome

Through this project, I learned:

- How HTTP communication works.
- Difference between HTTP and HTTPS.
- HTTP request and response structure.
- Common HTTP methods and status codes.
- The role of headers, cookies and sessions.
- Why HTTP knowledge is important in web application security.

---

**Project Status:** Fundamentals documented. Practical exercises and evidence will be added as I complete them.

## 12. TryHackMe Practical Lab Evidence

**Platform:** TryHackMe

**Topic:** HTTP Fundamentals

**Status:** Completed


## TryHackMe Lab Evidence

![TryHackMe HTTP Lab](assest/tryhackme-http-lab.png)
