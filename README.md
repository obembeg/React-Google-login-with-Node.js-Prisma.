# 🔐 React Google Login with Node.js and Prisma

A step-by-step guide to implementing **Google Authentication** in a React application using **Google OAuth**, **Express.js**, **Prisma**, **PostgreSQL**, and **JWT**.

## 📖 Table of Contents

- Introduction
- Prerequisites
- Step 1: Create a Google Cloud Project
- Step 2: Configure Google OAuth
- Step 3: React Setup
- Step 4: Backend Setup
- Step 5: Prisma Setup
- Step 6: JWT Authentication
- Step 7: Protecting Routes
- Common Errors
- Authentication Flow
- Security Notes
- Conclusion

# Introduction

Instead of requiring users to create another username and password, why not allow a secure sign in using their Google account.

In this guide we will learn how to:

- Authenticate users with Google
- Verify Google ID Tokens
- Create users automatically
- Generate your own JWT
- Protect backend routes
- Support both Google and local authentication

# Tech Stack

- React (Vite)
- Node.js
- Express.js
- Prisma ORM
- PostgreSQL
- Google OAuth
- JSON Web Token (JWT)

# Prerequisites

Before you begin, make sure you have:

- Node.js installed
- PostgreSQL installed
- A Google Cloud account
- Basic knowledge of React and Express

# Authentication Flow

```text
                User
                 │
                 ▼
           Clicks Google Login
                 │
                 ▼
           Google Authentication
                 │
                 ▼
           React Receives ID Token
                 │
                 ▼
           Send Token to Express(backend)
                 │
                 ▼
           Backend verifies Google token
                 │
                 ▼
           Find or Create User in database
                 │
                 ▼
             Generate JWT
                 │
                 ▼
             Return JWT
                 │
                 ▼
             Store JWT
                 │
                 ▼
           User Authenticated
```

                                  Google
                                    ▲
                                    │
                                    │ Verify Token
                                    │
                    React ───────► Express ───────► PostgreSQL
                                    │
                                    ▼
                                   JWT

_# Step 1: Create a Google Cloud Project_

1. Visit the Google Cloud Console
   https://console.cloud.google.com
2. Create a new project.
3. Navigate to **APIs & Services**.
4. Configure the **OAuth Consent Screen**.

External (if public)
Internal (if only your organization)

Fill in:
App Name
Support Email
Developer Email.

5. Create an **OAuth Client ID**..

Google provides both a Client ID and a Client Secret. For this implementation, only the Client ID is used because the frontend authenticates using the Google Identity Services SDK. Never expose your Client Secret in your React application.

Application Type: Web Application

6. Add:

Authorized JavaScript Origin

For development use http://localhost:5173 or any other. You can later add more origin

Copy the generated **Client ID**.

_# Step 2: React Setup_

Install the Google package.

bash
npm install @react-oauth/google

Create an environment variable in .env using: VITE*GOOGLE_CLIENT_ID=\_Client ID*

In your main.jsx, _import { GoogleOAuthProvider } from "@react-oauth/google"_ and wrap your application with `GoogleOAuthProvider` as seen below

<GoogleOAuthProvider clientId={import.meta.env.VITE_GOOGLE_CLIENT_ID}>
    <App />
</GoogleOAuthProvider>

In your Login and signup page, route or component, Add the Google Login button.

```jsx
<GoogleLogin
  onSuccess={(credentialResponse) => console.log(credentialResponse)}
  onError={() => console.log("Login Failed")}
/>
```

When authentication succeeds, Google returns an **ID Token**.

---

_# Step 3: Send the Token to the Backend_

Send the credential received from Google.

```javascript
await fetch("/api/auth/google", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    googleToken: credentialResponse.credential,
  }),
});
```

_# Step 4: Backend Setup_

Install Google's authentication library.

```bash
npm install google-auth-library
```

Create the OAuth client.

Add your clientID to your .env

GOOGLE*CLIENT_ID="\_Client ID*"

Now head over to your login route

```javascript
const { OAuth2Client } = require("google-auth-library");

const client = new OAuth2Client(process.env.GOOGLE_CLIENT_ID);
```

Verify the token.

```javascript
const ticket = await client.verifyIdToken({
  idToken: googleToken,
  audience: process.env.GOOGLE_CLIENT_ID,
});

const payload = ticket.getPayload();
```

This lets Google confirm the user's identity.

---

_# Step 5: Prisma Setup_

Example User model.

```prisma
model User {
  id        Int     @id @default(autoincrement())
  email     String  @unique
  password  String?
  provider  String  @default("local")
}
```

_password has to be made optional since Users who sign in with Google do not require a local password_

_Also, remember to run `npx prisma migrate` and `npx prisma generate` incase you made changes to your schema user model._

Check whether the user already exists.

If the user does not exist:

- Create the account.
- Set the provider to `"google"`.
- Leave the password as `null`.

```javaScript
const { email } = googlePayload;

    let user = await prisma.user.findUnique({
      where: {
        email,
      },
    });

    if (!user) {
      user = await prisma.user.create({
        data: {
          email,
          provider: "google",
        },
      });
```

# Step 6: Generate Your Own JWT

After verification, generate your own JWT depending on how you did with the normal sign in method

```javascript
const token = jwt.sign(
  {
    sub: user.id,
    email: user.email,
  },
  process.env.JWT_SECRET,
  {
    expiresIn: "1d",
  },
);
```

Return the JWT to the frontend.

Store it.

Example;

```javascript
localStorage.setItem("accesstoken", token);
```

> **Important:** Never use Google's ID Token to authenticate requests to your own API. Always issue and use your own JWT after verifying the Google token.

---

# Step 7: Protecting Routes

Your backend should:

- Verify the JWT.
- Extract the user information.
- Grant or deny access.

---

Example of how the backend should look;

```javaScript
const express = require("express");
const router = express.Router();

const prisma = require("../helper/prisma");
const jwt = require("jsonwebtoken");


const { OAuth2Client } = require("google-auth-library");

const client = new OAuth2Client(process.env.GOOGLE_CLIENT_ID);




router.post("/google", async (req, res, next) => {
  try {
    const { googleToken } = req.body;
    const ticket = await client.verifyIdToken({
      idToken: googleToken,
      audience: process.env.GOOGLE_CLIENT_ID,
    });
    const googlePayload = ticket.getPayload();

    const { email } = googlePayload;

    let user = await prisma.user.findUnique({
      where: {
        email,
      },
    });

    if (!user) {
      user = await prisma.user.create({
        data: {
          email,
          provider: "google",
        profile: {
            create: {},
            },
          },
      });

    //   await prisma.profile.create({
    //     data: {
    //       userId: user.id,
    //     },
    //   });

    }

    const payload = {
      sub: user.id,
      email: user.email,
      isAdmin: user.isAdmin,
    };
    const jwtOption = { expiresIn: 36000 };
    const token = jwt.sign(payload, process.env.JWT_SECRET, jwtOption);
    return res.status(200).json({ accesstoken: token });
  } catch (error) {
    next(error);
  }
});

module.exports = router;
```

Example of how the Frontend should look;

```javaScript

import { GoogleLogin } from "@react-oauth/google";

 <GoogleLogin onSuccess={async (credentialResponse) => {
try {
    const response = await fetch(`${apiurl}/auth/google`, {
        method: "POST",
        headers: {
        "Content-Type": "application/json",
        },
        body: JSON.stringify({
        googleToken: credentialResponse.credential,
        }),
    });

    const data = await response.json();
    console.log(data);

    if (response.ok) {
        toast.success("Login Success");


        localStorage.setItem("accesstoken", data.accesstoken);
        setToken(data.accesstoken);
    } else {
        toast.error(data.message);
    }
    } catch (error) {
    console.error(error);
    }
}}
```

# Common Errors

### `redirect_uri_mismatch`

The URL configured in Google Cloud does not match your application.

---

### Invalid Audience

Your frontend and backend are using different Google Client IDs.

---

### `google.accounts.id.initialize() called multiple times`

`GoogleOAuthProvider` is being initialized more than once.

---

### CORS Error

Allow your frontend URL in your Express CORS configuration.

---

### Environment Variables Not Updating

Restart the development server after changing your `.env` file.

---

# Security Notes

- Never trust data coming from the frontend.
- Always verify the Google ID Token on the backend.
- Never expose your Google Client Secret.
- Never commit your `.env` file.
- Always generate your own JWT after successful verification.

# Conclusion

Congratulations! 🎉

We have successfully learned how to:

- Configure Google OAuth
- Authenticate users in React
- Verify Google ID Tokens
- Create users with Prisma
- Generate JWTs
- Protect backend routes

This architecture is secure, scalable, and widely used in modern full-stack applications.
