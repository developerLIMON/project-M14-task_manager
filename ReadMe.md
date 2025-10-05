firstly,creating a database named 'task_manager'.

secondly,creating a table named 'users' with the following columns
-id,name,email,created_at.

thirdly,creating another ttable named 'tasks' with the following columns
-id,user_id(foreign key from users(id)),title,description,status,created_at

fourthly,inserting 3 person in the 'users' table('trump,putin,ping').then multiple tasks assigned to each other in table named 'tasks'.One person may have many tasks(1:N relationship).

fifthly,SQL queries implemented:
-----------------------------------

>select all tasks:-
SELECT * FROM tasks;

>update a task status:-
UPDATE tasks SET status = 'completed' WHERE id = 1;

>delete a tasks:-
DELETE FROM tasks WHERE id = 10;

>sorting, limit & pagination:-
SELECT * FROM tasks ORDER BY created_at DESC LIMIT 3;(showing first 3)
SELECT * FROM tasks ORDER BY created_at DESC LIMIT 3,3;(showing next 3)
SELECT * FROM tasks ORDER BY created_at DESC LIMIT 6,3;(showing last 3)


>Aggregator functions (COUNT, MAX):-

-Count tasks per users:-
SELECT users.name, COUNT(tasks.id) AS total_tasks
FROM users
LEFT JOIN tasks ON users.id = tasks.user_id
GROUP BY users.id;

-Show latest task (MAX)
SELECT user_id, MAX(created_at) AS latest_task
FROM tasks
GROUP BY user_id;

>Inner Join:-
SELECT users.name, tasks.title, tasks.status FROM users
INNER JOIN tasks ON users.id = tasks.user_id;

>Left Join:-
SELECT users.name, tasks.title
FROM users
LEFT JOIN tasks ON users.id = tasks.user_id;

>Right Join:-
SELECT users.name, tasks.title
FROM users
RIGHT JOIN tasks ON users.id = tasks.user_id;





