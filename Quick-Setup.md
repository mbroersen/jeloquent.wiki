
## Install
```
npm i jeloquent
```

## Create classes
```js
import {BelongsTo, Model, Field, HasMany, HasManyThrough} from 'jeloquent';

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

export default class Team extends Model {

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

export {
    Comment,
    User,
    Team
}

```

## Setup store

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

