# High Level Architecture

<p align="center">
<img src="https://user-images.githubusercontent.com/32670283/158574626-612383d3-c532-4d49-bdfd-8d479c444597.png" />
</p>

# Database Architecture

<p align="center">
<img src="https://user-images.githubusercontent.com/32670283/164960024-2f2be689-c40d-4f8b-8bbd-57b0c35c7df9.png" />
</p>

## Collections

The database model will be applied with Firebase Firestore. The data will be stored in collections as JSON objects.
The representation of these collections will be as follows:

**NOTE**: There are no `id` fields in this application since the name of the document is its identifier.

```json
"users": {
    "email": string,
    "full_name": string
}

"reports": {
    "user_id": string,
    "hazard_type": string,
    "location": GeoPoint,
    "photos": array<string>,
    "freetext": string,
    "consent": boolean,
    "created_at": timestamp
}

"hazard_type": {
    "title": string,
    "icon": string,
    "fields": array<string>,
    "good_images": array<string>,
    "bad_images": array<string>
}

"responsible": {
    "hazard_type": string,
    "location": GeoPoint,
    "email": string
}

"post_news": {
   "title": string,
   "text": string,
   "image": string,
   "link": string 
}

"news": {
    "text": string
}

"app_info": {
    "key": string,
    "value": string
}
```

## Access Control
Collection|User|Admin
---|---|---
users|None|R/W
reports|R/W|R/W
hazard_type|R|R/W
responsible|-|R/W
post_news|R|R/W
news|R|R/W
app_info|R|R/W

*R: Read, W: Write, R/W: Read and Write, -: None*