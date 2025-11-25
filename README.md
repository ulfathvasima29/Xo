<!DOCTYPE html>
<html>
<head>
    <title>Tic Tac Toe</title>
    <style>
        body {
            background: #f7f7f7;
            font-family: Arial;
            text-align: center;
        }

        h1 { margin-top: 30px; }

        .board {
            width: 300px;
            height: 300px;
            margin: 40px auto;
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 5px;
        }

        .cell {
            width: 100px;
            height: 100px;
            background: white;
            border-radius: 10px;
            font-size: 40px;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            box-shadow: 0px 0px 10px #ccc;
        }

        .cell:hover {
            background: #eee;
        }

        #status {
            font-size: 22px;
            margin-top: 20px;
        }

        button {
            margin-top: 20px;
            padding: 10px 20px;
            background: black;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #444;
        }
    </style>
</head>
<body>

<h1>XO Game</h1>

<div class="board">
    <div class="cell" onclick="makeMove(0)"></div>
    <div class="cell" onclick="makeMove(1)"></div>
    <div class="cell" onclick="makeMove(2)"></div>
    <div class="cell" onclick="makeMove(3)"></div>
    <div class="cell" onclick="makeMove(4)"></div>
    <div class="cell" onclick="makeMove(5)"></div>
    <div class="cell" onclick="makeMove(6)"></div>
    <div class="cell" onclick="makeMove(7)"></div>
    <div class="cell" onclick="makeMove(8)"></div>
</div>

<div id="status">Player X's turn</div>
<button onclick="resetGame()">Restart</button>

<script>
    let board = ["", "", "", "", "", "", "", "", ""];
    let currentPlayer = "X";
    let gameOver = false;

    function makeMove(i) {
        if (board[i] === "" && !gameOver) {
            board[i] = currentPlayer;
            document.getElementsByClassName("cell")[i].innerText = currentPlayer;
            checkWinner();
            currentPlayer = currentPlayer === "X" ? "O" : "X";
            if (!gameOver) {
                document.getElementById("status").innerText =
                    "Player " + currentPlayer + "'s turn";
            }
        }
    }

    function checkWinner() {
        const winPatterns = [
            [0,1,2], [3,4,5], [6,7,8],
            [0,3,6], [1,4,7], [2,5,8],
            [0,4,8], [2,4,6]
        ];

        for (let pattern of winPatterns) {
            const [a,b,c] = pattern;
            if (board[a] && board[a] === board[b] && board[b] === board[c]) {
                document.getElementById("status").innerText =
                    "Player " + board[a] + " Wins!";
                gameOver = true;
                return;
            }
        }

        if (!board.includes("")) {
            document.getElementById("status").innerText = "Draw!";
            gameOver = true;
        }
    }

    function resetGame() {
        board = ["", "", "", "", "", "", "", "", ""];
        currentPlayer = "X";
        gameOver = false;
        document.getElementById("status").innerText = "Player X's turn";

        let cells = document.getElementsByClassName("cell");
        for (let c of cells) c.innerText = "";
    }
</script>

</body>
</html>
