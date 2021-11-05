![](https://user-images.githubusercontent.com/74742629/140444328-a4d2ad97-2907-4c01-a2a0-afcc5e1ed9c9.png)
## Main Features

### Users
| column            | data type    | details               |
|-------------------|--------------|-----------------------|
| id                | integer      | not null, primary key |
| username          | varchar(50)  | not null, unique      |
| email             | varchar(255) | not null, unique      |
| hashedPassword    | varchar      | not null              |
| createdAt         | timestamp    | not null              |
| updatedAt         | timestamp    | not null              |


### Products
| column           | data type    | details               |
|------------------|--------------|-----------------------|
| id               | integer      | not null, primary key |
| name             | varchar      | not null              |
| image            | varchar      | not null              |
| category         | varchar      | not null              |
| price            | integer      | not null              |
| countInStock     | integer      | not null              |
| numReviews       | integer      | not null              |
| description      | text         | not null              |
| createdAt        | timestamp    | not null              |
| updatedAt        | timestamp    | not null              |

### Review
| column         | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| userId         | integer      | not null              |
| productId      | integer      | not null              |
| review         | varchar      | not null              |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |

### Rating
| column         | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| userId         | integer      | not null              |
| productId      | integer      | not null              |
| rating         | integer      | not null              |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |

### Cart
| column       | data type    | details               |
|--------------|--------------|-----------------------|
| id           | integer      | not null, primary key |
| userId       | integer      | not null              |
| createdAt    | timestamp    | not null              |
| updatedAt    | timestamp    | not null              |


### CartAndProducts
| column         | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| cartId         | integer      | not null              |
| productId      | integer      | not null              |
| quantity       | integer      | not null              |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |

