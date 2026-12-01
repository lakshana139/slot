# Ex04 Time Table
## Date:21.11.2026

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
'''
lakshu.html

<html>
    <head>
        <h3>SLOT TIME TABLE-LAKSHANA(26013395)</h3>
           
    </head>
    <body>
        <center>
            <img src="logo.png" width="550" height="auto">
        <table border="1" cellspacing="7" cellpading="7">
        <tr bgcolor="lime">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>
        <tr>
        <tr bgcolor="pink">
            <th bgcolor="lime">8-9.30</th>
            <td>EDM</td>
            <td>MATHS</td>
            <td>EDM</td>
            <td>PY</td>
            <td>FREE HOUR</td>
            <td>PY</td>
        </tr>
        <tr>
        <tr bgcolor="pink">
            <th bgcolor="lime">9.45-11.15</th>
            <td>PY</td>
            <td>MATHS</td>
            <td>FREE HOUR</td>
            <td>FREE HOUR</td>
            <td>FREE HOUR</td>
            <td>FWAD</td>
        </tr>
        <tr>
            <tr bgcolor="pink">
            <th bgcolor="lime">11.30-1.15</th>
            <td colspan="10" align="center">Lunch Interval</td>
        </tr>  
        <tr>
            <tr bgcolor="pink">
            <th bgcolor="lime">1.15-2.45</th>
            <td>FREE HOUR</td>
            <td>EMPD</td>
            <td>FREE HOUR</td>
            <td>CDS</td>
            <td>FWAD</td>
            <td>FWAD</td>
         </tr> 
         <tr>
            <tr bgcolor="pink">
            <th bgcolor="lime">3.00-4.30</th>
            <td>FREE HOUR</td>
            <td>FREE HOUR</td>
            <td>CA</td>
            <td>EMPD</td>
            <td>CA</td>
            <td>FREE HOUR</td>
         </tr>
         </table>
         <br></br>
         <table border="3" cellpadding="12" cellspacing="3">
            <tr>
                <th>S.No</th>
                <th>Slot code</th>
                <th>Slot name</th>
            </tr>
            <tr>
                <th>1.</th>
                <td>260DJ133</td>
                <td>Fundamental of Web Application(FWAD)</td>
            </tr>
            <tr>
                <th>2.</th>
                <td>260DJ040</td>
                <td>Career Development Skills(CDS)</td>
            </tr>
            <tr>
                <th>3.</th>
                <td>260DJ085</td>
                <td>Python Programming(PY)</td>
            </tr>
            <tr>
                <th>4.</th>
                <td>260DJ026</td>
                <td>Calculus and Matrix Algebra(Maths)</td>
            </tr>
            <tr>
                <th>5.</th>
                <td>260DJ062</td>
                <td>Engineering Design and Modelling(EDM)</td>
            </tr>
            <tr>
                <th>6.</th>E
                <td>260DJ189</td>
                <td>Engineering Mechanics and Product Development(EMPD)</td>
            </tr>
            <tr>
                <th>7.</th>
                <td>260DJ124</td>
                <td>Computer Architecture(CA)</td>
            </tr>
         <table   
        </center>
    </body>
         </table>

'''


## OUTPUT
![alt text](image-1.png)


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
