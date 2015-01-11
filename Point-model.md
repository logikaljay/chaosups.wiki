```
    var pointSchema = new Schema({
        amount: Number,
        state: Number,
        user: { type: Schema.Types.ObjectId, ref: 'User' },
        zone: String
    });
```

## Point.state
* state 0: approved
* state 1: unapproved
