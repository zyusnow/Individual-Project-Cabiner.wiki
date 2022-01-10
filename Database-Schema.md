
[Data Schemas Link](https://drawsql.app/appacademy-10/diagrams/designing-a-db)


![Database Schema Visual](https://imgur.com/V7tKkms.png)

### `users`

| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| username      | varchar   | not null, unique          |
| email         | varchar   | not null, unique          |
| hashedPassword      | varchar   | not null            |
| createdAt    | timestamp | not null                  |
| updatedAt    | timestamp | not null                  |

### `spots`
| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| userId        | int       | not null, foreign key     |
| address       | varchar   | not null                  |  
| city          | varchar   | not null                  |   
| state         | varchar   | not null                  | 
| country       | varchar   | not null                  |        
| lat           | decimal   | not null                  |
| ing           | decimal   | not null                  |
| name          | varchar   | not null                  |  
| price         | decimal   | not null                  |   
| createdAt     | timestamp | not null                  |
| updatedAt     | timestamp | not null                  |
* `userId` references `Users` table

### `bookings`
| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| userId        | int       | not null, foreign key     |
| spotId        | int       | not null, foreign key     |
| startDate     | datetime  | not null                  |
| endDate       | datetime  | not null                  |
| createdAt     | timestamp | not null                  |
| updatedAt     | timestamp | not null                  |
* `userId` references `users` table
* `spotId` references `spots` table

### `images`
| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| spotId        | int       | not null, foreign key     |
| url           | varchar   | not null                  |
| createdAt     | timestamp | not null                  |
| updatedAt     | timestamp | not null                  |
* `spotId` references `spots` table

### `reviews`
| column name   | data type | details                   |
| ---           | ---       | ---                       |
| id            | int       | not null, pk, increment   |
| userId        | int       | not null, foreign key     |
| spotId        | int       | not null, foreign key     |
| review        | varchar   | not null                  |
| createdAt     | timestamp | not null                  |
| updatedAt     | timestamp | not null                  |
* `userId` references `users` table
* `spotId` references `spots` table
