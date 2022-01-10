# **Database Schema**![Heffelfinger Database Diagram](https://i.ibb.co/WyMmNJJ/Heffelfinger-2.png)

Visual Available [Here]

## `Users`

| column name    | data type  | details               |
| -------------- | ---------- | --------------------- |
| id             | integer    | not null, primary key |
| firstName       | string(50) | not null, unique      |
| lastName       | string(50) | not null, unique      |
| hashedPassword | string     | not null              |
| email          | string     | not null, unique      |
updatedAt|date| not null
createdAt|date| not null

## `SiteRoles`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| role        | string    | not null, unique      |

## `UserRoles`

| column name | data type | details          |
| ----------- | --------- | ---------------- |
| userId      | integer   | not null, unique |
| roleId      | integer   | not null         |

-   userId references `Users` table
-   roleId references `SiteRoles` table

## `Companies`

| column name  | data type | details               |
| ------------ | --------- | --------------------- |
| id           | integer   | not null, primary key |
| name         | string    | not null, unique      |
| description  | string    | not null              |
| tagline      | string    | not null              |
| logo         | strink    |                       |
| location     | string    |                       |
| website      | string    |                       |
| twitterUrl   | string    |                       |
| facebookUrl  | string    |                       |
| instagramUrl | string    |                       |
| linkedinUrl  | string    |                       |
updatedAt|date| not null
createdAt|date| not null

## `CompanyRoles`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| role        | string    | not null, unique      |

-   userId references `Users` table
-   companyRoleId references `CompanyRoles` table
-   companyId references `Companies` table

## `Employees`

| column name   | data type | details  |
| ------------- | --------- | -------- |
| userId        | integer   | not null |
| companyRoleId | integer   | not null |
| companyId     | integer   | not null |


## `Events`

| column name   | data type | details               |
| ------------- | --------- | --------------------- |
| id            | integer   | not null, primary key |
| name          | string    | not null, unique      |
| startDateTime | date      | not null              |
| endDateTime   | date      | not null              |
| meetingLink   | string    | not null              |
| description   | string    |                       |
| capacity      | integer   |                       |
| hostId        | integer   | not null              |
updatedAt|date| not null
createdAt|date| not null

-   hostId references `Companies` table

## `Tags`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
updatedAt|date| not null
createdAt|date| not null

## `EventTags`

| column name | data type | details  |
| ----------- | --------- | -------- |
| eventId     | integer   | not null |
| tagId       | integer   | not null |

-   eventId references `Events` table
-   tagId references `Tags` table

[here]: https://dbdiagram.io/d/61d636673205b45b73d8c2a2