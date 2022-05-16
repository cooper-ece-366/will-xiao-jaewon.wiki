# Architecture Diagrams
## Overall Architecture 
![Overall design-Overall](https://user-images.githubusercontent.com/55244797/168508332-a96ee78a-d98a-4f77-9943-a6d6145b594d.jpg)
## UML Use Case Diagram
![Use case](https://user-images.githubusercontent.com/55244797/168497764-1a167599-b54b-4ecf-a149-2fe507410c2e.jpg)
## Sequence Diagram
![Overall design-Sequence](https://user-images.githubusercontent.com/55244797/168508357-47b468ad-50c4-4362-9650-edc9272bc7d5.jpg)
## Class Hierarchy Diagram
![Overall design-Class Hierarchy](https://user-images.githubusercontent.com/55244797/168508408-aac7b128-0abf-46c7-85ba-d242494f8c0f.jpg)

# Business Outcomes
## User Requirements


* (UR-1) Web App for any customers who would like to keep track of local businesses information around them. 
* (UR-2) Web App for any small local business owners who would like to advocate for their businesses.
* (UR-3) The population density is updated whenever new customers scan a QR code when they enter and leave the business. 
* (UR-4) The customer user will be presented with recommendations based on the overall assessment of the store’s current status.
* (UR-5) Users can find a store on map. 
* (UR-6) Based on individual preferences, customers can sort the businesses based on preferred category. (e.g. population density, COVID prevention measures, etc)
* (UR-7) The customers will be able to correct information about businesses. 
* (UR-8) The users will be able to search for businesses based on keywords. 
* (UR-9) The user can change displays and dashboard widgets via settings. 
* (UR-10) No user data collection. 


## System Requirements
* (SR-1) The user will use the app via a PC or mobile browser
* (SR-2) The information of a business will be cumulative 
* (SR-3) COVID prevention measurements, peak hours and population data will be obtained through automated API calls
* (SR-4) Have automated algorithms to collect and convert user location without storage. 
* (SR-5) Database service (MySQL)
* (SR-6) Database backup



# Functional Requirements
* (FR-1) Requirement: From UR-1 and UR-2, the user can choose to login with their google account. <br>
* (FR-2) Requirement: From UR-1, the user can provide their location information by text. <br>
* (FR-3) Requirement: From UR-8, the user can search for stores with exact keywords. <br>
* (FR-7) Requirement: From UR-9, the user will be able to sign in using their Google account. <br>
** (FR-7-A) Assumption(s): The user will have a preexisting Google account that they have access to. <br>
* (FR-8) Requirement: From UR-10, the user will be able to complete keyword queries to sort and categorize available businesses, ranked by category and recommendation. <br>
* (FR-9) Requirement: From UR-11, the user can access a settings menu to edit the app's display characteristics. <br>
* (FR-10) Requirement: From UR-6, a list of requirements on COVID prevention measures will be made available to the everyone. <br>



# Non-Functional Requirements

# Use Cases
* (UC-1): From FR-1, the user will go to the address https://TBA.com, choose sign-up to create their account. <br>
** Assumption(s): The domain name is selected, owned, and configured for this app's use. <br>
* (UC-2): From FR-2, the user’s location data will be collected and recorded. <br>
* (UC-3) The user can maneuver through the list of recommended businesses in a category. <br> 
* (UC-4) From FR-4, the user can get the recommendations of businesses similar to what they own/visit regularly, which can be helpful for exploring other possibilities. <br>
* (UC-5) Users can see stores in the proximity along with a slider bar. <br>
* (UC-6) The user can sign-in with their account on major browsers using their Google account. <br>
* (UC-7) From FR-16, the users can email TBD@gmail.com to inquire with any questions and concerns. <br>
* (UC-8) From UR-8, users will be able to correct information about stores. <br>
* (UC-9) From UR-9, users will be able to delete stores that they are no longer interested. <br>


# User Stories <AGILE BACKLOG> <br>
For a more detailed User stories breakdown, visit [Project Dove user stories Breakdown](https://github.com/cooper-ece-366/will-xiao-jaewon/wiki/User-Stories-Breakdown)
* (US-1): UI design: Add a header and search bar. <br>
* (US-2): From FR-9, build a more friendly front end greeting page. <br>
* (US-3): From FR-8, implement algorithms for sorting by categories and recommending by general ratings. <br>
* (US-4): Build a more user-friendly front-end and connect it to the server. <br>
* (US-5): From UC-1, build a functional login page. <br>
* (US-6): From UC-2, incorporate a map and relevant information to improve user experience. <br>
* (US-7): From UC-10, develop a search filter for stores. <br>
* (US-8): Separate the single-page application into multiple tabs. <br>
* (US-9): Introduce a location API to obtain the address and density of the stores. <br>
* (US-10): Implement various search functions. <br>
* (US-11): Provide additional CRUD functionality to stores on multiple tabs. <br>
* (US-12): Find an API call that returns foot traffic data of selected stores. <br>
* (US-13): Addresses can be hyperlinked to a map. <br>
* (US-14): Add store types. <br>
* (US-15): Stores have their density highlighted in various colors based on recommendations. <br>
* (US-16): Hide API key from public. <br>
* (US-17): Implement tests on various components. <br>