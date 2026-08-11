# Use Case Details
###  Title: View Homepage
**Actor:** Guest User, Registered User

**Scenario:** 
1. User navigates to the LokLagbe website.
2. The system displays the homepage with all available job categories such as Electrician, Plumber, Painter, Carpenter, AC Technician, and General Labor.
3. Guest users can view the homepage and browse job categories without logging in.
4. The homepage prompts unauthenticated users to log in or register if they attempt to proceed beyond browsing.

**Exception:**  
1. Too many simultaneous server requests can cause server traffic and slow down the page load.
2. Database connection failure may prevent job categories from loading.

**Precondition:**
1. User has a device with internet connectivity.
2. User is familiar with web browsing and can interact with a website.

**Postcondition:**
1. Successful: User can view the homepage and all job categories.
2. Unsuccessful: Due to server error the homepage fails to load. An error message is displayed and the user is asked to try again.
3. Exception: Stay on the same page if possible.


### Title: Register Account
**Actor:** Guest User

**Scenario:**
1. Guest user clicks the Register option.
2. The system displays a registration form requesting full name, email address, and password.
3. User fills in all required fields and submits the form.
4. The system validates the input, checks that the email is not already in use, and creates a new account.
5. The system redirects the user to the login page upon successful registration.

**Exception:**
1. If the email address is already registered the system displays an appropriate error message.
2. If the password does not meet the minimum length requirement the system displays a validation error.
3. User input error such as an invalid email format must be caught and flagged before submission.

**Precondition:**
1. User has a device with internet connectivity.
2. User is familiar with web browsing and can interact with a website.
3. User does not already have a registered account.

**Postcondition:**
1. Successful: A new user account is created and stored in the database. User is redirected to the login page.
2. Unsuccessful: Due to server error or validation failure the account is not created. The user sees an error message and is asked to try again.
3. Exception: Stay on the registration page.


### Title: Login
**Actor:** Guest User, Registered User

**Scenario:** 
1. The system displays the login page requesting email/phone number and password.
2. User enters valid login credentials and submits the login form.
3. The system verifies the provided login information against database records.
4. If the given credentials are correct, the system redirects the user to the homepage.
5. The user maintains the session until the user explicitly logs out.

**Exception:**
1. If the email/phone number or password is incorrect, the system displays an error message indicating invalid login credentials.
2. If the user account is not found, the system asks the user to register a new account.
3. If the server or database connection fails, the system displays a technical error message and asks the user to try again.

**Precondition:**
1. User may or may not have a registered account in LokLagbe. 
2. The user account must be active and not suspended by the system administrator. 
3. The user's account credentials must already exist in the system database. 
4. User must remember their registered login credentials.

**Postcondition:**
1. Successful: User is authenticated successfully and redirected to the homepage.
2. Unsuccessful: User remains on the login page and receives an appropriate error message.
3. Exception: The system maintains the current page state and allows the user to retry.


### Title: Manage User Profile
**Actor:** Registered User

**Scenario:** 
1. User navigates to their profile page from the navigation menu. 
2. The system displays user information including name, contact details, address, profile image.
2. User can click the edit button and update existing profile information or add additional details to their profile. 
3. The system saves the updated profile information in the database.
4. The system displays a confirmation message indicating that the profile has been updated successfully and displays updated information without a refresh.

**Exception:**
1. If required fields are left empty, the system asks the user to complete all mandatory fields.
2. If the database update fails, the system displays an error message and the changes are not saved.
3. If the uploaded profile image format is unsupported, the system rejects the file and asks the user to upload a valid image.
4. The email field is locked and cannot be edited after registration.


**Precondition:**
1. User must be logged into the system.
2. User must have access to the profile management option.
3. The system database must be available.

**Postcondition:**
1. Successful: User profile information is updated successfully, stored in the database and reflected on the page immediately.
2. Unsuccessful: Due to server error changes are not saved and user is asked to retry, while previous profile information remains unchanged.
3. Exception: The user remains on the profile page and can attempt the update again or the system preserves the entered changes if possible.


### Title: Manage Labor Listings
**Actor:** System Administrator

**Scenario:** 
1. The system displays the list of all labor profiles with relevant information such as name, category, skills, availability, status, and contact details. 
2. The administrator can add a new labor listing, update an existing labor listing, or remove a labor listing from the system. 
3. The administrator enters or modifies the required labor information and submits the changes. 
4. The system validates the entered information and updates the database accordingly. 
5. The system displays a confirmation message indicating that the labor listing has been managed successfully. 


**Exception:**
1. If required fields are left empty, the system asks the user to complete all mandatory fields.
2. If the database update fails, the system displays an error message and the changes are not saved.
3. If the uploaded profile image format is unsupported, the system rejects the file and asks the user to upload a valid image.
4. The email field is locked and cannot be edited after registration.


**Precondition:**
1. User must be logged into the system.
2. User must have access to the profile management option.
3. The system database must be available.

**Postcondition:**
1. Successful: User profile information is updated successfully, stored in the database and reflected on the page immediately.
2. Unsuccessful: Due to server error changes are not saved and user is asked to retry, while previous profile information remains unchanged.
3. Exception: The user remains on the profile page and can attempt the update again or the system preserves the entered changes if possible.


### Title: Edit System Database
**Actor:** Administrator

**Scenario:** 
1. The system displays the database management page with available system records.
2. The administrator selects the record that needs to be edited.
3. The system displays the selected record and its current information.
4. The administrator updates the required information and submits the changes.
5. The system validates the updated information and saves the changes to the system database.
6. The system displays a confirmation message indicating that the database record has been updated successfully.

**Exception:**
1. If required fields are left empty, the system asks the administrator to complete all mandatory fields.
2. If the selected record cannot be found, the system displays an error message and refreshes the database records.
3. If the database update fails, the system displays an error message and the changes are not saved.
4. If the updated information violates system constraints (such as duplicate unique values), the system notifies the administrator and requests valid information.
5. If the server or database connection fails, the system displays a technical error message and asks the administrator to try again.

**Precondition:**
1. Administrator must be logged into the system. 
2. Administrator account must have permission to edit system database records. 
3. The system database must be available. 
4. The selected database record must exist. 

**Postcondition:**
1. Successful: The selected database record is updated successfully and the changes are stored in the database.
2. Unsuccessful: The database record remains unchanged if the update fails.
3. Exception: The administrator remains on the database management page and can attempt the update again.


### Title: View Labor Listings
**Actor:** Registered User

**Scenario:** 
1. User logs into the system and selects view labor listings.
2. The system displays labor listing page with a search bar option.
3. User can scroll and see all the available labors.
4. User can search labor using the search bar option by location, type of work, rating, review and wage per hour.
5. User can filter labor type using the dropdown.
6. User can view the information of a selected labor.

**Exception:**
1. If the search input contains invalid characters the system ignores them and performs the search on valid input only.
2. Server failure during search may prevent results from updating. An error message is displayed.

**Precondition:**
1. User must have a registered account. 
2. User must be logged into the system.

**Postcondition:**
1. Successful: Show labor list successfully. 
2. Unsuccessful: Due to server or database error the same page does not show the list of labors and shows an error message.
3. Exception: Stay in the same page and ask user to retry if possible.


### Title: Hire Labors
**Actor:** Registered User

**Scenario:** 
1. User selects the labor they like from the list.
2. The system shows the profile of the selected labor.
3. User can click the hire button to hire the selected labor.
4. User can make payment via online payment gateways or choose to proceed with cash after service. 
5. User can choose to give a tip. 
6. User completes payment.
7. Upon successful payment the hiring record is saved to the database and linked to the user's account.
8. The system shows a confirmation message.
9. User can leave ratings and write a review.

**Exception:**
1. If the user is not logged in and attempts to hire they are redirected to the login page.
2. If payment fails the hiring record is not saved, the user is shown an error message with an option to retry.
3. Server failure during confirmation may prevent the hiring request from being submitted.

**Precondition:**
1. User must have a registered account.
2. User must be logged in.
3. At least one labor listing is available.

**Postcondition:**
1. Successful: Hiring request is confirmed and payment is processed. The hiring record is saved to the database.
2. Unsuccessful: Due to payment failure or server error the hiring is not completed. The user sees an error message and can retry.
3. Exception: Return the user to the laborer's profile page.


### Title: Manage Favorite Laborers

**Actor:** Registered User

**Scenario:**

1. User logs into the LokLagbe system.
2. User navigates to the labor listings page.
3. The system displays available labor listings.
4. User selects a laborer they want to save as a favorite.
5. User clicks the "Add to Favorites" option.
6. The system saves the selected laborer to the user's favorite list.
7. The system displays a confirmation message indicating that the laborer has been added to favorites.
8. User can navigate to the "Favorite Laborers" section from their profile or navigation menu.
9. The system displays the list of laborers saved by the user.
10. User can select a favorite laborer to view their information.
11. User can remove a laborer from the favorite list.
12. The system removes the selected laborer from the user's favorite list and displays a confirmation message.

**Exception:**

1. If the user is not logged in, the system redirects the user to the login page.
2. If the selected laborer does not exist, the system displays an appropriate error message.
3. If the laborer is already in the user's favorite list, the system prevents duplicate entries and informs the user.
4. If the database update fails while adding or removing a favorite, the system displays an error message and the changes are not saved.
5. If the favorite laborer list cannot be retrieved, the system displays an error message and asks the user to try again.

**Precondition:**

1. User must have a registered account.
2. User must be logged into the system.
3. At least one labor listing must be available.
4. The system database must be available.

**Postcondition:**

1. **Successful:** The selected laborer is added to or removed from the user's favorite list successfully.
2. **Unsuccessful:** If the operation fails, the favorite list remains unchanged and an appropriate error message is displayed.
3. **Exception:** The user remains on the current page and can retry the operation.


### Title: View Hiring History

**Actor:** Registered User

**Scenario:**

1. User logs into the LokLagbe system.
2. User navigates to the hiring history option from their profile or navigation menu.
3. The system retrieves the user's previous hiring records from the database.
4. The system displays the hiring records in reverse chronological order, with the most recent hiring displayed first.
5. Each hiring record displays the laborer's name, job category, hiring date, base amount paid, and tip amount if applicable.
6. The system displays the rating submitted by the user for each hiring transaction, if available.
7. User can review their previous hiring transactions and identify laborers they have hired before.
8. If the user has no previous hiring records, the system displays an appropriate empty-state message.

**Exception:**

1. If the user is not logged in, the system redirects the user to the login page.
2. If the database connection fails, the system displays an error message and asks the user to try again.
3. If a hiring record cannot be retrieved, the system displays an appropriate error message.
4. The system must not display another user's hiring history.

**Precondition:**

1. User must have a registered account.
2. User must be logged into the system.
3. The system database must be available.

**Postcondition:**

1. **Successful:** The user's previous hiring records are displayed successfully.
2. **Unsuccessful:** If the records cannot be retrieved, the system displays an appropriate error message.
3. **Exception:** The user remains on the hiring history page and can attempt to load the records again.


