# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique | 
| `bio_header`     | string    | not null                  |  
| `bio`| string    | not null                  |        
| `password_digest` | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `campaigns`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`     | string    | not null |
| `tagline`     | string    | not null |
| `overview`     | string    | not null |
| `story`     | string    | not null |
| `faq`     | string    | not null |
| `image_url`     | string    | not null |
| `category`     | string    | not null |
| `goal`             | float    | not null |
| `end_date`             | datetime    | not null |
| `user`     | id    | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `title, unique: true`
+ index on `category`
+ user is a user ObjectID

## `species`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null |
| `description`       | string    | not null |
| `type`            | string    | not null |
| `status`            | string    | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `name, unique: true`
+ index on `type`

## `updates`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `body`       | string    | not null |
| `campaign`        | id    |                     | 
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ campaign is a campaign ObjectID


## `comments`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `campaign`        | id    |                    |
| `user`        | id    |                |
| `body`     | string    | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ user is a user ObjectID
+ campaign is a campaign ObjectID

## `contributions`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `campaign`        | id    |              |
| `user`        | id    |  |
| `perks`        | id    |  |
| `amount`     | float    | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ user is a user ObjectID
+ campaign is a campaign ObjectID
+ perk is a collection of perk ObjectID's

## `perks`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `campaign`        | id    |     |
| `cost`        | integer    | not null, indexed  |
| `title`     | string    | not null |
| `description`     | string    | not null |
| `inventory_info`     | string    | not null |
| `shipping_info`     | string    | not null |
| `est_shipping`     | string    | not null |
| `image_url`     | string    | not null |
| `option`     | string    | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ campaign is a campaign ObjectID