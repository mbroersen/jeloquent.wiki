# Class

Model: `Model should be extended from your custom model class`

### Constructor

constructor(fields): `super(fields) should contain array of field instances`


# Static Methods

className(): `returns className`

addIndex(name): `adds custom index in table of field.name`

getIndex(): `returns all indexes of table`

insert(data): `insert models and filled with json data in table`

update(data): `updates models by primary key in table with given json data`

delete(id): `deletes model from store by primaryKey`

find(ids): `return model or array of models from table`

all(): `returns all models from table`

ids(): `returns all primary keys from table`

# Methods

save(): `stores current model values to table`

fill(data): `fills model with json data`

toJson(fromRelation): `return json data of model and his nearest relations`

belongsTo(model, foreignKey): `returns BelongsTo relation`

hasMany(model, foreignKey): `return HasMany relation`

# Getters

primaryKey: `returns value of the primary key fields split with dashes`

primaryKeyName: `return the combined primary key name split with dashes`


