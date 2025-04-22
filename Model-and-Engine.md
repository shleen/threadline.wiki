# Story map
![Story_Map](https://github.com/user-attachments/assets/bab360e3-0c6a-4fa0-94b9-b17e369562e0)



# Engine architecture
<img width="1339" alt="Screenshot 2025-04-19 at 7 09 14 PM" src="https://github.com/user-attachments/assets/f9754c3b-9783-49a6-9da8-d4909edcc663" />



## Frontend:
### UI:
Once the user signs in, they can access most major features from the Home screen. Users can upload clothing items via camera or gallery, with background removal and color detection handled automatically. Items are then tagged using a mix of preset and custom fields and added to the wardrobe view grid. From there, users can log outfits by selecting garments and optionally uploading a photo (shared to the social feed). The recommendation view shows generated outfits based on weather and past wear, with options to shuffle, swap, or add items. The analytics view displays usage stats and wear frequency via charts, while the declutter view suggests rarely worn items for removal. Recent outfits are shown as a scrollable list, and the social feed view shows shared outfits with the option to like posts. Every view communicates to the backend via the API Layer.

**Sign-In**
- [Sign-In View](https://github.com/shleen/threadline/blob/dd81120dfc983756adb10588164459de7d4ca4c6/app/threadline/SetupView.swift#L29-L71)
- [Username Validation](https://github.com/shleen/threadline/blob/dd81120dfc983756adb10588164459de7d4ca4c6/app/threadline/SetupView.swift#L17-L27)

**Home Page**
- [Navbar](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/HomeView.swift#L28-L62)
- [Parent home page component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/HomeView.swift#L74-L123)
- [Pre-fetched recommended outfits component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/HomeView.swift#L166-L256)
- [Feed - list view](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/FeedView.swift#L44-L52)
- [Feed - individual item](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/FeedView.swift#L128-L221)

**Upload and Tag Item**
* [Choose Tags and Categories for Item](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/TagView.swift#L109C21-L280C1)
* [Busines Logic and Data Manipulation](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/TagView.swift#L281C5-L460C1)
* [Primary and Secondary Color Displays](https://github.com/shleen/threadline/blob/c53fb893dc1c577b1700f186f586340d619f1c6a/app/threadline/TagView.swift#L90-L108)
* [Fetching Image processing API, converting color values into local color variable to display](https://github.com/shleen/threadline/blob/c53fb893dc1c577b1700f186f586340d619f1c6a/app/threadline/TagView.swift#L485-L546)

**Log an Outfit**
- [Component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/LogOutfitView.swift#L74-L169)
- [Function to make POST request to log outfit to backend](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/LogOutfitView.swift#L35-L69)

**Viewing Previous Outfits**
* [Recent Outfits Display](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/RecentView.swift#L28-L59)
* [Fetching Recent Outfits API](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/RecentView.swift#L98-L115)
* [Process and Load in images from API](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/RecentView.swift#L72-L96)

**Recommendation View**
* [Display each clothing item with ability to delete or swap item](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/GenerateView.swift#L41C21-L86C26) 
* [Add new item to outfit](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/GenerateView.swift#L88C25-L112C26)
* [Confirm Item](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/GenerateView.swift#L88C25-L112C26)
* [Helper Function Handlers](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/GenerateView.swift#L177C5-L251C2)
* [Rotate through recommended outfits](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/GenerateView.swift#L209-L212)

**Viewing all wardrobe items**
- [Main scrollable component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/WardrobeView.swift#L27-L50)
- [Function to GET wardrobe info from backend](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/WardrobeView.swift#L64-L90)
- [Individual item detailed view component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/WardrobeView.swift#L99-L171)

**Wardrobe analytics**
- [Parent component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/AnalyticsView.swift#L47-L69)
- [Total utilization component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/AnalyticsView.swift#L87-L114)
- [Type utilization component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/AnalyticsView.swift#L122-L151)
- [Most reworn component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/AnalyticsView.swift#L153-L180)
- [Getting utilization information from the backend](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/AnalyticsView.swift#L232-L265) 


**Declutter Frontend**
* [JSON Response Structs](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L10-L19)
* [Declutter View](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L21-L129)
* [Garment Deletion](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L131-L139)
* [Fetching Declutter API Call (Modification of Ryan’s Analytics Frontend for API calling)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L151-L180)
* [Convert Counts to Text](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L141-L149)
* [Posting Declutter API Call (Adapted from existing parts of the project like LogOutfit and GenerateView which make post calls)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L182-L218)

## Core Engine

### Analytics

The analytics component of the backend returns insightful statistics about clothing wearing habits to the frontend for display. This is performed by calling an API endpoint on our server. The first piece of data returned is the total percent of the wardrobe the user has utilized within the past month. Following this, the server returns for every type of clothing that a user has in their wardrobe, the percent utilization for it in in the last month (i.e, bottoms, dresses, etc.). Finally, the backend returns for each type the garment that has been worn the most in the month along with the number of wears.

Beyond providing wardrobe statistics, the analytics component also provides declutter recommendations to a separate view on the frontend via a different endpoint than the utilization information (see API documentation for more detail). The declutter recommendations consist of suggesting that the user delete items that were last worn more than a month ago (or never worn at all) and orders them in ascending order by the number of times they have been worn. Note, this recommendation will not include items that were added to the wardrobe within the last month so the backend does not suggest that the user remove items they have just acquired and have not had time to wear.

**Analytics Backend**
* [SQL Query (Utilization)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L38-L97)
* [SQL Query (Rewears)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L100-L148)
* [Query Execution Function](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L4-L18)
* [Python Data Manipulation (Utilization)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/functions.py#L194-L206)
* [Python Data Manipulation (Rewears)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/functions.py#L208-L214)
* [API Controller](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/views.py#L281-L292)

**Declutter Backend**
* [Declutter Recommendation API Endpoint Controller](https://github.com/shleen/threadline/blob/f3a5eac733d61f4b9d999e1149d8966246f8949f/backend/apps/core/views.py#L342-L352)
* [Clothing Item Soft Delete API Endpoint Controller](https://github.com/shleen/threadline/blob/f3a5eac733d61f4b9d999e1149d8966246f8949f/backend/apps/core/views.py#L354-L370)
* [SQL Query](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L301-L341)
* [API Controller Endpoint](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/views.py#L345-L355)
* [Query Execution Call](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/functions.py#L319-L323)
* [Query Execution Function](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L4-L18)

### Recommendations:

The recommendation component of the backend relies on an algorithm pipeline with weather filtering, item ranking, outfit formation, and layering stages to suggest pre-formed outfits to the user. The weather filtering stage relies on the OpenWeatherMap API (see below) for forecast insights and outfit formation utilizes color data extracted from a clothing image using the ColorThief library.

For a more detailed treatment of the recommendation algorithm, please consult its [specification](https://github.com/shleen/threadline/wiki/Recommendation-Algorithm) in the Wiki

**Backend**
* [Reranking Section of Query](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L177-L215)
* [Ranking SQL Query](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L151-L299)
* [Query Execution Function](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L4-L18)
* [Python Data Manipulation](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/functions.py#L48-L63)
* [API Controller](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/views.py#L240-L267)

### Logging Outfits:
Users can log their outfit by selecting items in their wardrobe or choosing one of the recommended outfits on the home screen. By logging an outfit, the analytics component can then use that data to return the insights and statistics about the user's wear history. Moreover, it also allows the user to see their previous outfits. 

**Back End Source Code**
* [Log Outfit API Endpoint Controller](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/backend/apps/core/views.py#L184-L238)


### Previous Outfits:
By calling an API endpoint, the backend will return to the user up to 15 of their most recently worn outfits with a timestamp for each. The outfits are sorted in reverse order by time (i.e, the most recently worn outfit comes first).

**Backend Code**
* [SQL Query](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L20-L35)
* [Query Execution Function](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L4-L18)
* [Python Data Manipulation](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/functions.py#L168-L190)
* [API Controller](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/views.py#L269-L279)

### Closet CRUD:
The user can manage their wardrobe by uploading their clothes with additional metadata like fit, tags etc., view their clothes, and delete them. When storing clothing items, we use convert the RGB value extracted by ColorThief in image processing stage to CIELAB for better presentation of differences between different colors, and we would convert it back to RGB when presenting these colors to the client.

We also recommend users what clothing item to delete based on how often they have worn a particular piece of clothing in the past month.

**Back End Source Code**
* [Clothing Item Creation API Endpoint Controller](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L17-L138)
* [Image Save in Temporary Directory Helper Function](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/functions.py#L225-L235)
* [RGB to CIELAB Conversion Function](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/utils.py#L21-L55)
* [Get User closet API Endpoint Controller](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L140-L182)
* [CIELAB to RGB Conversion Function](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/utils.py#L57-L86)

### Social Features:
When logging an outfit, users can choose to also upload an outfit picture of them wearing the items that they've selected. This is 'posting' onto the feed. Outfit posts will show up in the 'Recent Activity' feed at the bottom of the home page, where other users will be able to see the outfit image as well as the wardrobe items that were part of each outfit. Further, users are able to interact with the posts, by liking (or unliking posts).

**Back End Source Code:**
- [Outfit model change](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/models.py#L140)
- [Save outfit image](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L211-L227)
- [Controller to return the feed](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L375-L487)
- [Controller to handle liking outfit posts](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L489-L506)
- [Controller to handle unliking outfit posts](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L508-L527)

**Front End Source Code:**
- [Main feed component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/FeedView.swift#L33-L67)
- [Functions to query data from the backend](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/FeedView.swift#L69-L113)
- [Feed item component and like handler](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/FeedView.swift#L128-L241)


### Image Processing:
After selecting an image or taking a photo of a clothing item, the image is sent and first have its background removed, giving the clothing item image a clean look. Then, its primary and secondary is extracted for color matching. The user also have the option to choose another image, and this process will repeat until the user settles for a satisfactory image and officially creates the clothing item.

**Back End Source Code:**
* [Image process API Endpoint Controller (Color Extraction + Background Removal)](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L294-L338)
* [Save image in temp directory helper function](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/functions.py#L226-L235)
* [Image Background Removal helper function](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/functions.py#L238-L239)
* [Color Palette Extraction helper function](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/functions.py#L243-L245)
* [Image Compression helper function](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/functions.py#L217-L223)

## Self-Hosted Server Instance
Our Django Python backend is not hosted on a 3rd-party cloud platform, but instead on a server configured by one of our team members (Brian) using their own hardware. The server is accessed by the front end using ngrok API endpoints.

### Database (PostgreSQL):
Our Django API connects to and performs queries on a Postgres Database. We define the following tables for persistent data storage for our application:

| Table | Description |
| ----- | ----------- |
| `core_users` | Records user ids and usernames |
| `core_clothing` | Records data about individual garments such as the data created, color, fit, subtype, type, occasion, weather, precipitation, and its owner. |
| `core_outfit` | Records outfits uniquely and their dates worn |
| `core_outfititem` | Tracks the garment-outfit relation. That is, it records what garments were worn in what outfits |
| `core_tags` | Custom tags created by the user as additional metadata, associated with garments |

[Django database setup for Postgres](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/backend/apps/core/models.py#L9-L154)

### File Storage (Cloudflare R2 Object Storage):
Image processing and retrieval is critical to Threadline. Therefore, we rely on Cloudflare's R2 Object Storage to host image files of user clothing. On file upload, the backend will perform image processing tasks like color detection and background removal and will then push the processed image to R2 for storage and record the file path in the database. On the frontend, the app will receive image information from the server in the form of a file path. It will use this path in combination with the domain for the R2 object storage to fetch the image directly from cloudflare.

[Example call to R2 from frontend](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/DeclutterView.swift#L64-L73)


## OpenWeatherMap API
Threadline uses the `/weather` endpoint from the [OpenWeatherMap](https://openweathermap.org/current#one) API for current weather insights based on the user's location.

The user's location (latitude and longitude) are retrieved on their device, which is passed via query parameter to the backend during any HTTP GET request to `/recommendation/get`, which will (1) check if we have weather data cached for that location within the last 6 hours, and if not, (2) makes a call to OpenWeatherMap's `/weather` endpoint to retrieve the current weather, and (3) caches it for future use.

This information is then used as part of the context that goes into our outfit recommendation algorithm, so that we can recommend outfits that are suitable for the current weather.

For a more detailed treatment of this API call and example source code for it, please see the [API Documentation Section](https://github.com/shleen/threadline/wiki/APIs-and-Controller#3rd-party-weather-api)








