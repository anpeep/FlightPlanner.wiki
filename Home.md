# Flight Planner Web Application  

## Overview  
This project is a **Vue.js and Spring Boot** web application designed to help air travelers plan flights and receive seat recommendations based on their preferences.  

The application provides the following features:  
- Flight selection with filtering options  
- Intelligent seat recommendations based on traveller preferences  
- A visual seating plan for selecting seats  
- Randomly generated occupied seats to simulate real-world scenarios  

## Used technologies in the project

* Backend: Java, Spring Boot, JPA/Hibernate, PostgreSQL, Liquibase
* Frontend: Vu 3e, Axios, Leaflet, Vuetify 3
* Containers: Docker
* Extra: Maven, Git, org.json, MapStruct, Lombok
## Features  

### Flight Selection  
Users can browse all available flights and apply filters to find suitable options. Possible filters include:  
- **Destination** – Select a preferred destination  
- **Date** – Choose a departure date  
- **Flight time** – Filter by time of the flight  
- **Price** – Search flights within a specific budget  

### Seat Recommendation  
Once a user selects a flight, the application suggests the best available seats based on preferences such as:  
- **Window seat**  
- **Extra legroom**  
- **Close to the exit**  
- **Seats together** (for multiple passengers)  

The seating arrangement is visualized on a seat map, and occupied seats are randomly generated for a more realistic experience.  

## Development Notes
Time spent on development: 27h
Challenges faced: Most difficult part came 1 day before deadline when I discovered that all my flight generating logic was wrong. I generated everything after passenger had chosen the departure, arrival city, ticket count and date but that was not recommended.
Resources used: ChatGPT and Vue and Vuetify documentation. This was the first time I tried Vuetify.
Unresolved issues: Right know I made it that I will only recommend seats based on the filters. If the count is bigger than the count from filters then I won't show some random seats.
Assumptions made: Biggest on was that I tried to prioritizes near seating filter. Coming up with that algorithm took really long time and at the end I abounded it.

I didn't leave any comment in my code, I find commenting weird, there is always too little or too much comments, based on personal opions.