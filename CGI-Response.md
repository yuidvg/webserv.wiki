# Format
`CGI-Response = document-response | local-redir-response | client-redir-response | client-redirdoc-response`

Certainly! A CGI (Common Gateway Interface) script can produce several types of responses. These are typically communicated back to the web server, which then formats them as HTTP responses to the client (such as a web browser). Here are the main variations of typical CGI responses explained step by step:

### 1. Document Response
- **Purpose**: To return a document (like an HTML page) as a response to the user.
- **Response Structure**:
  - `Content-Type`: Specifies the media type of the response (e.g., `text/html` for HTML documents).
  - `Status` (optional): Indicates the success status of the response (default is `200 OK` if omitted).
  - `Other Fields` (optional): Additional header fields as needed.
  - `Response Body`: The actual content of the document.
- **Example**:
  ```
  Content-Type: text/html
  Status: 200 OK

  <html>
  <head><title>Sample Page</title></head>
  <body><h1>Hello, World!</h1></body>
  </html>
  ```
- **Explanation**: This is a straightforward response where the CGI script sends an HTML document with a success status.

### 2. Local Redirect Response
- **Purpose**: To instruct the server to reprocess the request using a different URI path.
- **Response Structure**:
  - `Location`: Provides a new URI path and query-string for a local resource.
- **Example**:
  ```
  Location: /newpath/index.cgi
  ```
- **Explanation**: The server receives this instruction and internally redirects to the specified local path (e.g., `/newpath/index.cgi`).

### 3. Client Redirect Response
- **Purpose**: To instruct the client (e.g., a web browser) to make a new request to a different URI.
- **Response Structure**:
  - `Location`: Specifies the absolute URI to which the client should redirect.
  - `Extension Fields` (optional): Additional fields for the server.
- **Example**:
  ```
  Location: https://example.com/newpage.html
  ```
- **Explanation**: This response tells the client to navigate to a new URL (e.g., `https://example.com/newpage.html`). The server typically responds with a `302 Found` status to facilitate this redirection.

### 4. Client Redirect Response with Document
- **Purpose**: Similar to a client redirect, but includes a response document (often an HTML message informing about the redirection).
- **Response Structure**:
  - `Location`: The new URI for redirection.
  - `Status`: Should be `302 Found` or another appropriate redirect status code.
  - `Content-Type`: Media type of the response body.
  - `Other Fields` (optional): Additional header fields.
  - `Response Body`: The content of the document, usually an HTML message.
- **Example**:
  ```
  Location: https://example.com/newpage.html
  Status: 302 Found
  Content-Type: text/html

  <html>
  <head><title>Redirecting...</title></head>
  <body><p>Please follow <a href="https://example.com/newpage.html">this link</a>.</p></body>
  </html>
  ```
- **Explanation**: This response not only redirects the client but also provides an HTML message which might include a link to the new URI or additional information.