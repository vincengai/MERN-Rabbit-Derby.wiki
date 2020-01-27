Welcome to the MERN-Rabbit-Derby wiki!

Welcome to the FullStack-Project- wiki!
# Highscore #

| Column Name     | Data Type   | Details  |
| --------------- |:-----------:| :-----:|
| `user`          |integer      | null:false primary key|
| `username` 	  | string	| null: false |
| `score`	  | integer	| null: false |
| `date`          | datetime    | null: false |
| `created_at`	  | datetime	| null: false |
| `updated_at`	  | datetime	| null: false |

# Map #

| Column Name     | Data Type   | Details   |
| --------------- |:-----------:| :--------:|
| `user`          | integer     | null:false, primary key|
| `tiles` 	  | integer	| null: false, indexed|
| `date`	  | date	| null: false |
| `created_at`	  | datetime	| null: false |
| `updated_at`	  | datetime	| null: false |

# User #
| Column Name     | Data Type   | Details   |
| --------------- |:-----------:| :--------:|
| `username`      | string      | null:false|
| `password`      | string	| null: false|
| `date`          | datetime    | null: false|
| `wallet_address`| string      | null: false |
| `created_at`	  | datetime	| null: false |
| `updated_at`	  | datetime	| null: false |

# Usermap #
| Column Name     | Data Type   | Details   |
| --------------- |:-----------:| :--------:|
| `user`          | integer     | null:false  |
| `tiles`	  | string	| null: false |