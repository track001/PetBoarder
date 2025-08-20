# PetBoarder

PetBoarder is a web application concept for managing overnight pet boarding.  
It is designed to support both **owners** (booking stays for their pets) and **staff** (managing rooms, feeding schedules, and check-ins).  
The project focuses on clean entity relationships and extensible design to allow future features like grooming, discounts, and waitlists.

---

## Features

- **Owner Accounts**: registration, authentication, profile management, payment methods, booking history  
- **Pet Profiles**: species, breed, age, vaccine records, dietary needs, medications, temperament notes  
- **Booking System**: availability calendar, multiple pets per booking, pricing, deposits, receipts  
- **Staff Dashboard**: check-in/out, daily feeding/medication tasks, incident logs, photo updates  
- **Messaging & Notifications**: reminders, confirmations, and real-time updates to owners  
- **Admin Tools**: room/kennel management, pricing rules, service add-ons (grooming, daycare), reports  

---

## Data Flow

1. **Owner** creates an account and adds one or more pets.  
2. **Owner** selects dates, room type, and optional services.  
3. **System** validates capacity and pet eligibility (e.g., vaccine status).  
4. **Booking** is created → confirmation + payment recorded.  
5. **Staff** interact with the booking during the stay (check-in, feeding/meds, notes).  
6. **Checkout** finalizes the booking, adds any add-ons, and generates a receipt.  

---

## Entities and Relationships

```plaintext
'user' owns many 'pet'  
'pet' appears in many 'booking' through 'booking_pet'  
'booking' belongs to one 'user' and one 'room'  
'booking' has many 'booking_pet', many 'booking_service', many 'payment', many 'message'  
'booking_pet' has many 'daily_task'  
'room_type' has many 'room'  
'vaccine_record' belongs to 'pet'  
'staff_user' manages many 'booking' and 'daily_task'  
