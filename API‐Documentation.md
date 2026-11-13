<html>
<body>
<!--StartFragment--><h1><span>API Documentation</span></h1><p><span>Cool Mugs uses a REST API built with Express. The frontend communicates with the backend using HTTP requests and JSON data.</span></p><p><span>All API endpoints use the </span><code><span>/api</span></code><span> prefix.</span></p><h2><span>General Information</span></h2><ul><li><p><span>Request and response data use JSON.</span></p></li><li><p><span>Session cookies are used to maintain login state and cart contents.</span></p></li><li><p><span>API errors return a JSON object containing an error message.</span></p></li></ul><p><span>Example error response:</span></p><pre><code><span>{
  "error": "An error message"
}</span></code></pre><h2><span>1. Products API</span></h2><p><span>Base route: </span><code><span>/api/products</span></code></p>
Method | Endpoint | Description
-- | -- | --
GET | /api/products | Retrieves the product catalog.

<h2><span>6. Authentication</span></h2><p><span>Account and order operations that require a logged-in user use the Express session.</span></p><p><span>The backend checks the session before allowing access to protected information. Users can only retrieve their own orders.</span></p><p></p><!--EndFragment-->
</body>
</html>