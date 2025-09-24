# BookMyShow Database Assignment

This repository contains the database schema and SQL queries for a movie ticketing platform, modeled after BookMyShow. The database is designed to handle movie, theatre, screen, and show information, with tables normalized to 3NF and BCNF standards.

## Database Schema and Normalization

The database is composed of four main tables: Movies, Theatres, Screens, and Shows. The schema is designed to prevent data redundancy and ensure data integrity.

- 1NF (First Normal Form): All tables have a primary key, and each column contains atomic (single) values.
- 2NF (Second Normal Form): All non-key attributes in each table are fully dependent on the primary key.
- 3NF & BCNF (Third Normal Form & Boyce-Codd Normal Form): No transitive dependencies exist. All attributes are directly dependent on their respective primary keys.

## P1: SQL Table Creation and Sample Data

The following SQL queries are used to create the tables and populate them with sample data. They are compatible with MySQL.
- Create the Movie table
    ```
    CREATE TABLE Movies (
        movie_id INT PRIMARY KEY AUTO_INCREMENT,
        title VARCHAR(255) NOT NULL,
        language VARCHAR(50) NOT NULL,
        censor_rating VARCHAR(10),
        dimension VARCHAR(10)
    );
    ```

- Insert sample data into Movies
    ```
    INSERT INTO Movies (title, language, censor_rating, dimension) VALUES
    ('Dasara', 'Telugu', 'UA', '2D'),
    ('Kisi Ka Bhai Kisi Ki Jaan', 'Hindi', 'UA', '2D'),
    ('Tu Jhoothi Main Makkaar', 'Hindi', 'UA', '2D'),
    ('Avatar: The Way of Water', 'English', 'UA', '3D');
    ```

- Create the Theatre table
    ```
    CREATE TABLE Theatres (
        theatre_id INT PRIMARY KEY AUTO_INCREMENT,
        name VARCHAR(255) NOT NULL,
        city VARCHAR(100) NOT NULL,
        location VARCHAR(255)
    );
    ```

- Insert sample data into Theatres
    ```
    INSERT INTO Theatres (name, city, location) VALUES
    ('PVR: Nexus (Forum)', 'Bengaluru', 'Koramangala'),
    ('PVR: Orion Mall', 'Bengaluru', 'Rajajinagar');
    ```
- Create the Screen table
    ```    
    CREATE TABLE Screens (
            screen_id INT PRIMARY KEY AUTO_INCREMENT,
            theatre_id INT,
            screen_number INT NOT NULL,
            seating_capacity INT,
            FOREIGN KEY (theatre_id) REFERENCES Theatres(theatre_id)
        );
    ```
- Insert sample data into Screens
    ```
    INSERT INTO Screens (theatre_id, screen_number, seating_capacity) VALUES
    (1, 1, 200),
    (1, 2, 150),
    (2, 1, 180);
    ```

- Create the Show table
    ```
    CREATE TABLE Shows (
        show_id INT PRIMARY KEY AUTO_INCREMENT,
        movie_id INT,
        screen_id INT,
        show_date DATE NOT NULL,
        show_time TIME NOT NULL,
        show_type VARCHAR(100),
        ticket_price DECIMAL(10, 2),
        FOREIGN KEY (movie_id) REFERENCES Movies(movie_id),
        FOREIGN KEY (screen_id) REFERENCES Screens(screen_id)
    );
    ```
- Insert sample data into Shows
    ```
    INSERT INTO Shows (movie_id, screen_id, show_date, show_time, show_type, ticket_price) VALUES
    (1, 1, '2023-04-25', '12:15:00', '4K Dolby 7.1', 250.00),
    (2, 1, '2023-04-25', '13:00:00', '4K ATMOS', 250.00),
    (2, 1, '2023-04-25', '16:10:00', '4K ATMOS', 250.00),
    (2, 2, '2023-04-25', '18:20:00', '4K Dolby 7.1', 250.00),
    (3, 2, '2023-04-25', '19:20:00', '4K Dolby 7.1', 250.00),
    (3, 2, '2023-04-25', '22:30:00', '4K ATMOS', 250.00),
    (4, 1, '2023-04-25', '13:20:00', 'IMAX Playhouse', 350.00),
    (1, 1, '2023-04-26', '12:30:00', '4K Dolby 7.1', 250.00);
    ```
## P2: SQL Query

The following SQL query lists all shows for a given date at a specified theatre. It joins the Shows, Movies, Screens, and Theatres tables to retrieve the necessary information.

    ```
    SELECT
        m.title,
        m.language,
        m.dimension,
        s.show_time,
        s.show_type
    FROM
        Shows AS s
    JOIN
        Screens AS sc ON s.screen_id = sc.screen_id
    JOIN
        Theatres AS t ON sc.theatre_id = t.theatre_id
    JOIN
        Movies AS m ON s.movie_id = m.movie_id
    WHERE
        t.name = 'PVR: Nexus (Forum)'
        AND s.show_date = '2023-04-25'
    ORDER BY
        m.title, s.show_time;
    ```
