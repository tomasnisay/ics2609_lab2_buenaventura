# Vue Login Lab

A simple, modern **Vue 3 + Pinia + Vue Router + Axios** authentication demo using the [DummyJSON API](https://dummyjson.com/).  
Includes a clean blue-themed login page, a protected dashboard, and persistent authentication with JWT.

---

## Features

- **JWT Authentication** via DummyJSON API  
- **Pinia** for state management  
- **Vue Router** guards for protected routes  
- **Persistent login** with localStorage  
- **Modern UI** built with Bootstrap 5  
- Fully working `/auth/login` and `/auth/me` integration

---

## Tech Stack

| Library | Purpose |
|----------|----------|
| [Vue 3](https://vuejs.org/) | Frontend framework |
| [Pinia](https://pinia.vuejs.org/) | State management |
| [Vue Router](https://router.vuejs.org/) | Page navigation and guards |
| [Axios](https://axios-http.com/) | HTTP client for API calls |
| [Bootstrap 5](https://getbootstrap.com/) | Styling and layout |

---

## Setup & Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/vue-login-lab.git
cd vue-login-lab
```

### 2️. Install dependencies

```bash
npm install
```

### 3️. Start the development server

```bash
npm run dev
```

Then open your browser at 👉 [http://localhost:5173](http://localhost:5173)

---

## Sample Credentials

Use these credentials to log in (from DummyJSON):

| Username | Password     |
|-----------|--------------|
| `emilys`  | `emilyspass` |

---

## Project Structure

```
src/
├─ api/
│  └─ http.js              # Axios instance + token interceptor
├─ stores/
│  └─ auth.js              # Pinia auth store (login, logout, state)
├─ router/
│  └─ index.js             # Vue Router setup + guards
├─ pages/
│  ├─ LoginPage.vue        # Login page (blue gradient)
│  ├─ DashboardPage.vue    # Protected dashboard
│  └─ HomePage.vue         # Public landing page
├─ App.vue                 # App shell + navbar
└─ main.js                 # App entry point
```

---

## How Authentication Works

1. **Login request:**  
   User enters credentials → `POST https://dummyjson.com/auth/login`
2. **Response:**  
   The API returns a JWT `accessToken` and user profile.
3. **Storage:**  
   Token and user info are saved in **Pinia** and **localStorage**.
4. **Auth Guard:**  
   If a user isn’t logged in and visits `/dashboard`, they’re redirected to `/login`.
5. **Validation:**  
   Every request automatically includes the token in the `Authorization` header.

---

##Resetting Session

To clear your saved login manually:

Simply click **Logout** in the dashboard.

## Author

Built by Bautista, Villaflor, Mallari, Gambol
> Inspired by real-world authentication flows using Vue 3 and modern UI design.

