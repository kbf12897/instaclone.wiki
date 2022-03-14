![Screen Shot 2022-03-14 at 5 17 35 PM](https://user-images.githubusercontent.com/91348857/158263410-8096342a-0fcb-4153-9bcc-61cdbc188222.png)

<br />

# Users
| column name    | data type     | details          |
|----------------|---------------|------------------|
| id             | integer       | not null, pk     |
| username       | string(50)    | not null, unique |
| email          | string(255)   | not null, unique |
| profile_img    | string(255)   |                  |
| hashedPassword | binary string | not null         |

<br />

# Comments
| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   | not null, pk           |
| userId      | integer   | not null, fk(User)     |
| postId      | integer   | not null, fk(Post)     |
| commentBody | text      | not null               |
| createdAt   | datetime  | not null               |
| updatedAt   | datetime  | not null               |

<br />

# Posts
| column name | data type   | details                |
|-------------|-------------|------------------------|
| id          | integer     | not null, pk           |
| userId      | integer     | not null, fk(User)     |
| img_url     | string      | not null               |
| caption     | string(255) | not null               |
| createdAt   | datetime    | not null               |
| updatedAt   | datetime    | not null               |

<br />

# Likes
| column name  | data type   | details            |
|--------------|-------------|--------------------|
| id           | integer     | not null, pk       |
| userId       | integer     | not null, fk(User) |
| postId       | integer     | not null, fk(Post) |

<br />

# Follows
| column name  | data type   | details            |
|--------------|-------------|--------------------|
| id           | integer     | not null, pk       |
| follower_id  | integer     | not null, fk(User) |
| following_id | integer     | not null, fk(User) |


