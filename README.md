<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Mobile Pong</title>
    <style>
        body { margin: 0; padding: 0; background: #222; overflow: hidden; color: white; font-family: sans-serif; }
        canvas { display: block; }
        #scoreboard {
            position: absolute; width: 100%; text-align: center; top: 10px;
            font-size: 20px; pointer-events: none;
        }
    </style>
</head>
<body>
    <div id="scoreboard">Player 1: <span id="p1score">0</span> - <span id="p2score">0</span> :Player 2</div>
    <canvas id="gameCanvas"></canvas>

<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const p1ScoreEl = document.getElementById('p1score');
    const p2ScoreEl = document.getElementById('p2score');

    // Make canvas full screen
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    // Game Objects
    const paddleWidth = 10;
    const paddleHeight = 100;
    
    let p1 = { x: 10, y: canvas.height/2 - 50, score: 0 };
    let p2 = { x: canvas.width - 20, y: canvas.height/2 - 50, score: 0 };
    let ball = { x: canvas.width/2, y: canvas.height/2, radius: 8, speed: 5, dx: 5, dy: 5 };

    // Touch Handling
    canvas.addEventListener('touchmove', (e) => {
        e.preventDefault(); // Prevent scrolling
        for (let i = 0; i < e.touches.length; i++) {
            let touch = e.touches[i];
            let y = touch.clientY - paddleHeight / 2;
            
            // Left side controls P1
            if (touch.clientX < canvas.width / 2) {
                p1.y = y;
            } 
            // Right side controls P2
            else {
                p2.y = y;
            }
        }
    }, {passive: false});

    function resetBall() {
        ball.x = canvas.width / 2;
        ball.y = canvas.height / 2;
        ball.speed = 5;
        ball.dx = -ball.dx; // Serve to winner
        ball.dy = 5 * (Math.random() > 0.5 ? 1 : -1);
    }

    function update() {
        // Ball movement
        ball.x += ball.dx;
        ball.y += ball.dy;

        // Wall collision (Top/Bottom)
        if (ball.y - ball.radius < 0 || ball.y + ball.radius > canvas.height) {
            ball.dy *= -1;
        }

        // Paddle collision detection
        let player = (ball.x < canvas.width / 2) ? p1 : p2;
        let paddleX = (ball.x < canvas.width / 2) ? p1.x : p2.x;
        let paddleY = (ball.x < canvas.width / 2) ? p1.y : p2.y;

        if (ball.x - ball.radius < paddleX + paddleWidth &&
            ball.x + ball.radius > paddleX &&
            ball.y > paddleY &&
            ball.y < paddleY + paddleHeight) {
            
            // Reverse direction and speed up
            ball.dx *= -1.05; 
            ball.speed += 0.5;
            
            // Change angle based on where it hit
            let hitPoint = (ball.y - (paddleY + paddleHeight/2)) / (paddleHeight/2);
            ball.dy = hitPoint * 5;
        }

        // Scoring
        if (ball.x < 0) {
            p2.score++;
            p2ScoreEl.innerText = p2.score;
            resetBall();
        } else if (ball.x > canvas.width) {
            p1.score++;
            p1ScoreEl.innerText = p1.score;
            resetBall();
        }
    }

    function draw() {
        // Clear canvas
        ctx.fillStyle = '#222';
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        // Draw middle line
        ctx.strokeStyle = '#555';
        ctx.setLineDash([10, 10]);
        ctx.beginPath();
        ctx.moveTo(canvas.width / 2, 0);
        ctx.lineTo(canvas.width / 2, canvas.height);
        ctx.stroke();
        ctx.setLineDash([]);

        // Draw paddles
        ctx.fillStyle = 'white';
        ctx.fillRect(p1.x, p1.y, paddleWidth, paddleHeight);
        ctx.fillRect(p2.x, p2.y, paddleWidth, paddleHeight);

        // Draw ball
        ctx.beginPath();
        ctx.arc(ball.x, ball.y, ball.radius, 0, Math.PI * 2);
        ctx.fill();
    }

    function gameLoop() {
        update();
        draw();
        requestAnimationFrame(gameLoop);
    }

    gameLoop();
</script>
</body>
</html>

