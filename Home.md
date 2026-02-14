Welcome to the project-group-9-constructflow wiki!

ConstructFlow is a web-based construction project management system designed to manage plumbing, electrical, and HVAC workflows.
The system separates responsibilities between project managers and construction workers, providing role-based dashboards, task tracking, blueprint visualization, and real-time authentication.

This wiki documents:

* Repository contents
* Packages and major source files
* System architecture (internal & external components)
* Dependencies between system components

project-group-9-constructflow/
│
├── constructflow/                # Main application (React frontend)
│   ├── public/                   # Static public assets
│   │   ├── _redirects
│   │   └── logo.png
│   │
│   ├── src/                      # Application source code
│   │   ├── __tests__/            # Unit and integration tests
│   │   │   └── auth.test.jsx
│   │   │
│   │   ├── assets/               # Images and static assets
│   │   │   └── react.svg
│   │   │
│   │   ├── components/           # Reusable UI components
│   │   ├── contexts/             # React context providers
│   │   ├── pages/                # Application pages (routes)
│   │   ├── styles/               # CSS stylesheets
│   │   │
│   │   ├── App.jsx               # Root application component
│   │   ├── main.jsx              # React entry point
│   │   ├── firebase.js           # Firebase configuration
│   │   └── setupTests.js
│   │
│   ├── index.html                # HTML entry point
│   ├── package.json              # Project dependencies
│   ├── vite.config.js            # Vite build configuration
│   └── README.md
│
├── deliverables/                 # Course submission documents
│   └── Planning_Document.pdf
│
└── README.md                     # Repository overview
