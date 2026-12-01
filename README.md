# Ex02 Time Table
## Date:1/12/2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<html>
    <head>
        <title>Time Table</title>
    </head>
    <body align="center">
        <img src="logo.png" width="1000" height="200">
<table align="center" border="4" cellspacing="5" cellpadding="5">
<caption><B>SLOT TIME TABLE - SHAFI AHMED M S (25014933)</B></caption>
  <tr bgcolor="light green">
    <th>Day/Time</th>
    <th>Monday</th>
    <th>Tuesday</th>
    <th>Wednesday</th>
    <th>Thursday</th>
    <th>Friday</th>
    <th>Saturday</th>
  </tr>
  <tr>
    <th bgcolor="light green">8-10</th>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">FWAD</td>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">Python</td>
    <td bgcolor="sky blue">Python</td>
    <td bgcolor="sky blue">Free</td>
  </tr>
  <tr>
    <th bgcolor="light green">10-12</th>
    <td bgcolor="sky blue">FWAD</td>
    <td bgcolor="sky blue">Python</td>
    <td bgcolor="sky blue">FWAD</td>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">Free</td>
  </tr>
  <tr>
    <th bgcolor="light green">12-1</th>
    <td align="center" colspan="6"  bgcolor="sky blue">LUNCH</td>
  </tr>
  <tr>
    <th bgcolor="light green">1-3</th>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">MM</td>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">FWAD</td>
    <td bgcolor="sky blue">FWAD</td>
  </tr>
  <tr>
    <th bgcolor="light green">3-5</th>
    <td bgcolor="sky blue">Python</td>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">Free</td>
    <td bgcolor="sky blue">Python</td>
  </tr>
</table>
<br>
<br>
<table align="center" cellspacing="5" cellpadding="5" border="4">
  <tr bgcolor="light green">
    <th>S. No.</th>
    <th>Subject Code</th>
    <th>Subject Name</th>
  </tr>
  <tr bgcolor="sky blue">
    <td>1.</td>
    <td>19AI414</td>
    <td>FUNDAMENTALS OF WEB DEVELOPMENT(FWAD)</td>
    </tr>
  <tr bgcolor="sky blue">
    <td>2.</td>
    <td>19AI301</td>
    <td>PYTHON PROGRAMMING(Python)</td>
  </tr>
    <tr bgcolor="sky blue">
    <td>3.</td>
    <td>ECA-M</td>
    <td>MENTOR MEET(MM)</td>
  </tr>
</table>
</body>
</html>
```

## OUTPUT
![alt text](image-1.png)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
