# Timezones and Django

First and foremost: I hate timezones.

Unfortunately, they are necessary.

Django enables timezone support natively, but some of the ways it works can be a little unintuitive.
The [timezone guide](https://docs.djangoproject.com/en/5.2/topics/i18n/timezones) in the Django docs has a good explanation for a lot of things.

But that can be a little dense, so here's a cheat sheet.

### The Golden Rule:

Never call `.date()` on a datetime object.  
If you wish to convert a datetime to a date object, use `timezone.localdate(value)` instead, as that will take the timezone conversion into account.

### Cheat Sheet

#### I want to convert a `datetime` object into a `date` object.

Use `timezone.localdate(datetime_obj)`.  
Do NOT use `datetime_obj.date()`, as that will ignore the timezone information.

#### I want to work out what tomorrow's date will be.

Use `timezone.localdate() + datetime.timedelta(days=1)`.  
Do NOT use `timezone.now().date() + datetime.timedelta(days=1)`

#### I have a model with a `DateTimeField`, and want to see if that field is in the past or future.

Use `timezone.now()`.

Example:  
```python
from django.utils import timezone

if model.published_datetime < timezone.now():
    # model published in the past
    ...
```

#### I have a model with a `DateField`, and want to see if that field is in the past or future.

Use `timezone.localdate()`.

Example:

```python
from django.utils import timezone
today = timezone.localdate()

if model.published_date < today:
    # model published in the past
    pass
elif model.published_date == today:
    # model published today
    pass
    ...
```

#### I want to compare a model's DateField and DateTimeField

Convert the DateTimeField first before comparing, using `timezone.localdate(value)`.
