# Kata 64 – Pub Reservations (PHP)

Small PHP kata: model a pub with tables and let a client try to reserve one that fits their party size.

## Files

- `index.php` – quick script to set up tables, a client, and attempt reservations.
- `Classes/Table.php` – table entity (id, chairs, reservation state).
- `Classes/Client.php` – client with name and party size; asks the pub for a table.
- `Classes/Pub.php` – holds tables and picks the first free table with enough chairs.

## How to run

From the project folder (in the terminal):
php index.php

Adjust the table list or client size in `index.php` to see different outcomes.

## Exercise goals

- Practice basic OOP in PHP (classes, properties, methods).
- Use simple reservation logic (first free table with enough chairs).
- Keep logic separated from the entry script.
