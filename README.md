# Ex08 CAMU Schedule using Bootstrap
## Date: 13-12-2026
## NAME: M RAMYA
## REG NO: 26017329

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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Timetable Schedule</title>
    <!-- Bootstrap 5 CDN -->
    <link href="https://jsdelivr.net" rel="stylesheet">
</head>
<body class="bg-light d-flex flex-column min-vh-100">

    <!-- Header / Navbar -->
    <header class="bg-primary text-white text-center py-3 shadow-sm">
        <h3 class="mb-0">SAVEETHA ENGINEERING COLLEGE</h3>
        <small>CAMU Academic Timetable &mdash; Even Semester</small>
    </header>

    <!-- Main Content -->
    <main class="container my-4 flex-grow-1">
        <div class="card shadow-sm">
            <div class="card-header bg-dark text-white d-flex justify-content-between align-items-center">
                <span class="fw-bold">Student Class Schedule</span>
                <span class="badge bg-info text-dark">Slot: 2026-27</span>
            </div>
            <div class="card-body p-0">
                <div class="table-responsive">
                    <table class="table table-bordered table-striped table-hover text-center align-middle mb-0">
                        <thead class="table-primary">
                            <tr>
                                <th>Day / Time</th>
                                <th>8:00 - 9:00</th>
                                <th>9:00 - 10:00</th>
                                <th>10:00 - 11:00</th>
                                <th>11:00 - 12:00</th>
                                <th>12:00 - 1:00</th>
                                <th>1:00 - 2:00</th>
                                <th>2:00 - 3:00</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <th class="table-secondary">Monday</th>
                                <td colspan="2">19AI414 - Fundamentals of Web Application Development</td>
                                <td>19AI301 - Python Programming</td>
                                <td class="table-warning fw-semibold">Lunch Break</td>
                                <td colspan="2">19MA222 - Probability and Queueing Models</td>
                                <td>Mentor Meet</td>
                            </tr>
                            <tr>
                                <th class="table-secondary">Tuesday</th>
                                <td>19CS405 - Operating Systems</td>
                                <td colspan="2">19AI301 - Python Programming Lab</td>
                                <td class="table-warning fw-semibold">Lunch Break</td>
                                <td>19AI414 - Web Tech</td>
                                <td colspan="2">19EC303 - Digital Principles</td>
                            </tr>
                            <tr>
                                <th class="table-secondary">Wednesday</th>
                                <td colspan="2">19MA222 - Probability and Queueing Models</td>
                                <td>19CS405 - Operating Systems</td>
                                <td class="table-warning fw-semibold">Lunch Break</td>
                                <td colspan="2">19AI414 - Web Application Lab</td>
                                <td>Library</td>
                            </tr>
                            <tr>
                                <th class="table-secondary">Thursday</th>
                                <td>19EC303 - Digital Principles</td>
                                <td colspan="2">19CS405 - Operating Systems Lab</td>
                                <td class="table-warning fw-semibold">Lunch Break</td>
                                <td>19AI301 - Python</td>
                                <td colspan="2">19EY701 - Soft Skills</td>
                            </tr>
                            <tr>
                                <th class="table-secondary">Friday</th>
                                <td colspan="2">19AI414 - Fundamentals of Web Application Development</td>
                                <td>19MA222 - Maths</td>
                                <td class="table-warning fw-semibold">Lunch Break</td>
                                <td colspan="2">19EC303 - Digital Lab</td>
                                <td>Sports / Club</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </main>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-3 mt-auto">
        <small>&copy; 2026 Department of Computer Science &amp; Engineering | Designed using Bootstrap 5</small>
    </footer>

</body>
</html>
```


## OUTPUT:
![alt text](<Screenshot 2026-12-19 001819.png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
