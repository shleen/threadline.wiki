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
- Swift UI Views for CRUD operations on clothing items
- Analytics View: SwiftUI Charts library for data visualization
- Recommendations: Custom collection/grid views for outfit displays
- Community View: Social feed using UICollectionView with custom cells

### Network Layer:
- URLSession for REST API calls

## Apple Vision Framework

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
This module generates outfits suggestions based on user filtering and a ranking algorithm.

- Preference/Utility Filtering:
  * pandas for data filtering and setting 'rules' (e.g exclude summer wear in winter)
  * scikit-learn for user preference modeling
  * uses OpenWeatherMap API for utility filtering

- Ranking Algorithm:
  * numpy for matrix operations
  * Custom scoring algorithms

Item Matching:
  * networkx for outfit graph generation
  * Custom color harmony algorithms

### Outfit Generator:
  * Displays matched items based on item matching and ranking algorithm

### Social Features:

- Post Management: FastAPI endpoints + PostgreSQL
- Following System: Graph database patterns in PostgreSQL
- User Interactions: CRUD operations with FastAPI

### REST API Layer:
This module serves as the interface between the frontend and the backend. Allows communication through HTTP requests, handling operations like retrieving wardrobe data, style preferences and generated outfits.

- Use FastAPI to build REST endpoints

## Cloud Server (AWS)

### Database (PostgreSQL):
- Users table: profile data
- Clothing table: item metadata
- Outfits table: outfit compositions
- Social tables: posts, follows, likes

### File Storage (S3):
- Image storage with directories

## External APIs
- OpenWeatherMap to be used in utility filtering








