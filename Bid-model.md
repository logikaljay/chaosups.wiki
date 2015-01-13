```
    var bidSchema = new Schema({
        item: { type: Schema.Types.ObjectId, ref: 'Item' },
        user: { type: Schema.Types.ObjectId, ref: 'User' },
        amount: Number,
        zone: String,
        state: Number,
        endDate: { type: Date }
    });
```

## State
* 0 = running
* 1 = finished
