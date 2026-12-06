# MatchMaker: dating app prototype (PHP + MySQL)

A swipe-style dating app prototype built for the **Database Management System 2** course. It shows one profile at a time, and the user likes or dislikes it. Each reaction is saved in a MySQL database, and profiles the user has already reacted to are not shown again.

## Features

- Shows one profile card at a time: photo, name, age, distance and bio
- **Like** and **Dislike** buttons save the reaction to the database without a full form submit (AJAX request to `reaction.php`)
- Profiles already liked or disliked are filtered out with a SQL subquery
- **Reset** button clears all reactions and reloads the sample users
- Uses prepared statements (PDO) for user input
- Bootstrap 5 styling

## Tech stack

PHP (PDO) · MySQL / MariaDB · Bootstrap 5 · vanilla JavaScript · XAMPP for local hosting

## Database

The app expects a database called `mytestdb` with three tables:

| Table | Columns used |
|---|---|
| `users` | `id`, `name`, `age`, `photo`, `distance_km`, `bio` |
| `likes` | `liker_id`, `liked_id`, `liked_at` |
| `dislikes` | `disliker_id`, `disliked_id`, `disliked_at` |

A starting schema:

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  age INT,
  photo VARCHAR(255),
  distance_km DECIMAL(5,1),
  bio VARCHAR(255)
);

CREATE TABLE likes (
  liker_id INT NOT NULL,
  liked_id INT NOT NULL,
  liked_at DATETIME,
  FOREIGN KEY (liker_id) REFERENCES users(id),
  FOREIGN KEY (liked_id) REFERENCES users(id)
);

CREATE TABLE dislikes (
  disliker_id INT NOT NULL,
  disliked_id INT NOT NULL,
  disliked_at DATETIME,
  FOREIGN KEY (disliker_id) REFERENCES users(id),
  FOREIGN KEY (disliked_id) REFERENCES users(id)
);
```

## How to run (XAMPP)

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL**.
2. Copy this folder into `xampp/htdocs/`.
3. In phpMyAdmin, create the `mytestdb` database and run the schema above.
4. Check the connection settings in `db.php`. It uses `127.0.0.1`, port `3307` and user `root`; change the port to `3306` if that is what your MySQL uses.
5. Open `http://localhost/dating_app/reset.php` once to load the 8 sample users, then open `http://localhost/dating_app/`.

## Files

| File | What it does |
|---|---|
| `index.php` | Main page: picks the next profile and shows the like/dislike card |
| `reaction.php` | Saves a like or dislike |
| `reset.php` | Clears reactions and reloads the sample users |
| `db.php` | Database connection |
| `header.php`, `footer.php`, `style.css` | Layout and styling |
| `debug.php`, `info.php`, `test.php` | Development helpers (table columns, `phpinfo()`) |

## Limitations

This is a course prototype, not a production app:

- There is no sign-up or login. The logged-in user is simulated in `index.php` with a fixed user ID, which must match a real row in `users` (after running `reset.php`, IDs start at 1).
- Profile photos are expected in an `img/` folder, which is not included in the repo.
- Profile text is printed without HTML escaping, and the helper pages (`debug.php`, `info.php`, `test.php`) should be removed before any public deployment.
- There is no matching step yet (two users liking each other).
