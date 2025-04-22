# Full UI/UX Flow Diagram
<img width="894" alt="Screenshot 2025-04-19 at 5 32 27 PM" src="https://github.com/user-attachments/assets/bd0edcaa-45fb-4a0e-b964-aa58d898a906" />


# UI/UX Design

## Home Screen
<img width="531" alt="image" src="https://github.com/user-attachments/assets/9e1e9518-d093-48de-b2a9-c11dcf94b6ed" />

The homepage is probably the screen that the user will spend the most time on, so we spent a lot of time thinking it through. Firstly, we've made all core features 1 click away (or even 0 clicks away!) from the home screen. e.g. Creating clothing, logging an outfit, viewing wardrobe analytics. Features that are "novel", for example, logging an outfit, are labelled with a title and in some cases a description to help the user understand the available features and how to get there.

There is a navbar at the bottom of the screen with intuitive icons. After analyzing our usability testing results, we decided to add labels to these icons as well, because our usability testing participants were prone to feeling lost while navigating around the app. We heard this in verbal feedback, and also in observing that 5 of 9 test subjects took at least twice the expected number of clicks for at least two separate tasks. 

The homepage also has a recommendation section, where outfit recommendations are eagerly generated, based on the items in the users wardrobe, and the current weather. The users are able to click into each outfit to modify them or log the outfit.

Finally, the homepage also has a social feed, where users can look at their own outfit images as well as those from other users. This feature allows them to share with the community what they've been wearing, how outfits have turned out, and to see other users' outfits for inspiration.

Frontend code:
- [Navbar](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/HomeView.swift#L28-L62)
- [Parent home page component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/HomeView.swift#L74-L123)
- [Pre-fetched recommended outfits component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/HomeView.swift#L166-L256)
- [Feed - list view](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/FeedView.swift#L44-L52)
- [Feed - individual item](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/FeedView.swift#L128-L221)

Backend code:
- [Fetch outfit recommendations controller](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L240-L267)
- [Feed getter controller](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L375-L487)
- [Feed like controller](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L489-L506)
- [Feed unlike controller](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L508-L527)

## Upload and Tag Item Flow
<img width="898" alt="Screenshot 2025-04-19 at 6 18 37 PM" src="https://github.com/user-attachments/assets/514195f0-b817-4cfb-9a4b-c579dfef8e48" />

Users can upload clothing items easily by taking a photo or choosing one from their gallery. In doing so, the app automatically removes the image background on the backend. The app automatically identifies the primary and secondary colors of the item. Users can make use of a combination of pre-determined and customizable tags for each piece of clothing. The Pre-determined tags include identification like "fit" and "subtype" are used for outfit recommendation. Customizable tags are additional meta data that can be used by the user for organization. After clicking the "done" button the garment will be added to the wardrobe.

Front End Code (Andy):
* [Choose Tags and Categories for Item](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/TagView.swift#L109C21-L280C1)
* [Busines Logic and Data Manipulation](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/TagView.swift#L281C5-L460C1)

Front End Code (James):
* [Primary and Secondary Color Displays](https://github.com/shleen/threadline/blob/c53fb893dc1c577b1700f186f586340d619f1c6a/app/threadline/TagView.swift#L90-L108)
* [Fetching Image processing API, converting color values into local color variable to display](https://github.com/shleen/threadline/blob/c53fb893dc1c577b1700f186f586340d619f1c6a/app/threadline/TagView.swift#L485-L546)

Backend code:
- [Clothing & Tag models and types](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/models.py#L13-L136)
- [Create clothing controller](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L17-L138)
- [Controller for Image Background Removal and Color Identification](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/backend/apps/core/views.py#L294-L338)

## Log an Outfit

<img width="678" alt="Screenshot 2025-04-16 at 2 59 33 PM" src="https://github.com/user-attachments/assets/f56d2963-84cd-435f-bcfb-f30064acebed" />

The log outfit view empowers the user to manually choose an outfit from their wardrobe. The view presents the tile grid of garments from the wardrobe view and the user can select items to add to their wardrobe. Users can select as many items as they would like and selected items are confirmed by the checkmark icon on the tile. When finished, the "Done" button is pressed and the garments are sent to server to record the outfit in the database with a timestamp. The user can also choose to upload a photo of their "outfit of the day" (OOTD) to send it to the social feed.

Frontend code:
- [Component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/LogOutfitView.swift#L74-L169)
- [Function to make POST request to log outfit to backend](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/LogOutfitView.swift#L35-L69)

Backend code:
- [Outfit and OutfitItem model](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/models.py#L138-L146)
- [Log outfit controller](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L184-L238)

## Viewing previous outfits

<img width="268" alt="Screenshot 2025-04-16 at 4 02 34 PM" src="https://github.com/user-attachments/assets/154843ab-4a44-42d7-977b-94a2195a626d" />

The previous outfits view empowers the user to learn and analyzer their style habits more qualitatively be examining what they have worn in the past. The view presents a scrollable list of up to 15 previously worn outfits. Each tile contains that was worn in that outfit and the timestamp of when it was worn. Outfits worn more recently appear closer to the top of the screen. If all garments do not fit on a tile, the user can scroll horizontally on it to reveal the remaining items in the outfit. Overall, this view is intended to be less quantitive than other components of the app like the item ranking phase in the recommendation algorithm or analytics view and seeks to provide the user with fast style inspiration.

Front End Code (James):
* [Recent Outfits Display](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/RecentView.swift#L28-L59)
* [Fetching Recent Outfits API](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/RecentView.swift#L98-L115)
* [Process and Load in images from API](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/RecentView.swift#L72-L96)

Backend Code (Stephen) -
* [SQL Query](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L20-L35)
* [Query Execution Function](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L4-L18)
* [Python Data Manipulation](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/functions.py#L168-L190)
* [API Controller](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/views.py#L269-L279)

## Recommendation View
<img width="779" alt="Screenshot 2025-04-19 at 6 17 07 PM" src="https://github.com/user-attachments/assets/a8f75982-2b8b-4b67-b4d8-3a31f59cdcb7" />


When the recommendation produces a set of outfits for the user, it will display images of those garments in each outfit. The user has the option to either accept a given outfit to wear or continuously generate new recommended outfits and view them. In addition, the user can choose to customize a recommendation to their own style preferences as seen above by replacing a garment or adding a new layer. 

The recommendation view has been refined due to usability testing results. For 5 tasks that involved this UI flow, only 2 tasks had a non-zero percent success rate and of those successfully completed, their success rates were 37.5% and 50%. This indicated to us that the recommendation flow prevent the app from delivering value. Namely, users struggled to generate a new recommended outfit when one was already presented so we added a shuffle icon with arrows to navigate between outfits. Additionally users struggled to customize a recommended outfit by either adding a new layer or replacing an item. To improve this aspect, the interchange/lines buttons were added for each garment to encompass the customization functionality leading to a cleaner and more intuitive design. This also removed several large buttons in the view by which users were confused.


Front End Code (Andy):
* [Display each clothing item with ability to delete or swap item](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/GenerateView.swift#L41C21-L86C26) 
* [Add new item to outfit](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/GenerateView.swift#L88C25-L112C26)
* [Confirm Item](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/GenerateView.swift#L88C25-L112C26)
* [Helper Function Handlers](https://github.com/shleen/threadline/blob/bbdeb1f92f97ae9e5e6c46c670cdda31f7b3da51/app/threadline/GenerateView.swift#L177C5-L251C2)

Front End Code (James):
* [Rotate through recommended outfits](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/GenerateView.swift#L209-L212)

Backend (Stephen):
* [Reranking Section of Query](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L177-L215)
* [Ranking SQL Query](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L151-L299)
* [Query Execution Function](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L4-L18)
* [Python Data Manipulation](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/functions.py#L48-L63)
* [API Controller](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/views.py#L240-L267)


## Viewing all wardrobe items

<img width="702" alt="Screenshot 2025-04-16 at 2 43 06 PM" src="https://github.com/user-attachments/assets/1e3fd9a5-1cd1-4a0c-9bbe-123fea9b8c43" />

This view enables the user to view all garments in their entire wardrobe in one place by presenting the items as a scrollable grid of tiles. If a user taps a tile with an image of their clothing, a pop-up window will appear with more information about the particular garment including an enlarged image, custom tags, type, subtype, fit, and occasion. The garment can be removed from the wardrobe by tapping the trash button which will dismiss the pop-up, redirect the user to the wardrobe, and it can be seen that the item will was removed immediately. The user can also dismiss the pop-up by pressing "done".

The wardrobe is accessible from only the home screen by pressing the "Browse your wardrobe button." This is to simply flow for accessing the wardrobe because we found that only 50% of test participants could access the wardrobe in 2 clicks or less.

Frontend code:
- [Main scrollable component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/WardrobeView.swift#L27-L50)
- [Function to GET wardrobe info from backend](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/WardrobeView.swift#L64-L90)
- [Individual item detailed view component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/WardrobeView.swift#L99-L171)

Backend code:
- [Get closet controller](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L140-L182)
- ['Delete' item controller](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/backend/apps/core/views.py#L357-L373)

## Wardrobe analytics

<img width="668" alt="Screenshot 2025-04-16 at 3 40 07 PM" src="https://github.com/user-attachments/assets/c7d9e255-1fb1-4def-a086-78155718eac3" />

The statistics or "analytics" view presents the user with data about their item wearing habits over the past month. As a circular progress bar, the user is shown what percentage of their entire wardrobe was worn over the past month. Beneath this stat, the app displays usage percentages on an individual clothing type basis. Specifically, of the types of clothing a user has in their wardrobe, it shows what percentage of that has been worn in the past month. Finally, the bottom of the view presents the most reworn items for each clothing type in the past month.

Backend code:
* [SQL Query (Utilization)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L38-L97)
* [SQL Query (Rewears)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L100-L148)
* [Query Execution Function](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L4-L18)
* [Python Data Manipulation (Utilization)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/functions.py#L194-L206)
* [Python Data Manipulation (Rewears)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/functions.py#L208-L214)
* [API Controller](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/views.py#L281-L292)

Frontend code:
- [Parent component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/AnalyticsView.swift#L47-L69)
- [Total utilization component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/AnalyticsView.swift#L87-L114)
- [Type utilization component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/AnalyticsView.swift#L122-L151)
- [Most reworn component](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/AnalyticsView.swift#L153-L180)
- [Getting utilization information from the backend](https://github.com/shleen/threadline/blob/8505149d98fd23b98fd7493b96fa6f2bd921a0de/app/threadline/AnalyticsView.swift#L232-L265) 

## Decluttering Help

<img width="887" alt="Screenshot 2025-04-16 at 2 22 09 PM" src="https://github.com/user-attachments/assets/a1714305-3330-4051-9dbd-5a13ebd99852" />

The declutter view presents the user with the garments in their wardrobe that have not been worn in more than a month. They are presented to the user, 3 at a time, where those who have been worn the least in this time frame are shown first. Garments that were added within the past month but never worn will not be recommended for decluttering in order to account for the situation where a user buys a new garment and immediately adds it to the app. Pressing one of the trash icons will remove the garment from the wardrobe. It will also display the next recommended item to declutter to the user. Pressing the "declutter all" button will remove all three items present from the wardrobe and present more recommendations if they are available. If there are no more recommendations to the declutter, the view will display a message indicating this.

Code Links:
Back End Code (Brian):
* [Declutter Recommendation API Endpoint Controller](https://github.com/shleen/threadline/blob/f3a5eac733d61f4b9d999e1149d8966246f8949f/backend/apps/core/views.py#L342-L352)
* [Clothing Item Soft Delete API Endpoint Controller](https://github.com/shleen/threadline/blob/f3a5eac733d61f4b9d999e1149d8966246f8949f/backend/apps/core/views.py#L354-L370)

Back End Code (Stephen):
* [SQL Query](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L301-L341)
* [API Controller Endpoint](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/views.py#L345-L355)
* [Query Execution Call](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/functions.py#L319-L323)
* [Query Execution Function](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/backend/apps/core/queries.py#L4-L18)

Front End Code (Stephen):
* [JSON Response Structs](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L10-L19)
* [Declutter View](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L21-L129)
* [Garment Deletion](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L131-L139)
* [Fetching Declutter API Call (Modification of Ryan’s Analytics Frontend for API calling)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L151-L180)
* [Convert Counts to Text](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L141-L149)
* [Posting Declutter API Call (Adapted from existing parts of the project like LogOutfit and GenerateView which make post calls)](https://github.com/shleen/threadline/blob/968e04f5d1cc34bfb5578c3f03a7f954e229379f/app/threadline/DeclutterView.swift#L182-L218)

