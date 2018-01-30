
## `users`
column name | data type | details
--- | --- | ---
id | integer | not null, primary key
username | string | not null, indexed, unique
image_url | string| 
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

## `photos`
column name | data type | details
--- | --- | ---
id | integer | not null, primary key
img_url | string | not null
title | string | optional
description | text | optional
owner_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

## `albums`
column name | data type | details
--- | --- | ---
id | integer | not null, primary key
title | string | optional
owner_id | integer | not null, indexed, foreign key
created_at | datetime | not null
updated_at | datetime | not null

## `album_photos`
column name | data type | details
--- | --- | ---
id | integer | not null, primary key
photo_id | integer | not null, foreign key
album_id | integer | not null, foreign key
created_at | datetime | not null
updated_at | datetime | not null

## `comments`
column name | data type | details 
--- | --- | ---
id | integer | not null, primary key
photo_id | integer | not null, foreign key, indexed
created_at | datatime | not null
updated_at | datetime | not null
body | text | not null
author_id | integer | not null, foreign key, indexed

## `tags`
column name | data type | details 
--- | --- | ---
id | integer | not null, primary  KEY
body | string | not null
photo_id | integer | not null, foreign key, indexed


