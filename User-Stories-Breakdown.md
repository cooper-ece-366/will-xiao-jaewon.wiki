[<<<< Back to the main wiki page](https://github.com/cooper-ece-366/will-xiao-jaewon/wiki/Requirements-for-Project-Dove)

## US-0
### Assigned to: Xiao 
Build a basis that has the basic functionalities for future development.

Details: We used exempli-gratia by Prof. Marano as a reference to build the prototype of our app. The simple app contains the working frontend and backend, and it can display the time and hard-coded store information boxes.
### Status: Completed

## US-1
### Assigned to: Xiao 
Add a header and a search bar.

Details: We added a header that has our app logo, app branding, and the navigation tab to our Github repo. A search bar prototype is built, but it is not connected to the backend so it is not working for now. <br>
Note: the search bar is improved in later sprints.
### Status: Completed

## US-2
### Assigned to: Xiao 
From FR-9, build a more friendly frontend greeting page (home page).

Details: Added an SVG city illustration as our home page, the houses will be filled with color once they are clicked. <br>
Credit: [City Illustration by Salzburg](https://codepen.io/lisilinhart/pen/MoqMQq)
### Status: Completed


## US-3
### Assigned to: Xiao 
Separate the single-page application into multiple tabs.

Details: We decided to make more tabs in the header to fit more future components that will be added soon. We added Store List, Profile, and Login tabs. <br>
Note: The profile tab is removed in the latest version.
### Status: Completed

## US-4
### Assigned to: Xiao 
Build a store information display and connect it to the server to retrieve data.

Details: Coordinated with Will to connect the frontend to the backend server to retrieve data and display the information of a store from a store list in the backend. The stores will be displayed randomly.
### Status: Completed

## US-5
### Assigned to: Jaewon
From UC-1, build a functional login page.
### Status: Completed

## US-6a
### Assigned to: Will
Provide an API call that converts the user input full address to longitude and latitude.

Details: Extracts a portion of the json data returned by the google geocoding API and stores it in the geometry column.
### Status: Completed

## US-6b
### Assigned to: Will
From UC-1, build a functional database and relevant functions for stores.

Details: Initially established connections and queried directly via a MySQL connection. Later migrated to JPA. 
### Status: Completed

## US-6c
### Assigned to: Jaewon
Implement necessary functions for stores into the database for the proximity page.
### Status: Completed

## US-7a
### Assigned to: Jaewon
Implemented a map feature to display location.
### Status: Completed

## US-7b
### Assigned to: Jaewon
Build and implement a page that shows the nearby stores and their info based on the user inputted location and distance.
### Status: Completed

## US-8a
### Assigned to: Will
From UC-10, create exact search calls for stores by keywords. 

Details: Created a custom query method where each keyword is being compared directly via a string comparison to the content of each column.
### Status: Completed

## US-8b
### Assigned to: Xiao
From UC-10, create the front-end search filter.

Details: Use the search bar created before, and implemented a search filter to it. Now the whole list of stores is displayed simultaneously as cards, and the search filter will find the stores that contain the keywords as the input changes and remove the cards with unrelated stores from the screen. <br>
Note: This feature is removed in later versions since this solution is not scalable.
### Status: Completed

## US-9
### Assigned to: Xiao
Build a store list with CRUD Operations.

Details: Built a store list page with functional dynamic pagination and search bar (only support exact search & not searching for density). Added the AddStore and UpdateStore components and deletion function.
### Status: Completed

## US-10
### Assigned to: Jaewon
Implement distance sorting based on latitude and longitude.
### Status: Completed

## US-11a
### Assigned to: Will
Migrate backend search functions to JPA.

Details: Created store as a model and extended the model to a JPA repository with return type as pages.
### Status: Completed

## US-11b
### Assigned to: Will
Provide CRUD support on back end.
### Status: Completed

## US-12
### Assigned to: Will
Introduce a foot traffic API to obtain the foot traffic data in a given area.

Details: Most foot traffic APIs on the market are charged, and the Google foot traffic API remains as the highest started request for many years. Due to this limitation, we have to abandon this idea.
### Status: Not completed, back to the backlog

## US-13
### Assigned to: Jaewon
Hyperlink the addresses to an external map.
### Status: Completed

## US-14
### Assigned to: Xiao
Add the store type column in the store list to support search by type.

Details: Add the store type as one of the attributes of the store. The users can search for the type of stores that they are looking for more efficiently without having a specific store name.
### Status: Completed

## US-15
### Assigned to: Xiao
Highlight the density based on their values.

Details: If the density is higher than 0.8, the density display will be red; if the density is less than 0.8 but higher than 0.5, the density display will be yellow; otherwise, the density display will be green.
### Status: Completed

## US-16
### Assigned to: Xiao
Hide the Google API key from the public repository.

Details: Removed the Google API key from our source code for security reasons. Now, the Google API key is documented in a private text file and should be put into the source code manually. <br>
Note: In the development stage, we set IP restrictions on the API key and only gave permission to the team members' IPs. After the submission, the IP restrictions will be removed.
### Status: Completed
