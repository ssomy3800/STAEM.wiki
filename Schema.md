# Schema

### `User`

|name|data type|detail|
|---|---|---|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`password digest`|string|not null|
|`session token`|string|not null, indexed, unique|

- Indexed on username, unique:true
- Indexed on session token, unique:true
- has one cart
- has many likes
- has many comments
-has many games


### `Cart`

|name|data type|detail|
|---|---|---|
|`id`|integer|not null, primary key|

- belongs to a user
- has many games

### `Game`

|name|data type|detail|
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed, unique|
|`price`|double|indexed,not null|
|`rating`|double|indexed,not null|
|`description`|string|not null|


- Indexed on name, unique:true
- Indexed on price, 
- Indexed on rating,
- belongs to user
- belongs to cart
- has many likes
- has many comments

### `comments`

|name|data type|detail|
|---|---|---|
|`id`|integer|not null, primary key|

- belongs to user


### `Like`

|name|data type|detail|
|---|---|---|
|`id`|integer|not null, primary key|

- belongs to user
