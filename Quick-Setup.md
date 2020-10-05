
## Install
```
npm i jeloquent
```

## Create classes

`Models.js`
```js 
import {BelongsTo, Model, Field, HasMany, HasManyThrough} from 'jeloquent';

class User extends Model {
    constructor() {
        const fields = [
            new Field('id', true),
            new Field('name'),
            new Field('team_id'),
            new BelongsTo(Team),
            new HasMany(Comment)
        ];
        super(fields);
    }
}

class Team extends Model {

    constructor() {
        const fields = [
            new Field('id', true),
            new Field('name'),
            new HasMany(User),
            new HasManyThrough(Comment, User),
        ];

        super(fields);
    }
}

class Comment extends Model {

    constructor() {
        const fields = [
            new Field('id', true),
            new Field('title'),
            new Field('text'),
            new Field('user_id'),
            new BelongsTo(User),
        ];

        super(fields);
    }
}

export {
    Team,
    User,
    Comment,
}

```

## Setup store

`Store.js`
```js
import {Database, Store} from 'jeloquent';
import {User, Team, Comment} from './Models.js';

const models = [
    User,
    Team,
    Comment,
];

const store = new Store();
store.add(new Database('app', models));
store.use('app');
```

## Insert an array of json data objects

```js

User.insert(dataUsers);
Team.insert(dataTeams);
Comment.insert(dataComments);

```

