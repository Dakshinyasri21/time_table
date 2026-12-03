# Ex04 Time Table
# Date:03/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
{% load static %}
<!DOCTYPE html>
<html>
<head>
<title>Slot Time Table</title>
<link rel="stylesheet" href="{% static 'style.css' %}">
</head>
<body>
<h4>SLOT TIME TABLE - {{ name }} ({{ reg_no }})</h4>

<table>
  <tr>
    <th class="purple">DAY/TIME</th>
    {% for d in days %}<th>{{ d }}</th>{% endfor %}
  </tr>
  {% for row in rows %}
  <tr>
    <td class="purple">{{ row.time }}</td>
    {% for s in row.slots %}<td>{{ s }}</td>{% endfor %}
  </tr>
  {% endfor %}
</table>

<table class="courses">
  <tr><th class="blue">S.NO</th><th class="blue">Course code</th><th class="blue">Course name</th></tr>
  {% for code, cname in courses %}
  <tr><td>{{ forloop.counter }}.</td><td>{{ code }}</td><td>{{ cname }}</td></tr>
  {% endfor %}
</table>
</body>
</html>
```
# OUTPUT

<img width="1920" height="1080" alt="Screenshot (58)" src="https://github.com/user-attachments/assets/9cc11d89-2002-43f2-8ac1-ce748460ee37" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
