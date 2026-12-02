# Ex08 CAMU Schedule using Bootstrap
## Date:02-12-2026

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
        <title>My Time Table</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>

    </head>
    <body>
        
        <table class="table" border="1" cellspacing="2" cellpadding="10"  align="center">
        <h3 align="center">SLOT TIME TABLE - DEEPALAKSHMI S (26014071)</h3>
        <tr class="bg-warning" align="center">
            <th>Day/Time</th>
            <th>Monday</th>
            <th >Tuesday</th>
            <th >Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>
        <tr class="bg-success" align="center">
        <td ><b>8.00 - 9.30</b></td>
        <td>DE</td>
        <td class="bg-danger">FREE SLOT</td>
        <td>FWAD</td>
        <td>ENG</td>
        <td>MAT</td>
        <td>CYBER</td>
        </tr>
        <tr  class="bg-primary" align="center">
            <td ><b>9.45 - 11.15</b></td>
            <td>FWAD</td>
            <td class="bg-danger" colspan="2" align="center">FREE SLOT</td>
            <td>MAT</td>
            <td class="bg-danger">FREE SLOT</td>
            <td>DE</td>
        </tr>
        <tr class="bg-warning" align="center">
        <td><b>11.15 - 1.15</b></td>
        <td colspan="6" align="center">LUNCH</td>
        </tr>
        <tr  class="bg-success" align="center">
            <td ><b>1.15 - 2.45</b></td>
            <td class="bg-danger">FREE SLOT</td>
            <td>FWAD</td>
            <td class="bg-danger">FREE SLOT</td>
            <td>CYBER</td>
            <td class="bg-danger">FREE SLOT</td>
            <td>ENG</td>
        </tr>
        <tr class="bg-primary" align="center">
            <td><b>3.00 - 4.30</b></td>
            <td  class="bg-danger" colspan="2" align="center">FREE SLOT</td>
            <td>PYTHON</td>
            <td>BEEE</td>
            <td>PYTHON</td>
            <td>PYTHON</td>
        </tr>

        <br><br>
        
        <table class="table" border="1" cellspacing="2" cellpadding="10" align="center">
            <tr class="bg-info" align="center">
                <th >S.NO.</th>
                <th >Subject Code</th>
                <th >Subject Name</th>
            </tr>
            <tr class="bg-danger"align="center">
                <td>1.</td>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development(FWAD)</td>
            </tr>
            <tr class="bg-success" align="center">
                <td>2.</td>
                <td>19EE404</td>
                <td>Digital Electronics(DE)</td>
            </tr>
            <tr class="bg-warning "align="center">
                <td>3.</td>
                <td>19AI301</td>
                <td>Python Programming(PYTHON)</td>
            </tr>
            <tr class="bg-danger"align="center">
                <td>4.</td>
                <td>19EN101</td>
                <td>Communicative English(ENG)</td>
            </tr>
            <tr class="bg-secondary" align="center">
                <td>5.</td>
                <td>19MA211</td>
                <td>Statistics and Numerical Methods(MAT)</td>
            </tr>
            <tr class="bg-primary" align="center">
                <td>6.</td>
                <td>19CS418</td>
                <td>Cyber Law and Compliance(CYBER)</td>
            </tr>
            <tr class="bg-success" align="center">
                <td>7.</td>
                <td>19EE305</td>
                <td>Basic Electrical,Electronics and Measurement Engineering(BEEE)</td>
            </tr>

    </body>

</html>

```

## OUTPUT:
![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
