
# Employee Management Dashboard

A responsive employee management dashboard built with React as part of a frontend engineering technical assessment.

The application provides an interface for managing employee records, including creating, viewing, updating, deleting, and searching employee information. It uses JSON Server as a lightweight mock REST API for data persistence during development.

## Screenshots

### Employee Dashboard

![Employee Dashboard](https://github.com/user-attachments/assets/44539c57-8376-4c58-8768-6a240a444d68)

### Adding an Employee

![Add Employee](https://github.com/user-attachments/assets/98fcf6ba-fafb-4f0e-9b91-1d3f0c6bacd7)

### Editing Employee Details

![Edit Employee](https://github.com/user-attachments/assets/71175e82-8f2e-465f-9d19-95e93942102d)

![Edit Employee Details](https://github.com/user-attachments/assets/84525f33-900c-4cdc-af36-7fd34a2a7338)

### Employee Search

![Employee Search](https://github.com/user-attachments/assets/958e0046-a605-42cf-8ff6-257d1567ca5b)

### Deleting an Employee

![Delete Employee](https://github.com/user-attachments/assets/e9740a79-51e3-4cbc-af36-f7d34a2a7338)

## Features

- **Employee Listing:** View employee records in a dashboard interface.
- **Create Employees:** Add new employee records.
- **Update Employee Details:** Edit existing employee information.
- **Delete Employees:** Remove employee records with a confirmation step.
- **Employee Details:** View individual employee information.
- **Search:** Find employees by name or department.
- **Responsive Interface:** Layout adapts to different screen sizes.
- **Dark-Themed UI:** Consistent dark interface styling.

## Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | Frontend application |
| React Router DOM 7 | Client-side routing |
| JavaScript | Application logic |
| CSS | Styling and responsive layouts |
| JSON Server | Mock REST API |
| Create React App | Development and build tooling |

## Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- npm (included with Node.js)

### 1. Clone the Repository

```bash
git clone https://github.com/Daniel-KK-world/MarkupAxis-emp_dashboard.git
cd MarkupAxis-emp_dashboard
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Start the Mock API

Open a terminal at the project root and run:

```bash
npx json-server --watch db.json --port 8000
```

The JSON Server instance will be available at:

```text
http://localhost:8000
```

Keep this terminal running while using the application.

### 4. Start the React Application

Open a second terminal at the project root and run:

```bash
npm start
```

The application will be available at:

```text
http://localhost:3000
```

## Running a Production Build

To generate an optimized production build:

```bash
npm run build
```

The generated files will be placed in the `build/` directory.

## Project Context

This application was developed independently as part of a frontend engineering technical assessment. It demonstrates practical implementation of React components, client-side navigation, CRUD workflows, API integration, and responsive interface design.

## Author

**Daniel Possible Kwabi**

- [GitHub](https://github.com/Daniel-KK-world)
