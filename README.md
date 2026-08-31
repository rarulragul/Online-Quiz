<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>QuizMaster - Online Quiz System</title>

<style>

/* =========================
   RESET
========================= */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    min-height: 100vh;
    color: white;

    background: linear-gradient(
        -45deg,
        #6a11cb,
        #2575fc,
        #00c6ff,
        #ff4b91,
        #7f00ff
    );

    background-size: 400% 400%;
    animation: gradientMove 12s ease infinite;
}

@keyframes gradientMove {

    0% {
        background-position: 0% 50%;
    }

    50% {
        background-position: 100% 50%;
    }

    100% {
        background-position: 0% 50%;
    }
}


/* =========================
   FLOATING CIRCLES
========================= */

.circle {
    position: fixed;
    border-radius: 50%;
    opacity: 0.2;
    z-index: -1;
    animation: floating 8s infinite ease-in-out;
}

.circle1 {
    width: 180px;
    height: 180px;
    background: yellow;
    top: 5%;
    left: 5%;
}

.circle2 {
    width: 250px;
    height: 250px;
    background: cyan;
    bottom: 5%;
    right: 5%;
    animation-delay: 2s;
}

.circle3 {
    width: 130px;
    height: 130px;
    background: pink;
    top: 50%;
    right: 20%;
    animation-delay: 4s;
}

@keyframes floating {

    0%,100% {
        transform: translateY(0);
    }

    50% {
        transform: translateY(-40px);
    }
}


/* =========================
   COMMON
========================= */

.container {
    width: 92%;
    max-width: 700px;

    margin: 40px auto;

    padding: 35px;

    background: rgba(255,255,255,0.15);

    backdrop-filter: blur(20px);

    border: 1px solid rgba(255,255,255,0.3);

    border-radius: 25px;

    box-shadow: 0 20px 50px rgba(0,0,0,0.25);
}

.hidden {
    display: none !important;
}

h1 {
    margin-bottom: 10px;
}

.subtitle {
    margin-bottom: 25px;
    opacity: 0.9;
}


/* =========================
   INPUT
========================= */

input,
select {
    width: 100%;

    padding: 14px;

    margin: 8px 0;

    border: none;

    outline: none;

    border-radius: 10px;

    font-size: 16px;
}


/* =========================
   BUTTON
========================= */

button {
    border: none;

    padding: 13px 20px;

    border-radius: 10px;

    cursor: pointer;

    font-weight: bold;

    transition: 0.3s;
}

button:hover {
    transform: translateY(-2px);
}

.primary {
    width: 100%;

    color: white;

    background: linear-gradient(
        90deg,
        #ff416c,
        #ff4b2b
    );
}

.secondary {
    background: #2575fc;
    color: white;
}

.danger {
    background: #ff3b30;
    color: white;
}

.success {
    background: #16a085;
    color: white;
}


/* =========================
   START PAGE
========================= */

.start-page {
    text-align: center;
}

.logo {
    font-size: 65px;

    animation: bounce 2s infinite;
}

@keyframes bounce {

    0%,100% {
        transform: translateY(0);
    }

    50% {
        transform: translateY(-10px);
    }
}

.admin-link {
    margin-top: 20px;

    display: inline-block;

    cursor: pointer;

    text-decoration: underline;
}


/* =========================
   QUIZ
========================= */

.quiz-top {
    display: flex;

    justify-content: space-between;

    margin-bottom: 20px;
}

.timer {
    background: rgba(255,255,255,0.2);

    padding: 8px 15px;

    border-radius: 20px;
}

.progress-container {
    width: 100%;

    height: 8px;

    background: rgba(255,255,255,0.2);

    border-radius: 10px;

    margin-bottom: 25px;
}

.progress {
    height: 100%;

    width: 0%;

    background: yellow;

    border-radius: 10px;

    transition: 0.4s;
}

.question {
    font-size: 23px;

    margin-bottom: 20px;
}

.option {
    padding: 15px;

    margin: 10px 0;

    border-radius: 10px;

    background: rgba(255,255,255,0.15);

    border: 1px solid rgba(255,255,255,0.25);

    cursor: pointer;

    transition: 0.3s;
}

.option:hover {
    background: rgba(255,255,255,0.3);

    transform: translateX(5px);
}

.option.selected {
    background: white;

    color: #333;
}

.next {
    width: 100%;

    margin-top: 15px;

    background: #0072ff;

    color: white;
}


/* =========================
   RESULT
========================= */

.result-page {
    text-align: center;
}

.result-icon {
    font-size: 70px;
}

.score {
    font-size: 50px;

    font-weight: bold;

    margin: 20px;
}

.result-buttons {
    display: flex;

    gap: 10px;
}


/* =========================
   ADMIN LOGIN
========================= */

.admin-login {
    max-width: 450px;

    text-align: center;
}


/* =========================
   ADMIN DASHBOARD
========================= */

.admin-dashboard {
    width: 95%;

    max-width: 1200px;

    margin: 30px auto;

    padding: 30px;

    background: rgba(255,255,255,0.15);

    backdrop-filter: blur(20px);

    border-radius: 25px;
}

.admin-header {
    display: flex;

    justify-content: space-between;

    align-items: center;

    margin-bottom: 25px;
}


/* =========================
   STAT CARDS
========================= */

.stats {
    display: grid;

    grid-template-columns:
        repeat(4, 1fr);

    gap: 15px;

    margin-bottom: 25px;
}

.stat-card {
    background: rgba(255,255,255,0.15);

    padding: 20px;

    border-radius: 15px;

    text-align: center;
}

.stat-card h2 {
    font-size: 30px;

    margin-top: 8px;
}


/* =========================
   TABLE
========================= */

.table-container {
    overflow-x: auto;
}

table {
    width: 100%;

    border-collapse: collapse;

    background: rgba(0,0,0,0.15);

    border-radius: 10px;

    overflow: hidden;
}

th,
td {
    padding: 13px;

    text-align: center;

    border-bottom: 1px solid rgba(255,255,255,0.2);
}

th {
    background: rgba(0,0,0,0.25);
}

.delete-btn {
    background: #ff3b30;

    color: white;

    padding: 7px 12px;

    border-radius: 6px;
}


/* =========================
   SEARCH
========================= */

.search-box {
    margin-bottom: 20px;

    display: flex;

    gap: 10px;
}

.search-box input {
    margin: 0;
}


/* =========================
   RESPONSIVE
========================= */

@media(max-width:700px) {

    .stats {
        grid-template-columns: repeat(2,1fr);
    }

    .admin-header {
        flex-direction: column;

        gap: 15px;
    }

    .quiz-top {
        font-size: 14px;
    }

    .question {
        font-size: 19px;
    }
}

@media(max-width:450px) {

    .stats {
        grid-template-columns: 1fr;
    }

    .container {
        padding: 22px;
    }
}

</style>
</head>


<body>


<!-- FLOATING BACKGROUND -->

<div class="circle circle1"></div>
<div class="circle circle2"></div>
<div class="circle circle3"></div>


<!-- =====================================================
     STUDENT START PAGE
===================================================== -->

<div class="container start-page" id="startPage">

    <div class="logo">🧠</div>

    <h1>QuizMaster</h1>

    <p class="subtitle">
        Welcome to the Online Quiz System
    </p>


    <input
        type="text"
        id="studentName"
        placeholder="Enter your name"
    >


    <input
        type="email"
        id="studentEmail"
        placeholder="Enter your email"
    >


    <select id="category">

        <option value="Web Development">
            Web Development
        </option>

        <option value="Java">
            Java
        </option>

        <option value="Python">
            Python
        </option>

        <option value="General Knowledge">
            General Knowledge
        </option>

    </select>


    <button
        class="primary"
        onclick="startQuiz()">

        🚀 Start Quiz

    </button>


    <div
        class="admin-link"
        onclick="showAdminLogin()">

        🔐 Admin Login

    </div>

</div>



<!-- =====================================================
     QUIZ PAGE
===================================================== -->

<div class="container hidden" id="quizPage">

    <div class="quiz-top">

        <span id="questionNumber">
            Question 1 / 10
        </span>

        <span class="timer" id="timer">
            ⏱️ 30
        </span>

    </div>


    <div class="progress-container">

        <div
            class="progress"
            id="progress">
        </div>

    </div>


    <div
        class="question"
        id="question">
    </div>


    <div id="options"></div>


    <button
        class="next"
        onclick="nextQuestion()">

        Next Question ➜

    </button>

</div>



<!-- =====================================================
     RESULT PAGE
===================================================== -->

<div class="container result-page hidden" id="resultPage">

    <div class="result-icon">
        🏆
    </div>

    <h1>Quiz Completed!</h1>

    <p id="resultName"></p>

    <div
        class="score"
        id="score">
        0 / 10
    </div>

    <p id="percentage"></p>

    <p id="message"></p>


    <br>

    <button
        class="primary"
        onclick="restartQuiz()">

        🔄 Play Again

    </button>

</div>



<!-- =====================================================
     ADMIN LOGIN
===================================================== -->

<div
    class="container admin-login hidden"
    id="adminLogin">

    <h1>🔐 Admin Login</h1>

    <p class="subtitle">
        Login to view quiz participants
    </p>


    <input
        type="text"
        id="adminUsername"
        placeholder="Admin Username"
    >


    <input
        type="password"
        id="adminPassword"
        placeholder="Admin Password"
    >


    <button
        class="primary"
        onclick="adminLogin()">

        Login

    </button>


    <br><br>


    <button
        class="secondary"
        onclick="backToHome()">

        ← Back

    </button>

</div>



<!-- =====================================================
     ADMIN DASHBOARD
===================================================== -->

<div
    class="admin-dashboard hidden"
    id="adminDashboard">


    <div class="admin-header">

        <div>

            <h1>
                👨‍💼 Admin Dashboard
            </h1>

            <p>
                Online Quiz Participant Management
            </p>

        </div>


        <button
            class="danger"
            onclick="adminLogout()">

            Logout

        </button>

    </div>


    <!-- STATISTICS -->

    <div class="stats">


        <div class="stat-card">

            <p>Total Attempts</p>

            <h2 id="totalAttempts">
                0
            </h2>

        </div>


        <div class="stat-card">

            <p>Average Score</p>

            <h2 id="averageScore">
                0%
            </h2>

        </div>


        <div class="stat-card">

            <p>Highest Score</p>

            <h2 id="highestScore">
                0%
            </h2>

        </div>


        <div class="stat-card">

            <p>Pass Count</p>

            <h2 id="passCount">
                0
            </h2>

        </div>

    </div>


    <!-- SEARCH -->

    <div class="search-box">

        <input
            type="text"
            id="searchStudent"
            placeholder="🔎 Search student name..."
            onkeyup="displayResults()"
        >

    </div>


    <div class="table-container">

        <table>

            <thead>

                <tr>

                    <th>#</th>

                    <th>Student Name</th>

                    <th>Email</th>

                    <th>Category</th>

                    <th>Score</th>

                    <th>Percentage</th>

                    <th>Date</th>

                    <th>Action</th>

                </tr>

            </thead>


            <tbody id="resultsTable">

            </tbody>

        </table>

    </div>


    <br>


    <button
        class="danger"
        onclick="clearAllResults()">

        🗑️ Clear All Results

    </button>

</div>



<script>


/* =====================================================
   QUESTIONS
===================================================== */

const questions = [

    {
        question: "What does HTML stand for?",

        options: [
            "Hyper Text Markup Language",
            "High Text Machine Language",
            "Hyperlinks Text Mark Language",
            "Home Tool Markup Language"
        ],

        answer: 0
    },


    {
        question: "Which language is used for styling web pages?",

        options: [
            "HTML",
            "CSS",
            "Java",
            "Python"
        ],

        answer: 1
    },


    {
        question: "Which language makes a webpage interactive?",

        options: [
            "HTML",
            "CSS",
            "JavaScript",
            "SQL"
        ],

        answer: 2
    },


    {
        question: "Which symbol is used for comments in JavaScript?",

        options: [
            "//",
            "##",
            "<!-- -->",
            "**"
        ],

        answer: 0
    },


    {
        question: "Which keyword can declare a variable in JavaScript?",

        options: [
            "int",
            "var",
            "define",
            "variable"
        ],

        answer: 1
    },


    {
        question: "Which HTML tag creates a paragraph?",

        options: [
            "<p>",
            "<h1>",
            "<para>",
            "<text>"
        ],

        answer: 0
    },


    {
        question: "Which CSS property changes text color?",

        options: [
            "font-color",
            "text-color",
            "color",
            "background-color"
        ],

        answer: 2
    },


    {
        question: "Which method prints output in browser console?",

        options: [
            "console.log()",
            "print()",
            "display()",
            "write.log()"
        ],

        answer: 0
    },


    {
        question: "Which HTML tag creates a button?",

        options: [
            "<button>",
            "<btn>",
            "<inputbutton>",
            "<click>"
        ],

        answer: 0
    },


    {
        question: "Which method converts JSON text into an object?",

        options: [
            "JSON.parse()",
            "JSON.convert()",
            "JSON.object()",
            "JSON.change()"
        ],

        answer: 0
    }

];


/* =====================================================
   VARIABLES
===================================================== */

let currentQuestion = 0;

let score = 0;

let selectedAnswer = null;

let studentName = "";

let studentEmail = "";

let category = "";

let timeLeft = 30;

let timer;


/* =====================================================
   SHOW / HIDE
===================================================== */

function hideAll() {

    document
        .getElementById("startPage")
        .classList.add("hidden");

    document
        .getElementById("quizPage")
        .classList.add("hidden");

    document
        .getElementById("resultPage")
        .classList.add("hidden");

    document
        .getElementById("adminLogin")
        .classList.add("hidden");

    document
        .getElementById("adminDashboard")
        .classList.add("hidden");
}


/* =====================================================
   START QUIZ
===================================================== */

function startQuiz() {

    studentName =
        document
        .getElementById("studentName")
        .value
        .trim();


    studentEmail =
        document
        .getElementById("studentEmail")
        .value
        .trim();


    category =
        document
        .getElementById("category")
        .value;


    if (studentName === "") {

        alert("Please enter your name!");

        return;
    }


    if (studentEmail === "") {

        alert("Please enter your email!");

        return;
    }


    currentQuestion = 0;

    score = 0;


    hideAll();


    document
        .getElementById("quizPage")
        .classList.remove("hidden");


    loadQuestion();
}


/* =====================================================
   LOAD QUESTION
===================================================== */

function loadQuestion() {

    selectedAnswer = null;


    const q =
        questions[currentQuestion];


    document
        .getElementById("questionNumber")
        .innerText =
        `Question ${currentQuestion + 1} / ${questions.length}`;


    document
        .getElementById("question")
        .innerText =
        q.question;


    const progress =
        (currentQuestion /
        questions.length) * 100;


    document
        .getElementById("progress")
        .style.width =
        progress + "%";


    const options =
        document
        .getElementById("options");


    options.innerHTML = "";


    q.options.forEach(
        function(option, index) {


            const div =
                document
                .createElement("div");


            div.classList.add("option");


            div.innerText = option;


            div.onclick =
                function() {

                    selectAnswer(
                        div,
                        index
                    );

                };


            options
                .appendChild(div);

        }
    );


    startTimer();
}


/* =====================================================
   SELECT ANSWER
===================================================== */

function selectAnswer(element, index) {

    selectedAnswer = index;


    const options =
        document
        .querySelectorAll(".option");


    options.forEach(
        function(option) {

            option
            .classList
            .remove("selected");

        }
    );


    element
        .classList
        .add("selected");
}


/* =====================================================
   NEXT QUESTION
===================================================== */

function nextQuestion() {

    if (selectedAnswer === null) {

        alert("Please select an answer!");

        return;
    }


    if (
        selectedAnswer ===
        questions[currentQuestion].answer
    ) {

        score++;

    }


    currentQuestion++;


    if (
        currentQuestion <
        questions.length
    ) {

        loadQuestion();

    } else {

        showResult();

    }
}


/* =====================================================
   TIMER
===================================================== */

function startTimer() {

    clearInterval(timer);


    timeLeft = 30;


    document
        .getElementById("timer")
        .innerText =
        "⏱️ " + timeLeft;


    timer =
        setInterval(
            function() {

                timeLeft--;


                document
                    .getElementById("timer")
                    .innerText =
                    "⏱️ " + timeLeft;


                if (timeLeft <= 0) {

                    clearInterval(timer);

                    timeUp();

                }

            },
            1000
        );
}


/* =====================================================
   TIME UP
===================================================== */

function timeUp() {

    alert("⏰ Time's Up!");


    currentQuestion++;


    if (
        currentQuestion <
        questions.length
    ) {

        loadQuestion();

    } else {

        showResult();

    }
}


/* =====================================================
   SHOW RESULT
===================================================== */

function showResult() {

    clearInterval(timer);


    hideAll();


    document
        .getElementById("resultPage")
        .classList
        .remove("hidden");


    const percentage =
        Math.round(
            (score /
            questions.length) * 100
        );


    document
        .getElementById("resultName")
        .innerText =
        "Student: " + studentName;


    document
        .getElementById("score")
        .innerText =
        score + " / " +
        questions.length;


    document
        .getElementById("percentage")
        .innerText =
        "Percentage: " +
        percentage + "%";


    let message;


    if (percentage >= 80) {

        message =
            "🎉 Excellent Performance!";

    }

    else if (percentage >= 50) {

        message =
            "👏 Good Performance!";

    }

    else {

        message =
            "💪 Keep Practicing!";

    }


    document
        .getElementById("message")
        .innerText =
        message;


    /* SAVE RESULT */

    saveResult(
        percentage
    );
}


/* =====================================================
   SAVE RESULT
===================================================== */

function saveResult(percentage) {

    let results =
        JSON.parse(
            localStorage.getItem(
                "quizResults"
            )
        ) || [];


    const result = {

        id: Date.now(),

        name: studentName,

        email: studentEmail,

        category: category,

        score: score,

        total: questions.length,

        percentage: percentage,

        date:
            new Date()
            .toLocaleString()

    };


    results.push(result);


    localStorage.setItem(
        "quizResults",
        JSON.stringify(results)
    );
}


/* =====================================================
   RESTART
===================================================== */

function restartQuiz() {

    hideAll();


    document
        .getElementById("startPage")
        .classList
        .remove("hidden");


    document
        .getElementById("studentName")
        .value = "";


    document
        .getElementById("studentEmail")
        .value = "";
}


/* =====================================================
   ADMIN LOGIN PAGE
===================================================== */

function showAdminLogin() {

    hideAll();


    document
        .getElementById("adminLogin")
        .classList
        .remove("hidden");
}


/* =====================================================
   ADMIN LOGIN
===================================================== */

function adminLogin() {

    const username =
        document
        .getElementById("adminUsername")
        .value;


    const password =
        document
        .getElementById("adminPassword")
        .value;


    /*
       DEMO LOGIN

       Username: admin
       Password: admin123
    */


    if (
        username === "admin" &&
        password === "admin123"
    ) {

        showDashboard();

    }

    else {

        alert(
            "Invalid username or password!"
        );

    }
}


/* =====================================================
   ADMIN DASHBOARD
===================================================== */

function showDashboard() {

    hideAll();


    document
        .getElementById("adminDashboard")
        .classList
        .remove("hidden");


    displayResults();
}


/* =====================================================
   DISPLAY RESULTS
===================================================== */

function displayResults() {

    let results =
        JSON.parse(
            localStorage.getItem(
                "quizResults"
            )
        ) || [];


    const search =
        document
        .getElementById("searchStudent")
        .value
        .toLowerCase();


    const filtered =
        results.filter(
            function(result) {

                return result.name
                    .toLowerCase()
                    .includes(search);

            }
        );


    /* STATISTICS */

    document
        .getElementById("totalAttempts")
        .innerText =
        results.length;


    let average = 0;

    let highest = 0;

    let pass = 0;


    if (results.length > 0) {

        let total = 0;


        results.forEach(
            function(result) {

                total += result.percentage;


                if (
                    result.percentage >
                    highest
                ) {

                    highest =
                        result.percentage;

                }


                if (
                    result.percentage >= 50
                ) {

                    pass++;

                }

            }
        );


        average =
            Math.round(
                total /
                results.length
            );

    }


    document
        .getElementById("averageScore")
        .innerText =
        average + "%";


    document
        .getElementById("highestScore")
        .innerText =
        highest + "%";


    document
        .getElementById("passCount")
        .innerText =
        pass;


    /* TABLE */

    const table =
        document
        .getElementById("resultsTable");


    table.innerHTML = "";


    if (filtered.length === 0) {

        table.innerHTML = `
            <tr>
                <td colspan="8">
                    No student results found
                </td>
            </tr>
        `;

        return;
    }


    filtered.forEach(
        function(result, index) {


            const row =
                document
                .createElement("tr");


            row.innerHTML = `

                <td>
                    ${index + 1}
                </td>

                <td>
                    ${result.name}
                </td>

                <td>
                    ${result.email}
                </td>

                <td>
                    ${result.category}
                </td>

                <td>
                    ${result.score}
                    /
                    ${result.total}
                </td>

                <td>
                    ${result.percentage}%
                </td>

                <td>
                    ${result.date}
                </td>

                <td>

                    <button
                        class="delete-btn"
                        onclick="deleteResult(${result.id})">

                        Delete

                    </button>

                </td>

            `;


            table.appendChild(row);

        }
    );
}


/* =====================================================
   DELETE ONE RESULT
===================================================== */

function deleteResult(id) {

    if (
        !confirm(
            "Delete this student result?"
        )
    ) {

        return;

    }


    let results =
        JSON.parse(
            localStorage.getItem(
                "quizResults"
            )
        ) || [];


    results =
        results.filter(
            function(result) {

                return result.id !== id;

            }
        );


    localStorage.setItem(
        "quizResults",
        JSON.stringify(results)
    );


    displayResults();
}


/* =====================================================
   CLEAR ALL RESULTS
===================================================== */

function clearAllResults() {

    if (
        !confirm(
            "Are you sure you want to delete ALL results?"
        )
    ) {

        return;

    }


    localStorage.removeItem(
        "quizResults"
    );


    displayResults();
}


/* =====================================================
   ADMIN LOGOUT
===================================================== */

function adminLogout() {

    document
        .getElementById("adminUsername")
        .value = "";

    document
        .getElementById("adminPassword")
        .value = "";


    hideAll();


    document
        .getElementById("startPage")
        .classList
        .remove("hidden");
}


/* =====================================================
   BACK TO HOME
===================================================== */

function backToHome() {

    hideAll();


    document
        .getElementById("startPage")
        .classList
        .remove("hidden");
}

</script>

</body>
</html>
