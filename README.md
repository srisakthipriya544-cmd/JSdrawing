# JSdrawing
Ex.No:07 JAVASCRIPT-BASED DRAWING APPLICATION
Date:18/12/2026
AIM
To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

ALGORITHM
Create an HTML page.
Add a <canvas> element to create the drawing area.
Add a drop-down list to select the shape (Line, Rectangle, or Circle).
Obtain the canvas context using getContext("2d").
Capture the starting coordinates when the mouse button is pressed (mousedown).
Capture the ending coordinates when the mouse button is released (mouseup).
Determine the selected shape from the drop-down list.
Draw the selected shape:
Use moveTo() and lineTo() for a line.
Use strokeRect() for a rectangle.
Use arc() for a circle.
Display the drawn shape on the canvas.
PROGRAM
~~~
<!DOCTYPE html>
<html>
<head>
    <title>Smiley Drawing</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">

        <h1>Smiley Face</h1>
        <p>Drawing Smiley using HTML5 Canvas</p>

        <canvas id="myCanvas" width="400" height="400">
        </canvas>

    </div>

    <script src="script.js"></script>

</body>
</html>
body {
    background: linear-gradient(120deg, pink, lightblue);
    font-family: Arial;
    text-align: center;
    margin: 0;
    padding: 30px;
}

.container {
    background: white;
    width: 500px;
    margin: auto;
    padding: 20px;
    border-radius: 15px;
    box-shadow: 0 5px 15px gray;
}

h1 {
    color: purple;
}

p {
    color: gray;
}

canvas {
    background: white;
    border: 2px solid purple;
    border-radius: 10px;
}
let canvas = document.getElementById("myCanvas");
let ctx = canvas.getContext("2d");

// Draw face
ctx.beginPath();
ctx.arc(200, 200, 150, 0, 2 * Math.PI);
ctx.fillStyle = "yellow";
ctx.fill();
ctx.strokeStyle = "black";
ctx.lineWidth = 4;
ctx.stroke();

// Draw left eye
ctx.beginPath();
ctx.arc(145, 150, 15, 0, 2 * Math.PI);
ctx.fillStyle = "black";
ctx.fill();

// Draw right eye
ctx.beginPath();
ctx.arc(255, 150, 15, 0, 2 * Math.PI);
ctx.fillStyle = "black";
ctx.fill();

// Draw nose
ctx.beginPath();
ctx.arc(200, 205, 10, 0, 2 * Math.PI);
ctx.fillStyle = "orange";
ctx.fill();

// Draw smiling mouth
ctx.beginPath();
ctx.arc(200, 200, 90, 0.2 * Math.PI, 0.8 * Math.PI);
ctx.strokeStyle = "red";
ctx.lineWidth = 6;
ctx.stroke();
~~~

## OUTPUT
<img width="1380" height="853" alt="image" src="https://github.com/user-attachments/assets/b158e3bb-c5a5-44b5-ac1c-8bc74b8a4c97" />



Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
OUTPUT
RESULT
A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.
