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
|   |   |   |
|:-:|:-:|:-:|
| Check-in time  |  string | not null  |
| Check out time  | string  |  not null |
| Response time   |string   |  not null |
|  Minimum nights  |integer  | not null  |
| Cancellation policy  |string   | not null  |
| Booking time  | string    | not null  |
| is_fishing  | boolean  |   |
| is_swimming  | boolean  |   |
|  is_hiking  | boolean  |   |
| is_paddling  | boolean  |   |
|is_wildlife   | boolean  |   |
| is_trash  | boolean  | not null  |
|is_kitchen   | boolean  | not null  |
| is_shower  | boolean  | not null  |
| is_wifi  | boolean  | not null  |
| is_picnic_table  | boolean  | not null  |
| is_toilet | boolean  | not null  |
| is_campfire_allowed | boolean  | not null  |
| guests_allowed | integer | not null  |
| type_of_lodging | string  | not null  |

