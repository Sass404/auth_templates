# JWT Authentication Templates

A collection of modular, interoperable front-end and back-end templates demonstrating **JSON Web Token (JWT)** authentication flows.

---

## JWT Steps

1. **Authentication**: the client sends the user credentials to the server.
2. **Issuance**: the server validates the credentials and generates an access token.
3. **Token delivery**: the server responds to the client with the token.
4. **Storage**: the client store token securely.
5. **Authenticated requests**: the client sends the access token in the `Authorization: Bearer <access_token>` header of each request to protected endpoints
6. **Verification**: the server verifies the signature and the expiration time of the access token before processing the request.

---

## Standardized API Contract

* `POST /api/auth/register` – Create a new user account.
* `POST /api/auth/login` – Authenticate credentials and receive a JWT.
* `GET /api/auth/me` – Access a protected route by passing `Authorization: Bearer <token>` in the request header.

---

## GuideLines

To run the full-stack authentication flow locally, open a terminal, navigate to back-ends/<chosen-backend>, and follow its `README.md` to configure and start the server first so the API is ready for authentication checks, then open a new terminal window or tab (keeping the back-end running), navigate to front-ends/<chosen-frontend>, and follow its `README.md` to configure and start the client.