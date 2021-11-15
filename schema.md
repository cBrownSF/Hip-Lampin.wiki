# Postgres Database Schema
### `users`
| **column name**  |**data type**|**details**|
|:-:|:-:|:-:|
| `id`  | integer  |not null, primary key|
| `username` |string   | not null, indexed, unique  |
|`password_digest`   | string  |not null, indexed   |
|`email`| string  | not null, indexed, unique  |
|`session_token`   | string  | not null, indexed, unique   |
| `created_at`  |datetime   |not null   |
|   `updated at`|datetime   |not null   |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

### `listings`
| **column name**   |**data type**   | **details**  |
|:-:|:-:|:-:|
| `id `| integer | primary_key, not null  |
| `host_id` | integer | foreign_key, not null,indexed  |
| `name` | string  | not null  |
| `description` | string  | not null  |
| `cost` | string  | not null  |
| `checkin_time`  |  string | not null  |
| `guests_allowed` | integer | not null  |
| `check_out_time`  | string  |  not null |
| `response_time`   |string   |  not null |
|  `minimum_night`  |integer  | not null  |
| `cancellation_policy`  |string   | not null  |
| `booking_time`  | string    | not null  |
| `is_fishing`  | boolean  |   |
| `is_swimming`  | boolean  |   |
|  `is_hiking ` | boolean  |   |
| `is_paddling`  | boolean  |   |
|`is_wildlife`   | boolean  |   |
| `is_trash`  | boolean  | not null  |
|`is_kitchen`   | boolean  | not null  |
| `is_shower`  | boolean  | not null  |
| `is_wifi`  | boolean  | not null  |
| `is_picnic_table`  | boolean  | not null  |
| `is_toilet` | boolean  | not null  |
| `is_campfire_allowed` | boolean  | not null  |
* host_id refers to the users table
* index on `host_id`
### `reviews`
|**column name**    |**data type**   | **details**  |
|:-:|:-:|:-:|
|`id`   | integer  | not null, primary key  |
|`listing_id`   | integer  | not null, foreign key, indexed  |
| `author_id`  | integer  |  not null, foreign key, indexed |
| `date`  | integer  | not null  |
| `title`  | string  | not null  |
|  `helpful` |integer |   |
|  `recommends` |boolean |  not null |
* listing_id refers to listing table
* author_id refers to users table
* index on `author_id`
* index on `listing_id`
### `bookings`
| **column name**  |**data type**    | **details**  |
|:-:|:-:|:-:|
| `id`   |  integer |  not null, primary_key |
|`guest_id `   |  integer |  not null, foreign_key, indexed |
| `listing_id`  | integer  |  not null, foreign_key, indexed  |
| `check_in`  | datetime  | not null  |
| `check_out`  |  datetime | not null  |
|  `guests` | integer  |not null   |
|  `total_price` | integer  |not null   |
* `listing_id` refers to listing table
* `guest_id` refers to users table
* index on `guest_id`
* index on `listing_id`