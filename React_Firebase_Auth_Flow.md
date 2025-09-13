# 🔐 React + Firebase Authentication Flow

This repository demonstrates how to implement an **Authentication Flow**
in React using **Firebase Authentication**.

The flow includes:

1.  **Login** with Email & Password\
2.  **Forgot Password** (Send reset link via Email)\
3.  **Password Reset via Email Link**\
4.  **Password Update Success screen**

------------------------------------------------------------------------

## 🚀 Tech Stack

-   **Frontend (FE):** React + Tailwind CSS (UI)\
-   **Backend (BE):** Firebase Authentication\
-   **Hosting:** Firebase Hosting (optional)

------------------------------------------------------------------------

## 🛠️ Firebase Setup

1.  Go to [Firebase Console](https://console.firebase.google.com/)\
2.  Create a **New Project**\
3.  Enable **Email/Password Authentication**
    -   Navigate to **Authentication → Sign-in method**\
    -   Enable **Email/Password**\
4.  Get Firebase SDK Config
    -   Go to **Project Settings → General → SDK setup**\
    -   Copy your `firebaseConfig` object

------------------------------------------------------------------------

## 📦 Installation

``` bash
# Create React App with Vite (recommended)
npm create vite@latest hrms-auth --template react
cd hrms-auth

# Install required dependencies
npm install firebase react-router-dom
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

Configure **TailwindCSS** in `tailwind.config.js`:

``` js
module.exports = {
  content: ["./index.html", "./src/**/*.{js,jsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

------------------------------------------------------------------------

## 🔑 Firebase Config

Create a file: `src/firebase.js`

``` js
import { initializeApp } from "firebase/app";
import { getAuth } from "firebase/auth";

const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID",
};

const app = initializeApp(firebaseConfig);
export const auth = getAuth(app);
```

------------------------------------------------------------------------

## 🧑‍💻 Pages

### 1. Login Page

``` jsx
import { useState } from "react";
import { signInWithEmailAndPassword } from "firebase/auth";
import { auth } from "../firebase";

export default function Login({ onForgotPassword }) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const handleLogin = async (e) => {
    e.preventDefault();
    try {
      await signInWithEmailAndPassword(auth, email, password);
      alert("✅ Login Successful");
    } catch (error) {
      alert(error.message);
    }
  };

  return (
    <form onSubmit={handleLogin} className="p-6 max-w-sm mx-auto">
      <h2 className="text-2xl font-bold mb-4">Login</h2>
      <input
        type="email"
        placeholder="Email Address"
        className="border p-2 w-full mb-2"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <input
        type="password"
        placeholder="Password"
        className="border p-2 w-full mb-2"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
      />
      <button className="bg-purple-600 text-white w-full p-2 rounded">
        Login
      </button>
      <p
        onClick={onForgotPassword}
        className="text-sm text-purple-500 cursor-pointer mt-2"
      >
        Forgot Password?
      </p>
    </form>
  );
}
```

------------------------------------------------------------------------

### 2. Forgot Password Page

``` jsx
import { sendPasswordResetEmail } from "firebase/auth";
import { auth } from "../firebase";
import { useState } from "react";

export default function ForgotPassword({ onBack }) {
  const [email, setEmail] = useState("");

  const handleReset = async (e) => {
    e.preventDefault();
    try {
      await sendPasswordResetEmail(auth, email);
      alert("📩 Reset email sent! Check your inbox.");
    } catch (error) {
      alert(error.message);
    }
  };

  return (
    <form onSubmit={handleReset} className="p-6 max-w-sm mx-auto">
      <button type="button" onClick={onBack} className="text-sm text-gray-500">
        ← Back
      </button>
      <h2 className="text-2xl font-bold mb-4">Forgot Password</h2>
      <input
        type="email"
        placeholder="Email Address"
        className="border p-2 w-full mb-2"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <button className="bg-purple-600 text-white w-full p-2 rounded">
        Send Reset Link
      </button>
    </form>
  );
}
```

------------------------------------------------------------------------

### 3. Password Success Page

``` jsx
export default function PasswordSuccess() {
  return (
    <div className="flex items-center justify-center h-screen">
      <div className="bg-white p-8 shadow-md rounded text-center">
        <h2 className="text-xl font-bold mb-2">🎉 Password Updated!</h2>
        <p className="mb-4">Your password has been updated successfully.</p>
        <a
          href="/login"
          className="bg-purple-600 text-white px-4 py-2 rounded"
        >
          Back to Login
        </a>
      </div>
    </div>
  );
}
```

------------------------------------------------------------------------

## 🔄 Routing Setup

Use `react-router-dom`:

``` jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Login from "./pages/Login";
import ForgotPassword from "./pages/ForgotPassword";
import PasswordSuccess from "./pages/PasswordSuccess";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Login />} />
        <Route path="/forgot" element={<ForgotPassword />} />
        <Route path="/success" element={<PasswordSuccess />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

------------------------------------------------------------------------

## 🎯 Summary

-   **Login** → Firebase `signInWithEmailAndPassword`\
-   **Forgot Password** → Firebase `sendPasswordResetEmail`\
-   **Reset Password** → Via Firebase email link\
-   **Success Screen** → After password update

------------------------------------------------------------------------

## 📌 Notes

-   Firebase does not support OTP for password reset directly.\
-   By default, Firebase sends a **Password Reset Link** to the email.\
-   For a real **OTP-based system**, you need a **custom backend
    service** (e.g., Firebase Functions + Email/SMS provider).
