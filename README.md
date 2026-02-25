CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT,
    password TEXT
);

CREATE TABLE courses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    description TEXT
);

INSERT INTO courses (name, description) VALUES
('Web Development','HTML, CSS, JavaScript, React'),
('Python Programming','Python basics to advanced'),
('Data Science','Machine Learning and Data Analysis'),
('Cyber Security','Network security and ethical hacking');
