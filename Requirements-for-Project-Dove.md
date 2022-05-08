
![Project Dove Structure](https://user-images.githubusercontent.com/55244797/157130332-df513fd1-d128-4b56-95b7-a59ffce68b68.jpg)



# Business Outcomes
## User Requirements


* (UR-1) Web App for any customers who would like to keep track of local businesses information around them. 
* (UR-2) Web App for any small local business owners who would like to advocate for their businesses. 
* (UR-3) The real time population density inside the business can be seen by all owners of the application. 
* (UR-4) The population density is updated whenever new customers scan a QR code when they enter and leave the business. 
* (UR-5) The customer user will be presented with recommendations based on the overall assessment of the store’s current status.
* (UR-6) The business owners will be presented with guidelines enforced by the government
* (UR-7) Based on individual preferences, customers can sort the businesses based on preferred category (e.g. population density, COVID prevention measures, etc)
* (UR-8) The customers will be able to provide feedback about the business.
* (UR-9) The business owners will be able to see the ratings of other businesses as well.
* (UR-10) The users will be able to search for businesses based on keywords.
* (UR-11) The user can change displays and dashboard widgets via settings (e.g. font size, color scheme, charts, colorblind support) 
* (UR-12) The user will need to create separate accounts if they want to utilize both the business owner services as well as customer services. . 
* (UR-13) Peak hours will be found optionally based on store population density and displayed optionally 


## System Requirements
* (SR-1) The user will use the app via a PC or mobile browser
* (SR-2) The rating of a business will be cumulative 
* (SR-3) COVID prevention measurements, peak hours and population data will be obtained through automated API calls
* (SR-4) Have algorithm to determine peak hours of businesses based on cumulative population data as well as recommendations to specific users
* (SR-5) Database service (mySQL, postgreSQL, CSV etc.)
* (SR-6) Database backup



# User Profiles (Role)
* The customer
* The system administrator
* The business owner

# Functional Requirements
* (FR-1) Requirement: From UR-1 and UR-2, the user will need to create accounts based on their roles. <br>
** (FR-1-A) Assumption(s): The registration verification process only applies to standard emails. <br>
* (FR-2) Requirement: From UR-4, the user will scan QR codes at participating businesses upon entry and departure. <br>
* (FR-3) Requirement: From UR-5. need the list of attributes of the businesses the user is interested in. <br>
* (FR-4) Requirement: From UR-4, cumulative rating will be appended to at the end of each day at midnight based on the date’s data. <br>
* (FR-5) Requirement: Based on FR-4, implement an algorithm that calculates the overall rating given relevant information. <br>
** (FR-5-A) Assumption(s): The business information is available for searching and ranking for recommendations. <br> 
* (FR-6) Requirement: Based on UR-8, a system supporting surveys and ratings will be implemented. <br>
* (FR-7) Requirement: From UR-9, the user will be able to sign in using their Google account. <br>
** (FR-7-A) Assumption(s): The user will have a preexisting Google account that they have access to. <br>
* (FR-8) Requirement: From UR-10, the user will be able to complete keyword queries to sort and categorize available businesses, ranked by category and recommendation. <br>
* (FR-9) Requirement: From UR-11, the user can access a settings menu to edit the app's display characteristics. <br>
* (FR-10) Requirement: From UR-12, the application will support registration of different types of accounts from the same email if needed. <br>
* (FR-11) Requirement: From UR-6, a list of requirements on COVID prevention measures will be made available to the everyone. <br>
* (FR-12) Requirement: From UR-9, information available to the customers will also be made available to other business owners. <br>
* (FR-13) Requirement: From UR-8, the comments and reviews provided by customers will be displayed after verification and corroboration by other customers



# Non-Functional Requirements

# Use Cases
* (UC-1): From FR-1, the user will go to the address https://TBA.com, choose sign-up to create their account, and register. <br>
** Assumption(s): The domain name is selected, owned, and configured for this app's use. <br>
* (UC-2): From FR-2, the user’s location data will be collected. <br>
* (UC-3) The user can maneuver through the list of recommended businesses in a category. <br> 
* (UC-4) From FR-4, the user can get the recommendations of businesses similar to what they own/visit regularly, which can be helpful for exploring other possibilities. <br>
* (UC-5) From FR-6, the store owners. <br>
* (UC-6) The user can sign-in/sign-up for their account on major browsers using their Google account. <br>
* (UC-7) From FR-16 The users of any role can email TBD@gmail.com to inquire with any questions and concerns

# User Stories <AGILE BACKLOG> <br>
* (US-1): UI design: Add a header and search bar. <br>
* (US-2): From FR-9, build a more friendly front end greeting page. <br>
* (US-3): From FR-8, implement algorithms for sorting by categories and recommending by general ratings. <br>
* (US-4): Build a more user-friendly front-end and connect it to the server. <br>
* (US-5): From UC-1, build a functional login page. <br>
* (US-6): From UC-1, build a functional database for login credentials and stores. <br>
* (US-7): From UC-2, incorporate a map and relevant information to improve user experience. <br>
* (US-8): From UC-10, develop a search filter for stores. <br>
* (US-9): Separate the single-page application into multiple tabs. <br>
* (US-10): Introduce a map API to obtain the address and density of the stores. <br>
* (US-11): Implement various search functions. <br>
* (US-12): Provide additional CRUD functionality to stores on multiple tabs. <br>