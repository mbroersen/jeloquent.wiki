## Main usage
Should be added to the class field list.
The relations add helper getter and setters on the parent class of the relation

#### Supported Relations
* BelongsTo
* HasMany
* HasManyThrough
* HasOne
* MorphOne


```js
Class User extends Model {
  constructor() {
    const fields = [
      new BelongsTo(Team)
    ];

    super(fields);
  }
}

```


## BelongsTo

### import
```js
import {BelongsTo} from 'jeloquent';
```

### creation
```js
new BelongsTo(team);
```

## HasMany

### import
```js
import {HasMany} from 'jeloquent';
```
### creation
```js
new HasMany(User);
```

## HasManyThrough
### import
```js
import {HasManyThrough} from 'jeloquent';
```

### creation
```js
new HasMany(Comment, User);
```

## HasOne

### import
```js
import {HasOne} from 'jeloquent';
```

### creation
```js
new HasOne(User);
```

## MorphOne
### import
```js
import {MorphOne} from 'jeloquent';
```

### creation
```js
new MorphOne(Avatar)
```


