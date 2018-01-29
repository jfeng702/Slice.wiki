
## `users`
column name | data type | details
--- | --- | ---
id | integer | not null, primary key
username | string | not null, indexed
image_url | string| not null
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