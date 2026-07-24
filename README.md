# Ex01 Portfolio
## Date: 24/07/2026 

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
index.html

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>

    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>

    <img src="profile.jpeg" alt="My Photo">

    <h1>Deetchana S</h1>

    <p>B.Tech Information Technology Student</p>

</header>

<section>

<h2>About Me</h2>

<p>
  Hello! I am <strong>Deetchana S</strong>, currently pursuing my <strong>3rd year B.Tech in Information Technology</strong>. I am passionate about <strong>web development</strong> and <strong>UI/UX design</strong>. I enjoy building responsive, user-friendly websites and continuously improving my skills in modern web technologies.
</p>

</section>

<section>

<h2>Education</h2>

<ul>

<li>B.Tech Information Technology</li>

<li>Saveetha Engineering College</li>

<li>3rd Year</li>

</ul>

</section>

<section>

<h2>Skills</h2>

<div class="skills">

<span>HTML</span>

<span>CSS</span>

<span>JavaScript</span>

<span>Python</span>

<span>GitHub</span>

<span>UI/UX</span>

</div>

</section>
<section id="projects">
    <h2>Projects</h2>

<div class="project">
    <h3>Personal Portfolio Website</h3>
    <p>Responsive personal portfolio showcasing my skills, projects, and contact information using HTML and CSS.</p>
</div>


<div class="project">
    <h3>Interactive Photo Gallery</h3>
    <p>Developed a dynamic photo gallery using Django, HTML, CSS, and JavaScript.</p>
</div>

<div class="project">
    <h3>Shopping Mall Website</h3>
    <p>Designed a responsive shopping website using HTML, CSS, JavaScript, and Bootstrap.</p>
</div>

<div class="project">
    <h3>Restaurant Website</h3>
    <p>Created a responsive restaurant website with a modern user interface.</p>
</div>

<div class="project">
    <h3>JavaScript Calculator</h3>
    <p>Built an interactive calculator for performing basic arithmetic operations.</p>
</div>

<div class="project">
    <h3>Job Application Form</h3>
    <p>Developed a responsive job application form with HTML5 form validation.</p>
</div>

<div class="project">
    <h3>CAMU Schedule Webpage</h3>
    <p>Designed a responsive college timetable webpage using Bootstrap.</p>
</div>

<div class="project">
    <h3>Roll a Ball Game</h3>
    <p>Developed a simple 3D game in Unity using C# with player movement and collectible objects.</p>
</div>
</section>
<section>

<h2>Contact</h2>

<p>Email: deetchanaselvaraj2@gmail.com</p>

<p>Phone: +91 80156 56739</p>

</section>

<footer>

<p>© 2026 Deetchana S</p>

</footer>

</body>
</html>
```

style.css

```
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:serif;
}

body{
background:#f2f2f2;
}

header{
background:#f3045f;
color:white;
text-align:center;
padding:40px;
}

header img{
width:180px;
height:180px;
border-radius:50%;
border:5px solid white;
margin-bottom:20px;
object-fit:cover;
}

section{
background:white;
margin:25px;
padding:25px;
border-radius:10px;
box-shadow:0 0 10px rgba(0,0,0,.1);
}

h2{
margin-bottom:15px;
color:#f3045f;
}

.skills span{
display:inline-block;
background:#f3045f;
color:white;
padding:10px 20px;
margin:8px;
border-radius:25px;
}

.project{
background:#f8f8f8;
padding:20px;
margin-top:15px;
border-left:6px solid #f3045f;
}

footer{
text-align:center;
padding:20px;
background:#333;
color:white;
margin-top:30px;
}
```

## OUTPUT

![alt text](<Screenshot (233).png>)
![alt text](<Screenshot (234).png>)
![alt text](<Screenshot (235).png>)

## RESULT 

The program for creating Portfolio using HTML and CSS is executed successfully.
