# computer<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Learn About Computers!</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f8ff;
            color: #333;
            text-align: center;
        }
        h1 {
            color: #5cb85c;
        }
        #game {
            display: flex;
            justify-content: space-around;
            margin: 20px 0;
        }
        .part {
            padding: 20px;
            border: 2px solid #5cb85c;
            border-radius: 10px;
            cursor: pointer;
            background-color: #fff;
            transition: 0.3s;
        }
        .part:hover {
            background-color: #e0ffe0;
        }
        .quiz {
            margin-top: 20px;
            background-color: #ffe0e0;
            padding: 20px;
            border-radius: 10px;
        }
        canvas {
            border: 2px solid #5cb85c;
            margin-top: 20px;
        }
        button {
            padding: 10px 20px;
            margin-top: 10px;
            background-color: #5cb85c;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>Learn About Computers!</h1>
    
    <h2>Match the Computer Parts!</h2>
    <div id="game">
        <div class="part" onclick="highlight(this)">🖥️ Monitor</div>
        <div class="part" onclick="highlight(this)">⌨️ Keyboard</div>
        <div class="part" onclick="highlight(this)">🖱️ Mouse</div>
        <div class="part" onclick="highlight(this)">💻 CPU</div>
    </div>
    
    <h2>Drag and Drop to Match Names!</h2>
    <div> 
        <div style="display:inline-block; margin: 10px;">Monitor</div>
        <div style="display:inline-block; margin: 10px;">Keyboard</div>
        <div style="display:inline-block; margin: 10px;">Mouse</div>
        <div style="display:inline-block; margin: 10px;">CPU</div>
    </div>
    
    <div class="quiz">
        <h2>Quiz Time!</h2>
        <p>1. What part of a computer is known as its brain?</p>
        <button onclick="checkAnswer('b')">a) Monitor</button>
        <button onclick="checkAnswer('b')">b) CPU</button>
        <button onclick="checkAnswer('a')">c) Mouse</button>
        
        <p>2. What do you use to type on a computer?</p>
        <button onclick="checkAnswer('a')">a) Keyboard</button>
        <button onclick="checkAnswer('b')">b) Monitor</button>
        <button onclick="checkAnswer('c')">c) Speaker</button>
        
        <p>3. What part do you look at to see the computer's display?</p>
        <button onclick="checkAnswer('c')">a) Keyboard</button>
        <button onclick="checkAnswer('b')">b) Hard Drive</button>
        <button onclick="checkAnswer('c')">c) Monitor</button>
    </div>

    <h2>Draw Your Own Computer!</h2>
    <canvas id="drawCanvas" width="400" height="300"></canvas>
    <br>
    <button onclick="clearCanvas()">Clear Canvas</button>

    <script>
        function highlight(part) {
            alert("You clicked on: " + part.innerText);
        }

        function checkAnswer(correctAnswer) {
            const userAnswer = confirm("Did you choose " + correctAnswer + "?");
            if (userAnswer) {
                alert("Correct!");
            } else {
                alert("Try again!");
            }
        }

        const canvas = document.getElementById('drawCanvas');
        const context = canvas.getContext('2d');

        let isDrawing = false;
        canvas.addEventListener('mousedown', () => {
            isDrawing = true;
        });
        canvas.addEventListener('mouseup', () => {
            isDrawing = false;
            context.beginPath();
        });
        canvas.addEventListener('mousemove', (event) => {
            if (isDrawing) {
                context.lineWidth = 5;
                context.lineCap = 'round';
                context.strokeStyle = '#5cb85c';
    
                context.lineTo(event.clientX - canvas.offsetLeft, event.clientY - canvas.offsetTop);
                context.stroke();
                context.beginPath();
                context.moveTo(event.clientX - canvas.offsetLeft, event.clientY - canvas.offsetTop);
            }
        });

        function clearCanvas() {
            context.clearRect(0, 0, canvas.width, canvas.height);
        }
    </script>
</body>
</html>
