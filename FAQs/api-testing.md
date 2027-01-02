# API Testing — Interview Q&A

## 1. Which tools have you used to automate RESTful API testing?

**Spoken answer**

For API automation I use Rest Assured with Java, and Postman for manual checks. Rest Assured has three parts. Given is where I set the base URL, headers, authentication and body. When is where I call the method: get, post, put or delete. Then is where I check the response: status code, body values and headers. I can also extract a value from the response and use it in the next request.

**Reference / short answer**

Rest Assured (Java), Postman + Newman for collections in CI, Python requests + pytest, Playwright APIRequestContext, Karate; WireMock for stubs.

---

## 2. Write sample code that sends a POST request using Rest Assured.

**Spoken answer**

I write it in the given-when-then style. In given, I set the content type as JSON and pass the body, which can be a POJO object, a map or a JSON string. In when, I call post with the endpoint. In then, I check that the status code is 201 and that a field in the response, like the name, has the value I sent. If I need the new ID for the next request, I use extract and path.

**Reference / short answer**

given().contentType(ContentType.JSON).body(payload).when().post("/users").then().statusCode(201).body("name", equalTo("John")); - the payload can be a POJO, Map, JSONObject or String.

---

## 3. Explain the different status codes in an API response.

**Spoken answer**

Status codes are in five groups. 100s are information. 200s mean success: 200 is OK, 201 is created, 204 is success with no content. 300s are redirects. 400s are client errors: 400 is a bad request, 401 means not logged in, 403 means logged in but not allowed, 404 is not found. 500s are server errors: 500 is an internal error and 503 means the service is not available. In my API tests I always check the status code first.

**Reference / short answer**

1xx informational; 2xx success (200 OK, 201 Created, 204 No Content); 3xx redirection; 4xx client error (400, 401 unauthenticated, 403 forbidden, 404, 409, 422, 429); 5xx server error (500, 502, 503, 504).

---
