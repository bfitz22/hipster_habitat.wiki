## users
|column name|data type|details|
|:-|:-|:-|
|`id`|integer|not null, primary key|
|`first_name`|string|not null|
|`last_name`|string|not null|
|`email_address`|string|not null, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, unique|
|`timestamps`|datetime|not null|
 * index on `[id, session_token]`

## listings
|column name|data type|details|
|:-|:-|:-|
|`id`|integer|not null, primary key|
|`host_id`|integer|not null|
|`title`|string|not null|
|`description`|textarea|not null|
|`price`|float|not null|
|`location`|string|not null|
|`pets_allowed`|boolean|not null|
|`campfires_allowed`|boolean|not null|
|`is_water`|boolean|not null|
|`is_toilets`|boolean|not null|
|`is_showers`|boolean|not null|
|`is_wifi`|boolean|not null|
|`max_capacity`|integer|not null|
|`timestamps`|datetime|not null|
 * index on `[id, host_id]`

## appointments
|column name|data type|details|
|:-|:-|:-|
|`id`|integer|not null, primary key|
|`guest_id`|integer|not null|
|`listing_id`|integer|not null|
|`check_in`|datetime|not null|
|`check-out`|datetime|not null|
|`cancel_date`|datetime|not null|
|`num_guests`|integer|not null|
|timestamps|datetime|not null|
 * index on `[id, guest_id, listing_id]`

## activities
|column name|data type|details|
|:-|:-|:-|
|`id`|integer|not null, primary key|
|`hiking`|boolean|not null|
|`biking`|boolean|not null|
|`swimming`|boolean|not null|
|`fishing`|boolean|not null|
|`horseback_riding`|boolean|not null|
|`climbing`|boolean|not null|
|`timestamps`|datetime|not null|
 * index on `id`

## listing_activities
|column name|data type|details|
|:-|:-|:-|
|`id`|integer|not null, primary key|
|`listing_id`|integer|not null|
|`activity_id`|integer|not null|
|`img_url`|string|not null|
|`timestamps`|datetime|not null|
 * joins table
 * index on `[id, listing_id, activity_id]`

## listing_photos
|column name|data type|details|
|:-|:-|:-|
|`id`|integer|not null, primary key|
|`listing_id`|integer|not null|
|`img_url`|string|not null|
|`timestamps`|datetime|not null|
 * index on `[id, listing_id]`

## reviews
|column name|data type|details|
|:-|:-|:-|
|`id`|integer|not null, primary key|
|`author_id`|integer|not null|
|`listing_id`|integer|not null|
|`body`|text|not null|
|`recommend_icon_url`|string|not null|
|timestamps|datetime|not null|
 * index on `[id, author_id, listing_id]`