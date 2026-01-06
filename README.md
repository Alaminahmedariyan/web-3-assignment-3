Vehicle Rental Management System📝 OverviewThis project demonstrates the database design and SQL operations for a simplified Vehicle Rental Management System. The system efficiently manages users, vehicle inventory, and the booking process while ensuring data integrity through relational constraints.The project covers:ERD Design: Correct entity relationships (1:1, 1:M, M:1).Key Usage: Proper implementation of Primary Keys (PK) and Foreign Keys (FK).SQL Operations: Complex queries using JOIN, EXISTS, WHERE, GROUP BY, and HAVING.Business Logic: Handling real-world scenarios like unique accounts and vehicle availability.🏗️ Part 1: ERD DesignThe system is built on three main tables with clear logical connections:📊 Tables & StructureUsers: Stores roles (Admin/Customer), name, unique email, password, and phone.Vehicles: Manages name, type, model, unique registration number, and status.Bookings: Links users to vehicles and tracks rental dates, status, and total cost.🔗 RelationshipsOne-to-Many: User $\rightarrow$ Bookings (A user can make multiple bookings).Many-to-One: Bookings $\rightarrow$ Vehicle (Multiple bookings can point to one vehicle).Logical Connection: Each booking record connects exactly one user and one vehicle.📍 ERD Public Link: https://drawsql.app/teams/anwarul-karim/diagrams/vehicle-rental-management-system💻 Part 2: SQL QueriesBelow are the SQL implementations based on the designed schema:Query 1 — INNER JOINRetrieve booking information along with customer and vehicle names.SQLSELECT 
    b.id AS booking_id, 
    u.name AS customer_name, 
    v.name AS vehicle_name, 
    b.start_date, 
    b.end_date, 
    b.booking_status
FROM Bookings b
JOIN Users u ON b.user_id = u.user_id
JOIN Vehicles v ON b.vehicle_id = v.vehicle_id;
Query 2 — NOT EXISTSFind all vehicles that have never been booked.SQLSELECT * FROM Vehicles v
WHERE NOT EXISTS (
    SELECT 1 FROM Bookings b 
    WHERE b.vehicle_id = v.vehicle_id
);
Query 3 — WHERE FilterRetrieve all available vehicles of a specific type (e.g., Car).SQLSELECT * FROM Vehicles 
WHERE availability_status = 'available' 
  AND type = 'car';
Query 4 — GROUP BY + HAVINGShow vehicles with more than 2 total bookings.SQLSELECT 
    v.name AS vehicle_name, 
    COUNT(b.id) AS total_bookings
FROM Bookings b
JOIN Vehicles v ON b.vehicle_id = v.vehicle_id
GROUP BY v.name
HAVING COUNT(b.id) > 2;
🎥 Part 3: Theory & Viva (Submissions)TopicVideo Link1. Foreign Key ImportanceClick to Watch Video2. WHERE vs HAVING ClauseClick to Watch Video3. Primary Key CharacteristicsClick to Watch Video4. INNER JOIN vs LEFT JOINClick to Watch Video📤 Final Submission LinksGitHub Repository: https://github.com/m-anwarulkarim/P-A-3Live ERD: DrawSQL Link