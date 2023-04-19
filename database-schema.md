# Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
|`id`             | bigint    | not null, primary key     |
|`username`       | string    | not null, indexed, unique |
|`email`          | string    | not null, indexed, unique |
|`password_digest`| string    | not null                  |
|`session_token`  | string    | not null, indexed, unique |
|`created_at`     | datetime  | not null                  |
* `has_many listings`
* `has_many bookings`

## `listings`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
|`id`| bigint | not null, primary key
|`street address`|string| not null, indexed, unique
|`city`|string| not null
|`host_id`| integer | not null

* `host_id` references user

## `bookings`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
|`id`| bigint | not null, primary key |
|`date`| datetime | not null
|`listing_id`| integer | not null
|`booker_id`| integer | not null

* `listing_id` references listing
* `booker_id` references user


