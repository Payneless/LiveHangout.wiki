# Database Schema

# `users`
| column name | data type | details |
| ------------|-----------|---------|
| id          | integer   | not null, primary key |
| discordHandle | string  | not null, unique |
|fName         | string  | not null
|profilePhoto | string | |
| hashedPassword | string | not null |
| email | string | not null, unique |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

# Database Schema

# `hangouts`
| column name | data type | details |
| ------------|-----------|---------|
| id          | integer   | not null, primary key |
| host      | integer   | not null, foreign key |
| title    | string    | not null|
| link | string | not null |
| image | string | |
| description | string | not null |
| open | boolean | not null default value = false |
| category | string | not null |
| startDate | date | not null |
| endDate | date | not null | 
| startTime | time | not null |
| endTime | time | noty null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `host` references `users` table

# `RSVP`
| column name | data type | details |
| ------------|-----------|---------|
| id          | integer   | not null, primary key |
| userId | integer  | not null, foreign key |
|hangoutId  | integer  | not null, foreign key|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `hangoutId` references `hangouts` table
* `userId` references `users` table

# `Bookmarks`
| column name | data type | details |
| ------------|-----------|---------|
| id          | integer   | not null, primary key |
| userId | integer  | not null, foreign key |
|hangoutId  | integer  | not null, foreign key|
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `hangoutId` references `hangouts` table
* `userId` references `users` table
