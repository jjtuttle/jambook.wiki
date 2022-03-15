## Diagram

<img src="https://user-images.githubusercontent.com/2349101/158302832-08c4394e-2f80-4255-aa41-bd3a7be15009.png" width="300" height="300">

### Users
| column name    | data type     | details      |
|----------------|---------------|--------------|
| id             | integer       | not null, pk |
| session_token  | string        | not null     |
| fname          | string(50)    | not null     |
| lname          | string(50)    | not null     |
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


