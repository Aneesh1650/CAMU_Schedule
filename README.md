# Ex08 CAMU Schedule using Bootstrap
## Date:13/12/2026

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

## PROGRAM:

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule - ANEESH R</title>
    <link href="[https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css](https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css)" rel="stylesheet">
</head>
<body class="d-flex flex-column min-vh-100">

    <!-- Navigation Bar -->
    <nav class="navbar navbar-dark bg-dark px-4 py-3">
        <div class="container-fluid">
            <span class="navbar-brand mb-0 h1 fw-bold">CAMU Schedule</span>
            <span class="text-white">ANEESH R (26019673)</span>
        </div>
    </nav>

    <!-- Main Timetable Section -->
    <div class="container my-5">
        <h2 class="text-center fw-bold mb-4">Student Class Timetable</h2>

        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover text-center align-middle">
                <thead class="table-dark">
                    <tr>
                        <th>Day</th>
                        <th>08:00 - 10:00</th>
                        <th>10:00 - 12:00</th>
                        <th>12:00 - 01:00</th>
                        <th>01:00 - 03:00</th>
                        <th>03:00 - 05:00</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="fw-bold">Monday</td>
                        <td>Free Slot</td>
                        <td>19AI414 - FWAD</td>
                        <td>Lunch Break</td>
                        <td>19CS305 - DSA</td>
                        <td>Free Slot</td>
                    </tr>
                    <tr>
                        <td class="fw-bold">Tuesday</td>
                        <td>19AI401 - OOP</td>
                        <td>Free Slot</td>
                        <td>Lunch Break</td>
                        <td>19MA201 - Discrete Math</td>
                        <td>19CS402 - DBMS</td>
                    </tr>
                    <tr>
                        <td class="fw-bold">Wednesday</td>
                        <td>19AI414 - FWAD</td>
                        <td>19CS305 - DSA</td>
                        <td>Lunch Break</td>
                        <td>Mentor Meet</td>
                        <td>Free Slot</td>
                    </tr>
                    <tr>
                        <td class="fw-bold">Thursday</td>
                        <td>19CS402 - DBMS</td>
                        <td>19AI401 - OOP</td>
                        <td>Lunch Break</td>
                        <td>Free Slot</td>
                        <td>19MA201 - Discrete Math</td>
                    </tr>
                    <tr>
                        <td class="fw-bold">Friday</td>
                        <td>19MA201 - Discrete Math</td>
                        <td>19AI414 - FWAD</td>
                        <td>Lunch Break</td>
                        <td>19CS402 - DBMS</td>
                        <td>Free Slot</td>
                    </tr>
                    <tr>
                        <td class="fw-bold">Saturday</td>
                        <td>19CS305 - DSA</td>
                        <td>Free Slot</td>
                        <td>Lunch Break</td>
                        <td>19AI401 - OOP</td>
                        <td>Free Slot</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>

    <!-- Footer -->
    <footer class="bg-light text-center py-3 mt-auto border-top">
        <span class="text-dark">Designed and Developed by ANEESH R (26019673)</span>
    </footer>

</body>
</html>
```


## OUTPUT:

<img width="2688" height="1512" alt="FWAD EXP 8" src="https://github.com/user-attachments/assets/d4af4f06-4131-4195-b465-6155afca00e6" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
