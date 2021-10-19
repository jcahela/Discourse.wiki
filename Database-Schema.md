![DB Schema]()

## `Followers`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| followerId     | integer   | not null, unique          |
| followedId     | integer   | not null, unique          |
| createdAt      | datetime  | not null                  |
| updatedAt      | datetime  | not null                  |

`followerId` references `Users.id`
`followedId` references `Users.id`