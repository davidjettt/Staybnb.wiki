# Spots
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

# Bookings
{
    bookingId: {
        bookingId,
        spotId,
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
        },
        userId,
        stateDate,
        endDate
    }
}