## Diagram

<img width="802" alt="Screen Shot 2022-03-26 at 7 35 25 PM" src="https://user-images.githubusercontent.com/2349101/160264213-4fdd5c5f-c32e-4550-aec2-0e22f619b519.png" width="700" height="600">


### Users
| column name    | data type     | details      |
|----------------|---------------|--------------|
| id             | integer       | not null, pk |
| username       | string(40)    | not null     |
| email          | string(255)   | not null     |
| fName          | string(50)    | not null     |
| lName          | string(50)    | not null     |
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


