## Overview
We will have a Django backend hosted on either AWS or GCP, and the frontend will communicate with the backend via a REST API, as documented below. Note that this is not set in stone yet and may change as development progresses.

<br /> 

### POST `/garment/create`
Create clothing item

parameters:
- image
- tags: object with key value pairs

<br /> 

### GET `/closet/get`
Get all clothing items in the user's closet

response:
- items: { image, tags: { key value pairs } }[]

<br /> 

### GET `/outfit/get`
Get an outfit recommendation based on items in the user's closet
- items: { image, tags: { key value pairs } }[]

<br /> 

### GET `/utilization/get`
Returns a list of statistics relating to wardrobe utilization. This may include things like most worn items or least worn items. This will be decided later. Check back!

<br /> 

### GET `/community/get`
Returns a list of community outfit posts

response:
- posts: { image, user, posted_on }[]

<br /> 

### POST `/community/post`
Posts an outfit picture to the community feed

parameters:
- image


