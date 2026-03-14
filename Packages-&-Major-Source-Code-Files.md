constructflow/ :
Main application directory containing the ConstructFlow frontend.

constructflow/public/ :
Contains static public assets that are served directly.

* Application logo
* Redirect configuration for deployment

constructflow/src/ :
Core source code for the application.

Sub-packages:

1) components/ : Reusable UI components used across the application
2) pages/ : Page-level components corresponding to application routes
3) contexts/ : Global state management using React Context
4) styles/ : CSS stylesheets for pages and components
5) assets/ : Images and static frontend assets

__tests__/ : Unit and integration test files

deliverables/
* Contains course-related submission documents such as planning reports.

🔹 Major Source Code Files
* Application Entry & Configuration

1.index.html :
Base HTML file that loads the React application.

2.main.jsx :
Entry point that renders the React app into the DOM.

3.App.jsx :
Root component that defines application routing and layout.

4.vite.config.js :
Configuration file for the Vite build tool.

5.package.json :
Defines project dependencies, scripts, and metadata.

6.README.md :
Code to run the main application.

7.firebase.js :
Firebase setup to handle authentication and cloud databse for ConstructFlow.

* Core Logic & Services

1.firebase.js :
Configures Firebase authentication and database services used by the app.

2.AuthContext.jsx :
Manages global authentication state and user roles.

* Key UI Components

1.BlueprintCanvas.jsx :
Handles interactive blueprint rendering and section visualization.

2.TaskList.jsx :
Displays and manages assigned tasks for users.

3.Sidebar.jsx :
Provides role-based navigation for managers and workers.

4.AuthModal.jsx :
Handles user login and signup functionality.

5.ProjectCard.jsx :
Reusable card component for displaying individual project information.

6.SectionCard.jsx :
Card component representing a defined section a blueprint.

7.Header.jsx :
Top navigation header comment displayed across all pages.

8. SignInGate.jsx :
Security gate for pages that require login.

* Page Components

1.LoginPage.jsx :
User authentication page.

2.ManagerDashboard.jsx :
Dashboard view for project managers.

3.WorkerDashboard.jsx :
Dashboard view for construction workers.

4.ProjectsPage.jsx :
Displays and manages construction projects.

5.OrganizationPage.jsx :
Shown to workers who don't belong to any organisation yet.

6.SettingsPage.jsx :
View profile info, update display name, change password, and delete account.

7.WorkersPage.jsx :
Manager-only page showing all workers in the current organisation.

8.TasksPage.jsx :
Page showing all the assigned tasks to the worker.

9.BlueprintViewer.jsx :
Role-aware blueprint page.

10.WorkerOnboarding.jsx :
Allows worker to join a project.
🔹 Testing Files

1.auth.test.jsx :
Tests authentication-related functionality such as login and logout.

2.workflow.test.jsx :
End-to-end workflow tests for ConstructFlow 