```
    var itemSchema = new Schema({
        state: Number,
        name: String,
        zone: { type: Schema.Types.ObjectId, ref: 'Zone' },
        run: { type: Schema.Types.ObjectId, ref: 'Run' },
        currentBid: { type: Schema.Types.ObjectId, ref: 'Bid' }
    });
```

## State
* state 0: approved
* state 1: unapproved
* state 2: won
* state 3: sent