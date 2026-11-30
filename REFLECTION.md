# Reflection: JWT Login & Registration with Playwright E2E Tests

## Module 13 reflection

Module 13 put a front end on the authentication I built in Module 12. The new `POST /register` route takes an email and password, validates them with a Pydantic `RegisterRequest` schema, hashes the password with bcrypt and stores the user, then returns a signed JWT so the user is logged in straight away. `POST /login` checks the password against the stored hash and returns a JWT, or a 401 Unauthorized with the same "Invalid email or password" message whether the email is unknown or the password is wrong, so the response doesn't reveal which accounts exist. Most of the work reused code I already had: `create_user`, `authenticate_user` and `create_access_token` needed no changes, which showed me the value of keeping database operations separate from routes.

The `register.html` and `login.html` pages check input in the browser before sending anything: email format, a minimum password length of 8, the same strength rule as the server (an uppercase letter, a lowercase letter and a digit) and matching passwords. On success they show a message and store the JWT in `localStorage`; on failure they show the server's error. I also moved the shared styles, navigation and JavaScript helpers into a Jinja `base.html` template, so the calculator, register and login pages look the same without copying code three times.

Playwright made me test the application the way a user experiences it. My tests open the real pages in Chromium, fill in the form fields, click the buttons and check what appears on screen, but they also check what happened behind it: the HTTP status the server returned (201, 200, 409 or 401), the token saved in `localStorage`, and that the stored token is accepted by the protected `/users/me` route. For the short-password case I recorded the browser's network requests to prove the page showed its error *without* calling the server, and a second test confirms the server still rejects the same password with a 400 for anyone who skips the page. In GitHub Actions these browser tests run against a real PostgreSQL service and a uvicorn server, and the Docker image is pushed to Docker Hub only if every test passes.

---

# Development notes

## What I learned

This assignment showed me that **client-side and server-side validation do different jobs**. The checks in the browser give the user fast, friendly feedback and avoid pointless requests, but anyone can bypass a web page and call the API directly, so the server has to enforce the same rules. Testing both layers separately, the page with Playwright and the API with integration tests, made sure neither one depends on the other.

I also learned how **JWT-based login works from the browser's side**. The server stays stateless: it signs a token containing the user's id and an expiry time, and the page keeps that token and sends it back as `Authorization: Bearer <token>`. Storing it in `localStorage` is simple, but I now understand the trade-off: any script running on the page can read it, so a real application would need protection against cross-site scripting or would use an HttpOnly cookie instead.

Finally, writing end-to-end tests taught me to **make each test independent**. All the browser tests share one database during a run, so every test registers its own unique email address. That way the tests can run in any order and a leftover user from one test never makes another one fail.

## A challenge I resolved

The assignment asked for a **400 Bad Request** when registration input is invalid, but FastAPI answers every validation error with **422 Unprocessable Content** by default. Changing that globally would have broken the existing calculation routes and the dozens of integration tests from earlier modules that expect 422. I solved it with a custom `RequestValidationError` handler that returns 400 only for the `/register` and `/login` routes and passes everything else to FastAPI's normal handler. I then updated the OpenAPI tests so `/docs` lists the 400 response for those two routes.

A second problem was that the registration page only asks for an email and password, while my `users` table requires a unique username. Instead of changing the database, I made the username optional in the new schema and generate one from the part of the email before the "@" (`jane.doe@example.com` becomes `jane.doe`), adding a short random suffix if that name is already taken. Integration tests cover each case: the generated name, a taken name, a very short name and an explicitly chosen username.

This taught me that **a new requirement doesn't have to break old behaviour**. By keeping the change small and targeted, and by having tests from earlier modules that would catch any regression, I could add the new routes and pages while every earlier route and test kept working unchanged.
