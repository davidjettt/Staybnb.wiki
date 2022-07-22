# General structure of the redux state shape for features.

## Spots
```js
{
    spotId: {
        spotId,
        ownerId,
        address,
        city,
        state,
        country,
        lat,
        lng,
        name,
        description,
        price,
        previewImage
    }
}
```

## Reviews
```js
{
    reviewId: {
        reviewId,
        userId,
        spotId,
        review,
        starrs
    }
}
```

## Bookings
```js
{
    bookingId: {
        bookingId,
        spotId,
        userId,
        stateDate,
        endDate,
        Spot: {
            spotId,
            ownerId,
            address,
            city,
            state,
            country,
            lat,
            lng,
            name,
            price,
            previewImage
        }
    }
}
```
## Images
```js
{
    imageId: {
        imageId,
        spotId,
        reviewId,
        url
    }
}
```