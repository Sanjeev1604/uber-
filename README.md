# 🚖 Ride-Sharing SQL Project (Uber-Style Database)

##  Overview

This project simulates a ride-sharing platform (similar to Uber/Ola) using SQL. It includes a complete database schema along with analytical queries to extract business insights such as revenue, trip statistics, driver performance, and location-based trends.

---

##  Database Schema

The project consists of the following tables:

* **users** – Stores general user information (riders & drivers)
* **drivers** – Driver-specific details
* **riders** – Rider-specific details
* **locations** – Pickup and drop-off locations
* **trips** – Trip-level data
* **payments** – Payment transactions
* **reviews** – Ratings and feedback
* **cancellations** – Trip cancellation details

---

##  Table Structure

### Users

* Basic user details (name, email, phone, city)
* `is_driver` flag to distinguish drivers from riders

### Drivers

* Linked with users table
* Vehicle info, rating, and activity status

### Riders

* Linked with users table
* Tracks rating and total trips

### Trips

* Core transactional table
* Includes pickup/drop locations, fare, duration, and status

### Payments

* Stores payment details for each trip

### Reviews

* Feedback system between users

### Cancellations

* Stores cancellation reasons and timestamps

---

## 📊 Key Business Queries & Insights

### 1. Total Completed Rides

```sql
SELECT COUNT(*) 
FROM trips 
WHERE status = 'completed';
```

### 2. Total Revenue Generated

```sql
SELECT ROUND(SUM(amount), 2) AS revenue 
FROM payments;
```

### 3. Average Fare per Trip

```sql
SELECT ROUND(AVG(amount), 2) AS average_fare 
FROM payments;
```

### 4. Total Distance Traveled

```sql
SELECT ROUND(SUM(distance_km), 2) AS total_distance 
FROM trips;
```

### 5. Total Users & Drivers

```sql
SELECT COUNT(*) FROM users;

SELECT COUNT(*) 
FROM users 
WHERE is_driver = 1;
```

### 6. Top 10 Pickup Locations

```sql
SELECT pickup_location_id,
       COUNT(*) AS total_pickups,
       zone_name,
       city
FROM trips t
JOIN locations l 
  ON t.pickup_location_id = l.location_id
GROUP BY pickup_location_id, zone_name, city
ORDER BY total_pickups DESC
LIMIT 10;
```

### 7. Top 10 Drop-off Locations

```sql
SELECT dropoff_location_id,
       COUNT(*) AS total_dropoffs,
       zone_name,
       city
FROM trips t
JOIN locations l 
  ON t.dropoff_location_id = l.location_id
GROUP BY dropoff_location_id, zone_name, city
ORDER BY total_dropoffs DESC
LIMIT 10;
```

### 8. Most Profitable Routes (Pickup → Drop)

```sql
SELECT 
    lp.zone_name AS pickup_zone,
    ld.zone_name AS dropoff_zone,
    COUNT(t.trip_id) AS total_trips,
    ROUND(SUM(p.amount), 2) AS total_revenue
FROM trips t
JOIN payments p 
    ON t.trip_id = p.trip_id
JOIN locations lp 
    ON t.pickup_location_id = lp.location_id
JOIN locations ld 
    ON t.dropoff_location_id = ld.location_id
WHERE t.status = 'completed'
  AND p.status = 'Success'
GROUP BY lp.zone_name, ld.zone_name
ORDER BY total_revenue DESC
LIMIT 1;
```

### 9. Highest Revenue Generating Areas

```sql
SELECT 
    t.pickup_location_id,
    l.zone_name,
    ROUND(SUM(p.amount), 2) AS total_revenue
FROM payments p
JOIN trips t 
  ON p.trip_id = t.trip_id
JOIN locations l 
  ON l.location_id = t.pickup_location_id
GROUP BY t.pickup_location_id, l.zone_name
ORDER BY total_revenue DESC
LIMIT 5;
```

### 10. Top Drivers by Earnings

```sql
SELECT 
    t.driver_id,
    u.name,
    ROUND(SUM(t.total_fare), 2) AS total_earnings
FROM trips t
JOIN drivers d 
  ON t.driver_id = d.driver_id
JOIN users u 
  ON d.user_id = u.user_id
GROUP BY t.driver_id, u.name
ORDER BY total_earnings DESC
LIMIT 5;
```

### 11. Driver Utilization (Total Ride Time)

```sql
SELECT 
    driver_id,
    SUM(duration_mins) AS total_minutes
FROM trips
GROUP BY driver_id;
```

### 12. Top Rated Drivers

```sql
SELECT 
    t.driver_id,
    ROUND(AVG(r.rating), 2) AS avg_rating
FROM reviews r
JOIN trips t 
  ON r.trip_id = t.trip_id
GROUP BY t.driver_id
ORDER BY avg_rating DESC
LIMIT 5;
```

### 13. Busiest Locations

```sql
SELECT 
    t.pickup_location_id,
    l.zone_name,
    COUNT(*) AS total_trips
FROM trips t
JOIN locations l 
  ON t.pickup_location_id = l.location_id
GROUP BY t.pickup_location_id, l.zone_name
ORDER BY total_trips DESC
LIMIT 5;
```

### 14. Daily Revenue (Running Trend)

```sql
SELECT 
    DATE(paid_at) AS date,
    ROUND(SUM(amount), 2) AS daily_revenue
FROM payments
GROUP BY DATE(paid_at)
ORDER BY date;
```

### 15. Daily Ride Count

```sql
SELECT 
    DATE(requested_at) AS date,
    COUNT(*) AS total_rides
FROM trips
GROUP BY DATE(requested_at)
ORDER BY date;
```

