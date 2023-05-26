# Schema

### `User`

|name|data type|detail|
|---|---|---|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

- Indexed on username, unique:true
- Indexed on session token, unique:true
- has one cart
- has many likes
- has many comments
- has many carted_games


### `Carted_Game`

|name|data type|detail|
|---|---|---|
|`id`|integer|not null, primary key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|




### `Game`

|name|data type|detail|
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed, unique|
|`price`|double|indexed,not null|
|`rating`|double|indexed,not null|
|`description`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|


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
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

- belongs to user


### `Like`

|name|data type|detail|
|---|---|---|
|`id`|integer|not null, primary key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

- belongs to user
