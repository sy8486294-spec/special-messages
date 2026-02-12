# special-messages
something special for loved one
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>I'm So Sorry</title>
    <style>
        body {
            font-family: 'Arial', sans-serif;
            background-color: #fff0f3;
            margin: 0;
            overflow: hidden; /* Keeps hearts from creating scroll bars */
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        /* The Card */
        .card {
            background: rgba(255, 255, 255, 0.9); /* Slightly see-through */
            padding: 40px;
            border-radius: 25px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
            z-index: 10; /* Keeps card above the falling hearts */
            max-width: 350px;
            border: 2px solid #ffb3c1;
        }

        h1 { color: #ff4d6d; margin-top: 0; }
        p { color: #59111e; font-size: 1.1rem; }

        button {
            background-color: #ff4d6d;
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.3s;
        }

        button:hover {
            background-color: #c9184a;
            transform: scale(1.1);
        }

        /* Falling Hearts Animation */
        .heart-particle {
            position: fixed;
            top: -10%;
            color: #ff758f;
            user-select: none;
            z-index: 1;
            animation: fall linear infinite;
        }

        @keyframes fall {
            to {
                transform: translateY(110vh) rotate(360deg);
            }
        }
    </style>
</head>
<body>

    <div class="card">
        <div style="font-size: 50px;">🥺</div>
        <h1>Forgive me?</h1>
        <p>I am really sorry for what happened. I promise to be better and make you smile every day. You're the best! ❤️</p>
        <button onclick="forgiven()">Click to Forgive</button>
    </div>

    <script>
        // Function to create falling hearts
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart-particle');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + "vw";
            heart.style.animationDuration = Math.random() * 3 + 2 + "s"; // 2 to 5 seconds
            heart.style.fontSize = Math.random() * 20 + 10 + "px";
            heart.style.opacity = Math.random();
            
            document.body.appendChild(heart);

            // Remove heart after it falls to save memory
            setTimeout(() => {
                heart.remove();
            }, 5000);
        }

        // Create a new heart every 300ms
        setInterval(createHeart, 300);

        function forgiven() {
            alert("Yay! I promise to give you a big hug next time I see you! 🥰");
        }
    </script>
</body>
</html>
