# Ex08 CAMU Schedule using Bootstrap
## Date:8.12.26

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <title>Slot Time Table</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
<body>
    <table class="table table-bordered table-hover">
        <caption>
            <h3 style="font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif; text-align: center; color: aqua;"><b>MY CAMU TIMETABLE </b></h3></caption>
                        <h3 style="font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif; text-align: center; color: aqua;"><b> Hari Haran R 26018618</b></h3></caption>


            <tr class="bg-warning">
                <th>Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
            </tr>
            <tr class="bg-light">
                <th style="background-color: rebeccapurple;color: red;">8:00 - 9:29</th>
                <td>Python</td align="center">
                <td align="center">Python</td>
                <td align="center">Fwad</td>
                <td align="center">Ca</td>
                <td align="center">Statistics</td>
                <td align="center">EMPD</td>
            </tr>
            <tr class="bg-dark">
                <th style="background-color: rebeccapurple;color: red;">9:45-11:14</th>
                <td align="center">Fwad</td>
                <td align="center">Ca</td>
                <td align="center">Free Slot</td>
                <td align="center">Statistics</td>
                <td align="center">Free Slot</td>
                <td align="center">EMPD</td>
            </tr>
            <tr class="bg-info">
                <th style="background-color: rebeccapurple;color: red;">11:14-12:15</th>
                <td colspan="6" align="center">Lunch</td>
            
            </tr>
            <tr class="bg-success">
                <th style="background-color: rebeccapurple;color: red;">12:15-1:00</th>
                <td colspan="6" align="center">Scoft Mentor Meet</td>
            </tr>
            <tr class="bg-secondary">
                <th style="background-color: rebeccapurple;color: red;">1:15-2:44</th>
                <td align="center">Free Slot</td>
                <td align="center">FWAD</td>
                <td align="center">Python</td>
                <td align="center">EDM</td>
                <td colspan="2" align="center">Free Slot</td>
            </tr>
            <tr class="bg-primary">
                <th style="background-color: rebeccapurple;color: red;">3:00-4:30</th>
                <td colspan="2" align="center">Free Slot</td>
                <td align="center">EDM</td>
                <td colspan="3" align="center">Free Slot</td>
            
            </tr>
        </table>

</body>

```

## OUTPUT:
![alt text](image.png)
## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
