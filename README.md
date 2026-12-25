# eventhive-database-design

EventHive is a database project for an event management system. It is designed to manage users, events, and event bookings efficiently using PostgreSQL.

The system allows organizers to create and manage events, while users can book tickets for available events. It also keeps track of booking information, ticket quantities, booking status, and total prices.

## Database Tables

The database consists of three main tables:

### 1. Users

Stores information about all registered users.

- `id` – Primary key.
- `name` – User's full name.
- `email` – Unique email address.
- `password` – Hashed password.
- `role` – User role (`attendee` or `organizer`).
- `created_at` – Account creation timestamp.
- `updated_at` – Last update timestamp.

### 2. Events

Stores information about events created by organizers.

- `id` – Primary key.
- `title` – Event title.
- `description` – Event description.
- `category` – Event category.
- `date` – Event date and time.
- `location` – Event location.
- `total_seats` – Total available seats.
- `available_seats` – Remaining seats.
- `price` – Price per ticket.
- `organizer_id` – Foreign key referencing `users.id`.
- `created_at` – Event creation timestamp.
- `updated_at` – Last update timestamp.

### 3. Bookings

Stores ticket booking information for events.

- `id` – Primary key.
- `event_id` – Foreign key referencing `events.id`.
- `attendee_id` – Foreign key referencing `users.id`.
- `tickets_booked` – Number of tickets booked.
- `total_price` – Total booking amount.
- `status` – Booking status (`confirmed` or `cancelled`).
- `created_at` – Booking creation timestamp.
- `updated_at` – Last update timestamp.

## Table Relationships

The database uses the following relationships:

- **Users → Events (One-to-Many):** One organizer can create multiple events, but each event belongs to one organizer. The relationship is maintained through `events.organizer_id`, which references `users.id`.

- **Users → Bookings (One-to-Many):** One user can make multiple bookings, but each booking belongs to one user. The relationship is maintained through `bookings.attendee_id`, which references `users.id`.

- **Events → Bookings (One-to-Many):** One event can have multiple bookings, but each booking belongs to one event. The relationship is maintained through `bookings.event_id`, which references `events.id`.

### Relationship Summary

| Parent Table | Child Table | Relationship | Foreign Key |
|---|---|---|---|
| `users` | `events` | One-to-Many | `organizer_id` |
| `users` | `bookings` | One-to-Many | `attendee_id` |
| `events` | `bookings` | One-to-Many | `event_id` |

The `bookings` table connects users and events, creating a many-to-many relationship between users and events through bookings.

## Entity Relationship Diagram (ERD)

**View ERD:** [EventHive Database ERD](https://drive.google.com/file/d/1VGmfSF1PnX7Iv7SZQKF6t_18sStsLdqh/view?usp=sharing)

## SQL Queries

The `queries.sql` file contains the required PostgreSQL queries for:

1. Retrieving booking history with attendee and event information.
2. Finding events that have never received any bookings.
3. Finding available technology events after a specified date.
4. Calculating confirmed bookings, tickets sold, and revenue for events with more than two confirmed bookings.

## Technologies Used

- PostgreSQL

## Project Structure

```text
eventhive-database-design/
├── README.md
└── queries.sql
```

---

**Project:** eventhive-database-design
**Database:** PostgreSQL