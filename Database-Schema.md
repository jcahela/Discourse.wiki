![DB Schema](https://cdn.discordapp.com/attachments/886336420552269847/900105686170607636/unknown.png)

## `Users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |
| profilePicture | string    |                           |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

## `servers`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| ownerId        | integer   | not null                  |
| name           | string    | not null                  |
| serverPicture  | string    |                           |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

`ownerId` references `Users.id`

## `channels`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| serverId       | integer   | not null                  |
| name           | string    | not null                  |
| topic          | string    |                           |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

`serverId` references `servers.id`

## `messages`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| content        | string    | not null                  |
| userId         | integer   | not null                  |
| channelId      | integer   |                           |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

`userId` references `users.id`

`channelId` references `channels.id`