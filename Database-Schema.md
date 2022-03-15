## Diagram
<img src="https://user-images.githubusercontent.com/2349101/158465703-a5b035fb-a255-445c-8fc0-2f40bb0a7b38.png" width="700" height="600">


### Users
| column name    | data type     | details      |
|----------------|---------------|--------------|
| id             | integer       | not null, pk |
| username       | string(40)    | not null     |
| email          | string(255)   | not null     |
| hashedPassword | binary string | not null     |
| createdAt      | datetime      | not null     |
| updatedAt      | datetime      | not null     |

### Posts
| column name | data type   | details      |
|-------------|-------------|--------------|
| id          | integer     | not null, pk |
| userId      | int         | not null, fk |
| body        | string(255) | not null     |
| createdAt   | datetime    | not null     |
| updatedAt   | datetime    | not null     |

### Comments
| column name | data type   | details      |
|-------------|-------------|--------------|
| id          | integer     | not null, pk |
| userId      | int         | not null, fk |
| postId      | int         | not null     |
| comment     | string(255) | not null     |
| createdAt   | datetime    | not null     |
| updatedAt   | datetime    | not null     |

### Likes
| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| userId      | int       | not null, fk |
| postId      | int       | not null     |
| likeCount   | int       | not null     |
| createdAt   | datetime  | not null     |
| updatedAt   | datetime  | not null     |


