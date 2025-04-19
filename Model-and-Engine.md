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

### Database (PostgreSQL):
STEPHEN
| Table | Description |
| ----- | ----------- |
| `core_users` | Records user ids and usernames |
| `core_clothing` | Records data about individual garments such as the data created, color, fit, subtype, type, occasion, weather, precipitation, and its owner. |
| `core_outfit` | Records outfits uniquely and their dates worn |
| `core_outfititem` | Tracks the garment-outfit relation. That is, it records what garments were worn in what outfits |
| `core_tags` | Custom tags created by the user as additional metadata, associated with garments |

### File Storage (Cloudflare R2 Object Storeage):
STEPHEN
This module handles storing and retrieving all clothing images and related media files.
- Image storage with directories

## OpenWeatherMap APIs
This service provides real-time weather data used to filter and recommend appropriate outfits based on current conditions.
- OpenWeatherMap to be used in utility filtering








