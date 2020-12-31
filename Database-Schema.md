# Database Schema
A database schema for PostgresQL using Sequelize ORM
### Users
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`             | integer     |not null, primary key     |
|`userName`      |string       |not null, unique          |
|`email`          |string       |not null, unique          |
|`hashPass`       |string       |not null, unique          |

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

### CookBookRecipes
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |

### Reviews

|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |

### Likes
|**Column name**|**data type**|**details**               |
|---------------|-------------|--------------------------|
|`id`           | integer     |not null, primary key     |

