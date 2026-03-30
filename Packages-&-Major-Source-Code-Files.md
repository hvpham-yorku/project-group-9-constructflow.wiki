constructflow/
- Main application directory containing the ConstructFlow frontend (React + Vite).

constructflow/public/
- Static public assets served directly by Vite.
- Includes:
  - favicon.svg (application logo)
  - _redirects (deployment redirect configuration)

constructflow/src/
- Core source code for the application.

Sub-packages inside src/
------------------------
components/
- Reusable UI components used across the application.
- Files:
  - AuthModal.jsx
  - BlueprintCanvas.jsx
  - Header.jsx
  - ProjectCard.jsx
  - SectionCard.jsx
  - Sidebar.jsx
  - SignInGate.jsx
  - TaskList.jsx

pages/
- Route-level page components for manager/worker workflows.
- Files:
  - BlueprintViewer.jsx
  - LoginPage.jsx
  - ManagerDashboard.jsx
  - MaterialsPage.jsx
  - OrganizationPage.jsx
  - ProjectsPage.jsx
  - ReportsPage.jsx
  - SettingsPage.jsx
  - ShiftPlannerPage.jsx
  - TasksPage.jsx
  - WorkerDashboard.jsx
  - WorkerOnboarding.jsx
  - WorkerShiftsPage.jsx
  - WorkersPage.jsx

contexts/
- Global state management using React Context.
- Files:
  - AuthContext.jsx

styles/
- CSS stylesheets for pages and components.

assets/
- Image/static frontend assets.
- Files:
  - react.svg

utils/
- Shared business/domain utility modules.
- Files:
  - inventoryDomain.js
  - materialsConstants.js
  - materialsRepository.js
  - projectProgress.js

__tests__/
- Unit and integration test files (Vitest + Testing Library).
- Files:
  - auth.test.jsx
  - inventory_domain.test.jsx
  - materials_constants.test.jsx
  - materials_integration.test.jsx
  - materials_repository.test.jsx
  - materials_ui.test.jsx
  - project_progress_tracking.test.jsx
  - shift_planner_manager.test.jsx
  - worker_assigned_tasks_dashboard.test.jsx
  - worker_clockin.test.jsx
  - worker_clockout.test.jsx
  - workflow.test.jsx

deliverables/
- Course-related submission documents (planning reports, logs, diagrams, peer review PDFs).


Major Source Code Files
=======================

Application Entry & Configuration
---------------------------------
1. index.html
- Base HTML file that loads the React application.

2. src/main.jsx
- Entry point that renders the React app into the DOM.

3. src/App.jsx
- Root component defining role-based routing and app shell wiring.

4. vite.config.js
- Vite configuration (build/test settings).

5. package.json
- Project metadata, scripts, and dependency definitions.

6. README.md (root and constructflow/README.md)
- Project overview and setup/run/testing instructions.

7. src/firebase.js
- Firebase initialization and exported services:
  - auth (authentication)
  - db (Firestore)
  - storage (Firebase Storage)

Core Logic & Services
---------------------
1. src/contexts/AuthContext.jsx
- Manages authentication/session state, roles, and profile lifecycle.

2. src/utils/materialsRepository.js
- Firestore CRUD and transactional logic for inventory/material assignment.

3. src/utils/inventoryDomain.js
- Pure domain rules for inventory normalization/validation/deduction.

4. src/utils/projectProgress.js
- Shared project/task/blueprint completion and status calculations.

Key UI Components
-----------------
1. src/components/BlueprintCanvas.jsx
- Interactive blueprint drawing and visualization canvas.

2. src/components/TaskList.jsx
- Task list rendering component.

3. src/components/Sidebar.jsx
- Role-based navigation for manager/worker users.

4. src/components/AuthModal.jsx
- Login/signup modal UI.

5. src/components/ProjectCard.jsx
- Reusable project summary card.

6. src/components/SectionCard.jsx
- Blueprint section card component.

7. src/components/Header.jsx
- Top navigation/header component.

8. src/components/SignInGate.jsx
- Guard UI for routes/features requiring sign-in.

Page Components
---------------
1. src/pages/LoginPage.jsx
- Authentication page.

2. src/pages/ManagerDashboard.jsx
- Dashboard for managers.

3. src/pages/WorkerDashboard.jsx
- Dashboard for workers (assigned tasks/clock flows).

4. src/pages/ProjectsPage.jsx
- Project listing, status/progress display, filtering.

5. src/pages/OrganizationPage.jsx
- Organization create/join flow for onboarding.

6. src/pages/SettingsPage.jsx
- Account/profile/password and account management.

7. src/pages/WorkersPage.jsx
- Manager page for worker management.

8. src/pages/TasksPage.jsx
- Project task management and task-level material assignment.

9. src/pages/BlueprintViewer.jsx
- Role-aware blueprint view/edit workflow.

10. src/pages/ShiftPlannerPage.jsx
- Manager shift planning/scheduling page.

11. src/pages/WorkerShiftsPage.jsx
- Worker shift viewing page.

12. src/pages/MaterialsPage.jsx
- Materials/inventory page shell.

13. src/pages/WorkerOnboarding.jsx
- Worker onboarding flow (project join UX).

Testing Files (Major)
---------------------
1. src/__tests__/auth.test.jsx
- Authentication behavior tests.

2. src/__tests__/workflow.test.jsx
- Broad workflow integration tests.

3. src/__tests__/project_progress_tracking.test.jsx
- Project progress calculation and status sync tests.

4. src/__tests__/materials_integration.test.jsx
- End-to-end material/inventory logic tests.

5. src/__tests__/shift_planner_manager.test.jsx
- Shift planning manager flow tests.
