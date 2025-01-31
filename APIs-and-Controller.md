```describe how your front-end would communicate with your engine: list and describe your APIs. This is only your initial design, you can change the APIs later, but you should start thinking about and designing how your front end will communicate with your engine. Your engine can be hosted on a back-end server or live on the front end, as part of or alongside your app. If you're using existing OS subsystem(s) or 3rd-party SDK(s) to implement your engine, describe how you will interact with these.```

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

### GET `/outfit/recommendation`
Get an outfit recommendation based on items in the user's closet
- items: { image, tags: { key value pairs } }[]

### GET `/utilization/get`

