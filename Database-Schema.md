# Database Schema
A database schema for PostgresQL using Sequelize ORM
### Users
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`             | integer     |not null, primary key   |
|`userName`       |string       |not null, unique        |
|`email`          |string       |not null, unique        |
|`hashPass`       |string       |not null, unique        |

### Recipes
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`title`        |string       |not null                  |
|`description`  |text         |                          |
|`prep`         |text         |                          |
|`type`         |integer      |    ??                    |
|`recipeType`   |string       | not null                 |
|`dietType`     |string       | not null                 |

### CookBooks
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`userId`       |integer      |references(User.id)       |

### CookBookRecipes
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`recipeId`     |integer      |references(Recipe.id)     |
|`cookBookId`   |integer      |references(CookBooks.id)  |
|`cooked `      |boolean      |                          |        

### Reviews

|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |
|`userId`       |integer      |                          |

### Likes
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |

