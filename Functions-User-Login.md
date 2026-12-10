# Login (NEEDS TO BE CHECKED AGAIN)

The login functionality secures access to SmartMonitoring.
The following components are used for the login functionality:
- SWAC component: User
- SmartUser

## Function 1: Login via the start page

Prerequisites:
- Frontend is reachable

Procedure:
1. When the start page is accessed, a login form appears.
   - The username and password can be entered.
   - After clicking the login button, the user is authenticated.
   - The user is redirected to the dashboard page.

## Function 2: Login via any subpage

Prerequisites:
- Frontend is reachable
- The user is not logged in

Procedure:
1. When any subpage is accessed, a blue login overlay appears | a login form appears on a blue background. The page behind it is not visible.
   - The username and password can be entered.
   - After clicking the login button, the user is authenticated.
   - The input area disappears and the page is displayed.

## Function 3: Login via the start page (touchscreen)

Prerequisites:
- Frontend is reachable
- A touchscreen is used

Procedure:
1. When the start page is accessed, a login form appears.
   - The username and password can be entered using an on-screen keyboard that is displayed when the user clicks in the input field.
   - After clicking the login button, the user is authenticated.
   - The user is redirected to the dashboard page.

## Function 4: Activation and deactivation of user management

Procedure:
1. The function management can be accessed via the administration menu.
2. The setting can be toggled by clicking "Activate/deactivate user management" | "Benutzerverwaltung aktivieren / deaktivieren" 