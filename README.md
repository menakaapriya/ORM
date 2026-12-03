# Ex02 Django ORM Web Application
## Date: 03-12-2026

## AIM
To develop a Django application to store and retrieve Swiggy food delivery data using Object Relational Mapping (ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create records for 4 Swiggy entries.

## PROGRAM
### admin.py
```python
from django.contrib import admin
from .models import Swiggy, SwiggyAdmin

admin.site.register(Swiggy, SwiggyAdmin)
```

### models.py
```python
from django.db import models
from django.contrib import admin

class Swiggy(models.Model):
    sid = models.IntegerField()
    sname = models.CharField(max_length=100)
    price = models.IntegerField()
    restaurant = models.CharField(max_length=100)
    rating = models.FloatField()
    delivery_time = models.CharField(max_length=50)

class SwiggyAdmin(admin.ModelAdmin):
    list_display = ('sid', 'sname', 'price', 'restaurant', 'rating', 'delivery_time')
```

## OUTPUT

![Swiggy records in Django admin](Screenshot%202026-12-01%20171331.png)
![Successfully added Swiggy record](Screenshot%202026-12-01%20171300.png)

## RESULT
The Django application successfully stores and displays Swiggy delivery records using ORM.