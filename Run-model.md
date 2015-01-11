```
    var runSchema = new Schema({
        state: Number,
        zone: { type: Schema.Types.ObjectId, ref: 'Zone' },
        leader: { type: Schema.Types.ObjectId, ref: 'User' },
        points: [{ type: Schema.Types.ObjectId, ref: 'Point' }],
        items: [{ type: Schema.Types.ObjectId, ref: 'Item' }],
        date: { type: Date, default: Date.now }
    });
```

## Run.state
* state 0: approved
* state 1: unapproved