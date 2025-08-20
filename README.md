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
```

---
``` python
from django.db import models
from django.contrib.auth.models import AbstractUser

class User(AbstractUser):
    phone = models.CharField(max_length=15)
    address = models.TextField()

class StaffUser(User):
    role = models.CharField(max_length=50)

class Pet(models.Model):
    owner = models.ForeignKey(User, on_delete=models.CASCADE, related_name="pets")
    name = models.CharField(max_length=50)
    species = models.CharField(max_length=20)
    breed = models.CharField(max_length=50)
    age = models.PositiveIntegerField()
    temperament = models.TextField(blank=True)

class VaccineRecord(models.Model):
    pet = models.ForeignKey(Pet, on_delete=models.CASCADE, related_name="vaccines")
    type = models.CharField(max_length=50)
    expiration_date = models.DateField()

class RoomType(models.Model):
    name = models.CharField(max_length=50)
    capacity = models.IntegerField()

class Room(models.Model):
    room_type = models.ForeignKey(RoomType, on_delete=models.CASCADE)
    label = models.CharField(max_length=20)
    status = models.CharField(max_length=20, default="available")

class Service(models.Model):
    name = models.CharField(max_length=50)
    price = models.DecimalField(max_digits=6, decimal_places=2)

class Booking(models.Model):
    owner = models.ForeignKey(User, on_delete=models.CASCADE)
    room = models.ForeignKey(Room, on_delete=models.SET_NULL, null=True)
    start_date = models.DateField()
    end_date = models.DateField()
    status = models.CharField(max_length=20, default="pending")

class BookingPet(models.Model):
    booking = models.ForeignKey(Booking, on_delete=models.CASCADE)
    pet = models.ForeignKey(Pet, on_delete=models.CASCADE)
    diet = models.TextField(blank=True)
    meds = models.TextField(blank=True)

class Payment(models.Model):
    booking = models.ForeignKey(Booking, on_delete=models.CASCADE)
    amount = models.DecimalField(max_digits=8, decimal_places=2)
    method = models.CharField(max_length=20)
    status = models.CharField(max_length=20, default="unpaid")
```

---

## Technical Approach

- **Backend**: Python, Django, Django REST Framework (for APIs)  
- **Database**: PostgreSQL (structured relational data)  
- **Frontend**: React (for booking calendar, dashboards, and real-time updates)  
- **Auth**: Django built-in authentication with JWT or OAuth2 for APIs  
- **Deployment**: Docker + AWS (ECS or EC2 with RDS for PostgreSQL)  
- **Testing**: Django unit tests, integration tests around booking and payments  
- **CI/CD**: GitHub Actions for linting, testing, and deploying to staging  

---

## Roadmap

- [ ] Implement core booking and pet management  
- [ ] Add staff dashboard with daily task tracking  
- [ ] Integrate payment gateway (Stripe/PayPal)  
- [ ] Add notifications via email/SMS  
- [ ] Extend to grooming/daycare services  
- [ ] Build reporting dashboards for admins  

---

## Why This Project

This design is a way to practice full-stack development with real-world complexity. It combines relational data modeling, REST APIs, and user role management in a way that can grow with new features. It also reflects the kind of systems thinking I want to strengthen as I transition back into a more software-focused role.
