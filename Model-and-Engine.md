# Story map
<img width="1603" alt="story map" src="https://github.com/user-attachments/assets/5482f389-dc66-4f7b-8e1a-d5e5c5b2bb3d" />



# Engine architecture
<img width="1352" alt="Screenshot 2025-02-03 at 1 01 40 PM" src="https://github.com/user-attachments/assets/1bb9ea1f-3a1e-43e8-a03d-6069c9f031a0" />

```
TODO:
- List all components of your engine architectures and how they tie together.
- Draw a block diagram showing your data and control flows in the engine.
- For each block, describe how the functionalities will be implemented.
- If your app doesn't have its own engine, describe how you will use the platform- or 3rd-party SDKs to build your app.
- You can use your engine architecture slides from this assignment, but they must be accompanied by descriptive explanation.
```
## Frontend
### UI:
This module handles all user interactions and visual display, providing intuitive interfaces for wardrobe management, analytics, recommendations, and social features.

- Swift UI Views for CRUD operations on clothing items
- Analytics View: SwiftUI Charts library for data visualization
- Recommendations: Custom collection/grid views for outfit displays
- Community View: Social feed using UICollectionView with custom cells

### Network Layer:
This module manages all front and backend communication, handling API requests and file uploads.

- URLSession for REST API calls

## Apple Vision Framework
This module processes images locally on the device, preparing them for upload by removing backgrounds and extracting key features.

- Background removal: 
  * VNGenerateObjectnessBasedSaliencyRequest for isolating clothing

- Image Processing/Feature Analysis:
  * Core Image filters for color analysis
  * CIDetector for edge detection and shape analysis

## Core Engine
### Analytics:
This module provides wardrobe statistics and style analysis to help users understand their clothing usage patterns.

- Wardrobe Statistics:
  * pandas for data processing
  * numpy for numerical computations

- Style Analysis:
  * scikit-learn for pattern recognition
  * OpenCV for image feature extraction

### Recommendations:
This module generates outfit suggestions based on user filtering and a ranking algorithm.

- Preference/Utility Filtering:
  * pandas for data filtering and setting 'rules' (e.g exclude summer wear in winter)
  * scikit-learn for user preference modeling
  * uses OpenWeatherMap API for utility filtering

- Ranking Algorithm:
  * numpy for matrix operations
  * Custom scoring algorithms

- Item Matching:
  * networkx for outfit graph generation
  * Custom color harmony algorithms

### Outfit Generator:
This module combines the ranking results and item matching to create complete outfit suggestions that match user preferences and current conditions.
  * Displays matched items

### Social Features:
This module enables users to share outfits, follow others, and interact with the community through likes and comments.

- Post Management: FastAPI endpoints + PostgreSQL
- Following System: Graph database patterns in PostgreSQL
- User Interactions: CRUD operations with FastAPI

### REST API Layer:
This module serves as the interface between the frontend and the backend. Allows communication through HTTP requests, handling operations like retrieving wardrobe data, style preferences and generated outfits.

- Use FastAPI to build REST endpoints

## Cloud Server (AWS)

### Database (PostgreSQL):
This module stores all structured data for the application and manages user data, clothing metadata, outfit combinations, and social interactions.

- Users table: profile data
- Clothing table: item metadata
- Outfits table: outfit compositions
- Social tables: posts, follows, likes

### File Storage (S3):
This module handles storing and retrieving all clothing images and related media files.
- Image storage with directories

## External APIs
This service provides real-time weather data used to filter and recommend appropriate outfits based on current conditions.
- OpenWeatherMap to be used in utility filtering








