# Password Generator

A simple and interactive Password Generator built using React and Vite. This application allows users to generate random passwords with customizable length and character options. Users can choose whether to include numbers and special characters to create passwords according to their requirements.

The project focuses on React Hooks, state management, reusable components, and clipboard functionality, with a clean user interface styled using Tailwind CSS.

## Features

- **Random Password Generation:** Automatically generates random passwords.
- **Custom Password Length:** Adjust password length from 8 to 100 characters.
- **Number Support:** Option to include numbers (0–9).
- **Special Characters:** Option to include symbols and special characters.
- **Copy to Clipboard:** Copy the generated password with a single click.
- **Copy Confirmation:** Displays a notification when the password is copied.
- **Dynamic Updates:** Automatically generates a new password whenever the selected options change.
- **Responsive UI:** Clean interface built with Tailwind CSS.

## Tech Stack

| Technology | Purpose |
|---|---|
| React 19 | Frontend development |
| JavaScript | Application logic |
| Vite | Development server and build tool |
| Tailwind CSS 4 | Styling and UI design |
| React Hooks | State and component management |
| ESLint | Code quality and linting |

## React Concepts Used

- `useState` – Manages password length, options, generated password, and copy status.
- `useCallback` – Optimizes password generation and clipboard functions.
- `useEffect` – Generates passwords when settings change.
- `useRef` – References the password input field for selection and copying.

## Project Structure

```text
new-project/
├── public/
├── src/
│   ├── components/
│   │   └── PasswordGenerator.jsx
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── eslint.config.js
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone <repository-url>
```

**2. Navigate to the project directory**

```bash
cd new-project
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

```bash
npm run dev
```

Open the local URL displayed in the terminal to access the application.

## Build for Production

To create an optimized production build, run:

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

## Learning Outcomes

This project helped in understanding React Hooks, functional components, state management, dynamic UI updates, JavaScript string manipulation, clipboard API, and Tailwind CSS integration with Vite.

## Future Improvements

- Add password strength indicators.
- Include uppercase and lowercase character selection.
- Add options to exclude similar characters.
- Improve password generation security using cryptographically secure random values.
- Add a password history feature.

---

**Project Type:** Frontend Web Application  
**Status:** Functional Password Generator
