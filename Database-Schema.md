## The Schema for a Single Stop  
The following is a MongoDB schema of a **stop**:  
```javascript
{
  startDate: Date,
  locationName: String,
  timeSpent: Number,
  lat: String,
  lng: String,
}
```

## The Schema for a Trip  
The following is a MongoDB schema of a **Trip**:  
```javascript
{
    title: { type: String, required: true },
    description: String,
    stops: [stop],
    userID: String,
}
```