# High Level Game Plan

# About

This app will allow locals to add customized, themed tours of their cities/towns. The local will add a title, desc, images from flickr. The app will generate a map from these images locations.

Users can browse these tours and pick one they like - it will show the map for them to visit.

# Schema

```
{
  "users": {
    "userId": {
      "name",
      "tours": [tourId1, tourId2 ... ]
    }
  },
  "tours": {
    tourId: {
      "title",
      "desc",
      "media": ["link1", "link2", ... ],
      locations: [loc1, loc2]
    }
  }
}
```

# Game Plan

1. Configre Firebase DB. (Find a basic tutorial on firebase documentation, follow it step by step, get something to happen)
2. Write a firebase.js module with all the functions that you need to make this work (ie: getAllTours, createNewTour)
3. Same thing for Flickr API (ie: getPhotosBySearchQuery, getLatLngFromPhoto)
4. Build UI
5. done
