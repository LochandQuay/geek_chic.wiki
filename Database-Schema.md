# Database Schema

## users
| column name     | data type | details                   |
|:----------------|:---------:|:--------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |             
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| seller          | boolean   | not null, default false   |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## items
| column name        | data type | details                        |
|:-------------------|:---------:|:-------------------------------|
| id                 | integer   | not null, primary key          |
| name               | string    | not null                       |
| description        | text      | not null                       |
| quantity_available | integer   | not null                       |             
| price              | integer   | not null                       |
| seller_id          | boolean   | not null, indexed, foreign key |
| created_at         | datetime  | not null                       |
| updated_at         | datetime  | not null                       |

seller_id references users . 

## carts
| column name     | data type | details                        |
|:----------------|:---------:|:-------------------------------|
| id              | integer   | not null, primary key          |
| owner_id        | integer   | not null, indexed, foreign key |
| purchased       | boolean   | not null, default false        |
| seller_id       | integer   | not null, indexed, foreign key |             
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

owner_id references users . 
seller_id references users (one active cart per seller's store) . 

## cart_items
| column name     | data type | details                        |
|:----------------|:---------:|:-------------------------------|
| id              | integer   | not null, primary key          |
| cart_id         | integer   | not null, indexed, foreign key |
| item_id         | integer   | not null, indexed, foreign key |
| quantity        | integer   | not null                       | 
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

item_id references items . 
cart_id references carts . 

## reviews
| column name     | data type | details                        |
|:----------------|:---------:|:-------------------------------|
| id              | integer   | not null, primary key          |
| item_id         | integer   | not null, indexed, foreign key |
| author_id       | integer   | not null, indexed, foreign key |
| title           | string    | not null                       |             
| body            | text      | not null                       |
| rating          | integer   | not null                       |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

item_id references items . 
author_id references users . 

## favorites
| column name     | data type | details                        |
|:----------------|:---------:|:-------------------------------|
| id              | integer   | not null, primary key          |
| item_id         | integer   | not null, indexed, foreign key |             
| user_id         | integer   | not null, indexed, foreign key |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |

item_id references items . 
user_id references users . 