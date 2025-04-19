# Story map
![Story_Map](https://github.com/user-attachments/assets/bab360e3-0c6a-4fa0-94b9-b17e369562e0)



# Engine architecture
<img width="1373" alt="Screenshot 2025-04-19 at 4 09 05 PM" src="https://github.com/user-attachments/assets/6dabd244-a42c-4105-9664-a3cb7d8039f6" />


## Frontend: Ryan
### UI:
This module handles all user interactions and visual display, providing intuitive interfaces for wardrobe management, analytics, recommendations, and social features. 

- Swift UI Views for CRUD operations on clothing items MAKE WALL OF TEXT
- Analytics View: SwiftUI Charts library for data visualization
- Recommendations: Custom collection/grid views for outfit displays
- Community View: Social feed using UICollectionView with custom cells

- URLSession for REST API calls

## Core Engine
### Analytics: Stephen
### Recommendations: Stephen
### Previous Outfits: Stephen
### Closet CRUD:
### Social Features:
### Logging Outfits:
### Image Processing:


## Self-Hosted Server Instance
Our Django Python backend is not hosted on a 3rd-party cloud platform, but instead on a server configured by one of our team members (Brian) using their own hardware.

### Database (PostgreSQL):
Our Django API connects to and performs queries on a Postgres Database. We define the following tables for persistent data storage for our application:

| Table | Description |
| ----- | ----------- |
| `core_users` | Records user ids and usernames |
| `core_clothing` | Records data about individual garments such as the data created, color, fit, subtype, type, occasion, weather, precipitation, and its owner. |
| `core_outfit` | Records outfits uniquely and their dates worn |
| `core_outfititem` | Tracks the garment-outfit relation. That is, it records what garments were worn in what outfits |
| `core_tags` | Custom tags created by the user as additional metadata, associated with garments |

### File Storage (Cloudflare R2 Object Storage):
Image processing and retrieval is critical to Threadline. Therefore, we rely on Cloudflare's R2 Object Storage to host image files of user clothing. On file upload, the backend will perform image processing tasks like color detection and background removal and will then push the processed image to R2 for storage and record the file path in the database. On the frontend, the app will receive image information from the server in the form of a file path. It will use this path in combination with the domain for the R2 object storage to fetch the image directly from cloudflare.


## OpenWeatherMap APIs
This service provides real-time weather data used to filter and recommend appropriate outfits based on current conditions. The server calls the `https://api.openweathermap.org/data/2.5/weather` endpoint supplying an API key, latitude, longitude, and unit system as query parameters. The backend will then consume the JSON response and interpret it to classify weather conditions. In particular, temperatures are given in Fahrenheit which are then compared against ranges that map to different seasons like Summer or Winter. As for precipitation, the API response contains an id value for this condition. If the is in the range [200, 599], rain is predicted, and if it is in [600, 699] snow is predicted. The season and precipitation classifications are then used by the ranking stage of the algorithm to pull items from the database that are only appropriate for this weather. 








