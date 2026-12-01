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
    <head >
        <title>SLOT TIME TABLE-LAKSHANA(26013395)</title>
    <head>
    <body>
        <center>
            <img src="logo.png" width="600" height="auto">
            <h1>SLOT TIME TABLE-LAKSHANA(26013395)</h1>
            <table border="1" cellspacing="7" cellpading="7">
              <tr bgcolor="pink">
                     <th>Day/Time</th>           
                     <th>Monday</th>
                     <th>Tuesday</th>
                     <th>Wednesday</th>
                     <th>Thursday</th>
                     <th>Friday</th>
                     <th>Saturday</th>
            </tr>
            <tr bgcolor="pink">
                    <th bgcolor="lime">8.00-9.30</th>
                    <td>EDM</td>
                    <td>MATHS</td>
                    <td>EDM</td>
                    <td>PY</td>
                    <td>FREE HOUR</td>
                    <td>PY</td>
            </tr>
            <tr bgcolor="pink">
                    <th bgcolor="lime" >9.45-11.15</th>
                    <td>MATHS</td>
                    <td>FREE HOUR</td>
                    <td>FREE HOUR</td>
                    <td>FREE HOUR</td>
                    <td>FREE HOUR</td>
                    <td>FWAD</td>
            </tr>
            <tr bgcolor="pink">
                    <th bgcolor="lime">11.15-1.00</th>
                     <td colspan="10" align="center">LUNCH</td>
            </tr>
            <tr bgcolor="pink">
                    <th bgcolor="lime">1.00-2.45</th>
                    <td>FREE HOUR</td>
                    <td>EMPD</td>
                    <td>FREE HOUR</td>
                    <td>CDS</td>
                    <td>FWAD</td>
                    <td>FWAD</td>
            </tr >
        
            <tr bgcolor="pink">
                    <th bgcolor="lime">3.00-4.30</th>
                    <td>FREE HOUR</td>
                    <td>FREE HOUR</td>
                    <td>CA</td>
                    <td>FREE HOUR</td>
                    <td>CA</td>
                    <td>FWAD</td>
            </tr>
            </table>
                 <br></br>
                <table  border="3" cellsapcing="12" cellpading="3">
                     <tr>
                       <th>S.NO</th>
                       <td>Subject Code</t>
                       <td>Subject Name</td>
                    </tr>
                    <tr>
                       <th>1.</th>
                       <td>26ODJ133</td>
                       <td>Fundamental of web application</td>
                    </tr>
                    <tr>
                       <th>2.</th>
                       <td>26ODJ040</td>
                       <td>Carrer development skills</td>
                   </tr>
                   <tr>
                       <th>3.</th>
                       <td>26ODJ085</td>
                       <td>Python programming</td>
                   </tr>
                   <tr>
                       <th>4.</th>
                       <td>26ODJ026</td>
                       <td>Calculus and Matrix Algebra</td>
                   </tr>
                   <tr> 
                       <th>5.</th>
                       <td>26ODJ189</td>
                       <td>Engineering mechanics and product development</td>
                   </tr>
                   <tr>
                       <th>6.</th>
                       <td>26ODJ124</td>
                       <td>Computer architecture</td>
                   </tr>
            
                </table>
         </center>
    </body>
</html>


'''


## OUTPUT
![alt text](image-2.png)


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
