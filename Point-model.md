```
    var pointSchema = new Schema({
        amount: Number,
        state: Number,
        user: { type: Schema.Types.ObjectId, ref: 'User' },
        zone: String
    });
```

## Point.state
* 0 = approved
* 1 = unapproved
* 2 = spent
