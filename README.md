# studysyc-
<html lang="en">
 <head>
  <meta charset="utf-8"/>
  <meta content="width=device-width, initial-scale=1" name="viewport"/>
  <title>
   StudySync - Group Study App
  </title>
  <script src="https://cdn.tailwindcss.com">
  </script>
  <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css" rel="stylesheet"/>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&amp;display=swap" rel="stylesheet"/>
  <style>
   body {
      font-family: "Inter", sans-serif;
    }
  </style>
 </head>
 <body class="bg-gray-50 min-h-screen flex flex-col">
  <header class="bg-white shadow sticky top-0 z-50">
   <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between h-16">
    <div class="flex items-center space-x-3">
     <img alt="StudySync logo with stylized letters S and S in blue and green" class="w-10 h-10 rounded-full" height="40" loading="lazy" src="https://storage.googleapis.com/a1aa/image/7be75c84-3b7f-4c8b-2d49-fbf89a033ce4.jpg" width="40"/>
     <h1 class="text-2xl font-bold text-indigo-600">
      StudySync
     </h1>
    </div>
    <nav aria-label="Primary Navigation" class="hidden md:flex space-x-8 font-semibold text-gray-700">
     <a class="hover:text-indigo-600 transition focus:outline-none focus:ring-2 focus:ring-indigo-500 rounded" href="#dashboard">
      Dashboard
     </a>
     <a class="hover:text-indigo-600 transition focus:outline-none focus:ring-2 focus:ring-indigo-500 rounded" href="#study-rooms">
      Study Rooms
     </a>
     <a class="hover:text-indigo-600 transition focus:outline-none focus:ring-2 focus:ring-indigo-500 rounded" href="#notes-whiteboard">
      Notes &amp; Whiteboard
     </a>
     <a class="hover:text-indigo-600 transition focus:outline-none focus:ring-2 focus:ring-indigo-500 rounded" href="#quizzes">
      Quizzes
     </a>
     <a class="hover:text-indigo-600 transition focus:outline-none focus:ring-2 focus:ring-indigo-500 rounded" href="#gamification">
      Gamification
     </a>
     <a class="hover:text-indigo-600 transition focus:outline-none focus:ring-2 focus:ring-indigo-500 rounded" href="#break-fun">
      Break Time Fun
     </a>
     <a class="hover:text-indigo-600 transition focus:outline-none focus:ring-2 focus:ring-indigo-500 rounded" href="#ai-assistant">
      AI Assistant
     </a>
    </nav>
    <button aria-expanded="false" aria-label="Open menu" class="md:hidden text-gray-700 hover:text-indigo-600 focus:outline-none focus:ring-2 focus:ring-indigo-500 rounded" id="mobile-menu-button">
     <i class="fas fa-bars fa-lg">
     </i>
    </button>
   </div>
   <nav aria-label="Mobile Navigation" class="md:hidden bg-white border-t border-gray-200 hidden" id="mobile-menu">
    <a class="block px-4 py-3 text-gray-700 font-semibold hover:bg-indigo-50 hover:text-indigo-600 focus:outline-none focus:ring-2 focus:ring-indigo-500" href="#dashboard">
     Dashboard
    </a>
    <a class="block px-4 py-3 text-gray-700 font-semibold hover:bg-indigo-50 hover:text-indigo-600 focus:outline-none focus:ring-2 focus:ring-indigo-500" href="#study-rooms">
     Study Rooms
    </a>
    <a class="block px-4 py-3 text-gray-700 font-semibold hover:bg-indigo-50 hover:text-indigo-600 focus:outline-none focus:ring-2 focus:ring-indigo-500" href="#notes-whiteboard">
     Notes &amp; Whiteboard
    </a>
    <a class="block px-4 py-3 text-gray-700 font-semibold hover:bg-indigo-50 hover:text-indigo-600 focus:outline-none focus:ring-2 focus:ring-indigo-500" href="#quizzes">
     Quizzes
    </a>
    <a class="block px-4 py-3 text-gray-700 font-semibold hover:bg-indigo-50 hover:text-indigo-600 focus:outline-none focus:ring-2 focus:ring-indigo-500" href="#gamification">
     Gamification
    </a>
    <a class="block px-4 py-3 text-gray-700 font-semibold hover:bg-indigo-50 hover:text-indigo-600 focus:outline-none focus:ring-2 focus:ring-indigo-500" href="#break-fun">
     Break Time Fun
    </a>
    <a class="block px-4 py-3 text-gray-700 font-semibold hover:bg-indigo-50 hover:text-indigo-600 focus:outline-none focus:ring-2 focus:ring-indigo-500" href="#ai-assistant">
     AI Assistant
    </a>
   </nav>
  </header>
  <main class="flex-grow max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 w-full">
   <!-- Dashboard -->
   <section class="mb-16 max-w-4xl mx-auto bg-white rounded-lg shadow p-6" id="dashboard" tabindex="0">
    <h2 class="text-3xl font-extrabold text-indigo-700 mb-6 text-center">
     Dashboard
    </h2>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
     <div class="bg-indigo-100 rounded-lg p-4 flex flex-col items-center justify-center">
      <i class="fas fa-users fa-3x text-indigo-600 mb-3">
      </i>
      <h3 class="text-xl font-semibold text-indigo-700">
       Active Groups
      </h3>
      <p class="text-3xl font-bold text-indigo-900" id="active-groups-count">
       3
      </p>
     </div>
     <div class="bg-indigo-100 rounded-lg p-4 flex flex-col items-center justify-center">
      <i class="fas fa-fire fa-3x text-indigo-600 mb-3">
      </i>
      <h3 class="text-xl font-semibold text-indigo-700">
       Study Streak
      </h3>
      <p class="text-3xl font-bold text-indigo-900" id="study-streak-count">
       7 days
      </p>
     </div>
     <div class="bg-indigo-100 rounded-lg p-4 flex flex-col items-center justify-center">
      <i class="fas fa-star fa-3x text-indigo-600 mb-3">
      </i>
      <h3 class="text-xl font-semibold text-indigo-700">
       XP Points
      </h3>
      <p class="text-3xl font-bold text-indigo-900" id="xp-points-count">
       1240
      </p>
     </div>
    </div>
   </section>
   <!-- Study Rooms -->
   <section class="mb-16 max-w-5xl mx-auto bg-white rounded-lg shadow p-6" id="study-rooms" tabindex="0">
    <h2 class="text-3xl font-extrabold text-indigo-700 mb-6 text-center">
     Virtual Study Rooms
    </h2>
    <div class="flex flex-col md:flex-row gap-6">
     <div class="md:w-1/2 space-y-4">
      <button class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-3 rounded shadow focus:outline-none focus:ring-2 focus:ring-indigo-500" id="create-room-btn">
       Create New Room
      </button>
      <input class="w-full border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500" id="join-room-code" placeholder="Enter Room Code to Join" type="text"/>
      <button class="w-full bg-indigo-500 hover:bg-indigo-600 text-white font-semibold py-3 rounded shadow focus:outline-none focus:ring-2 focus:ring-indigo-500" id="join-room-btn">
       Join Room
      </button>
      <p class="text-gray-600 text-sm mt-2">
       Rooms support video, audio, chat, and shared Pomodoro timer.
      </p>
     </div>
     <div class="md:w-1/2 bg-gray-100 rounded-lg p-4 flex flex-col items-center justify-center">
      <img alt="Virtual study room video call interface with multiple friends in video windows and a Pomodoro timer" class="rounded-lg shadow-lg w-full object-cover" height="300" loading="lazy" src="https://storage.googleapis.com/a1aa/image/f830341f-5dc8-4c07-563e-2339c1d008af.jpg" width="400"/>
     </div>
    </div>
   </section>
   <!-- Notes & Whiteboard -->
   <section class="mb-16 max-w-5xl mx-auto bg-white rounded-lg shadow p-6" id="notes-whiteboard" tabindex="0">
    <h2 class="text-3xl font-extrabold text-indigo-700 mb-6 text-center">
     Shared Notes &amp; Whiteboard
    </h2>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
     <div>
      <textarea class="w-full h-64 border border-gray-300 rounded p-3 resize-none focus:outline-none focus:ring-2 focus:ring-indigo-500" id="shared-notes" placeholder="Start typing shared notes here..."></textarea>
     </div>
     <div class="bg-gray-100 rounded-lg p-4 flex flex-col items-center justify-center">
      <img alt="Collaborative whiteboard with colorful diagrams and mind maps" class="rounded-lg shadow-lg w-full object-cover" height="300" loading="lazy" src="https://storage.googleapis.com/a1aa/image/d51b1e1e-638a-464f-29df-8f7eb5eab150.jpg" width="400"/>
     </div>
    </div>
   </section>
   <!-- Quizzes -->
   <section class="mb-16 max-w-5xl mx-auto bg-white rounded-lg shadow p-6" id="quizzes" tabindex="0">
    <h2 class="text-3xl font-extrabold text-indigo-700 mb-6 text-center">
     Interactive Quizzes &amp; Flashcards
    </h2>
    <div class="flex flex-col md:flex-row gap-6">
     <div class="md:w-1/2 space-y-4">
      <input class="w-full border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500" id="quiz-question" placeholder="Enter quiz question" type="text"/>
      <input class="w-full border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500" id="quiz-answer" placeholder="Enter correct answer" type="text"/>
      <button class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-3 rounded shadow focus:outline-none focus:ring-2 focus:ring-indigo-500" id="add-quiz-btn">
       Add Quiz Question
      </button>
      <button class="w-full bg-green-600 hover:bg-green-700 text-white font-semibold py-3 rounded shadow focus:outline-none focus:ring-2 focus:ring-green-500" id="start-quiz-btn">
       Start Quiz
      </button>
     </div>
     <div class="md:w-1/2 bg-gray-100 rounded-lg p-4 overflow-y-auto max-h-64">
      <h3 class="text-xl font-semibold mb-3">
       Quiz Questions
      </h3>
      <ul class="list-disc list-inside space-y-2 text-gray-800" id="quiz-list">
      </ul>
     </div>
    </div>
    <div class="mt-8 hidden bg-indigo-50 rounded-lg p-6 text-center" id="quiz-game">
     <h3 class="text-2xl font-bold mb-4" id="quiz-question-display">
     </h3>
     <input class="w-full max-w-md mx-auto border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500" id="quiz-answer-input" placeholder="Your answer" type="text"/>
     <div class="mt-4 space-x-4">
      <button class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-2 px-6 rounded shadow focus:outline-none focus:ring-2 focus:ring-indigo-500" id="submit-answer-btn">
       Submit
      </button>
      <button class="bg-red-600 hover:bg-red-700 text-white font-semibold py-2 px-6 rounded shadow focus:outline-none focus:ring-2 focus:ring-red-500" id="quit-quiz-btn">
       Quit Quiz
      </button>
     </div>
     <p class="mt-4 text-lg font-semibold" id="quiz-feedback">
     </p>
    </div>
   </section>
   <!-- Gamification -->
   <section class="mb-16 max-w-4xl mx-auto bg-white rounded-lg shadow p-6" id="gamification" tabindex="0">
    <h2 class="text-3xl font-extrabold text-indigo-700 mb-6 text-center">
     Gamification
    </h2>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 text-center">
     <div class="bg-indigo-100 rounded-lg p-4">
      <i class="fas fa-trophy fa-3x text-indigo-600 mb-3">
      </i>
      <h3 class="text-xl font-semibold text-indigo-700">
       Badges
      </h3>
      <p class="text-indigo-900 font-bold mt-1" id="badges-earned">
       Focus Master
      </p>
     </div>
     <div class="bg-indigo-100 rounded-lg p-4">
      <i class="fas fa-medal fa-3x text-indigo-600 mb-3">
      </i>
      <h3 class="text-xl font-semibold text-indigo-700">
       Ranks
      </h3>
      <p class="text-indigo-900 font-bold mt-1" id="rank-earned">
       Quiz Champ
      </p>
     </div>
     <div class="bg-indigo-100 rounded-lg p-4">
      <i class="fas fa-chart-line fa-3x text-indigo-600 mb-3">
      </i>
      <h3 class="text-xl font-semibold text-indigo-700">
       Leaderboard
      </h3>
      <ol class="list-decimal list-inside text-indigo-900 font-semibold mt-1" id="leaderboard">
       <li>
        Alice - 1500 XP
       </li>
       <li>
        Bob - 1400 XP
       </li>
       <li>
        Charlie - 1300 XP
       </li>
      </ol>
     </div>
    </div>
   </section>
   <!-- Break Time Fun -->
   <section class="mb-16 max-w-4xl mx-auto bg-white rounded-lg shadow p-6" id="break-fun" tabindex="0">
    <h2 class="text-3xl font-extrabold text-indigo-700 mb-6 text-center">
     Break Time Fun
    </h2>
    <div class="space-y-6">
     <div>
      <h3 class="text-xl font-semibold mb-2">
       Group Poll
      </h3>
      <p class="mb-2">
       What snack are you eating now?
      </p>
      <div class="flex flex-wrap gap-3 justify-center">
       <button class="poll-btn bg-indigo-600 text-white px-4 py-2 rounded shadow hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500" data-poll="Chips">
        Chips
       </button>
       <button class="poll-btn bg-indigo-600 text-white px-4 py-2 rounded shadow hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500" data-poll="Fruit">
        Fruit
       </button>
       <button class="poll-btn bg-indigo-600 text-white px-4 py-2 rounded shadow hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500" data-poll="Chocolate">
        Chocolate
       </button>
       <button class="poll-btn bg-indigo-600 text-white px-4 py-2 rounded shadow hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-500" data-poll="Nothing">
        Nothing
       </button>
      </div>
      <p class="mt-3 text-center font-semibold text-indigo-700" id="poll-result">
      </p>
     </div>
     <div>
      <h3 class="text-xl font-semibold mb-2">
       Mini Trivia
      </h3>
      <p class="mb-2 font-semibold text-gray-800" id="trivia-question">
      </p>
      <input class="w-full max-w-md mx-auto border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500" id="trivia-answer" placeholder="Your answer" type="text"/>
      <div class="mt-3 flex justify-center gap-4">
       <button class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-2 px-6 rounded shadow focus:outline-none focus:ring-2 focus:ring-indigo-500" id="submit-trivia-btn">
        Submit
       </button>
       <button class="bg-gray-300 hover:bg-gray-400 text-gray-800 font-semibold py-2 px-6 rounded shadow focus:outline-none focus:ring-2 focus:ring-gray-400" id="new-trivia-btn">
        New Question
       </button>
      </div>
      <p class="mt-3 text-center font-semibold" id="trivia-feedback">
      </p>
     </div>
    </div>
   </section>
   <!-- AI Assistant -->
   <section class="mb-16 max-w-4xl mx-auto bg-white rounded-lg shadow p-6" id="ai-assistant" tabindex="0">
    <h2 class="text-3xl font-extrabold text-indigo-700 mb-6 text-center">
     AI Assistant
    </h2>
    <div class="flex flex-col max-w-3xl mx-auto">
     <div class="border border-gray-300 rounded p-4 h-64 overflow-y-auto mb-4 bg-indigo-50" id="ai-chat">
     </div>
     <form class="flex gap-2" id="ai-form">
      <input autocomplete="off" class="flex-grow border border-gray-300 rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500" id="ai-input" placeholder="Ask a question or get motivation..." required="" type="text"/>
      <button class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-2 px-4 rounded shadow focus:outline-none focus:ring-2 focus:ring-indigo-500" type="submit">
       Send
      </button>
     </form>
    </div>
   </section>
  </main>
  <footer class="bg-white border-t border-gray-200 py-6 text-center text-gray-600 text-sm">
   © 2024 StudySync. All rights reserved.
  </footer>
  <script>
   // Mobile menu toggle
    const menuButton = document.getElementById("mobile-menu-button");
    const mobileMenu = document.getElementById("mobile-menu");
    menuButton.addEventListener("click", () => {
      const expanded =
        menuButton.getAttribute("aria-expanded") === "true" ? "false" : "true";
      menuButton.setAttribute("aria-expanded", expanded);
      mobileMenu.classList.toggle("hidden");
    });

    // Study Rooms (dummy create/join)
    const createRoomBtn = document.getElementById("create-room-btn");
    const joinRoomBtn = document.getElementById("join-room-btn");
    const joinRoomCodeInput = document.getElementById("join-room-code");

    createRoomBtn.addEventListener("click", () => {
      alert(
        "Room created! Share this code with friends to join: " +
          Math.random().toString(36).substring(2, 8).toUpperCase()
      );
    });

    joinRoomBtn.addEventListener("click", () => {
      const code = joinRoomCodeInput.value.trim();
      if (!code) {
        alert("Please enter a room code to join.");
        return;
      }
      alert("Joining room with code: " + code);
      joinRoomCodeInput.value = "";
    });

    // Shared Notes (simple localStorage sync)
    const sharedNotes = document.getElementById("shared-notes");
    const NOTES_KEY = "studysync-shared-notes";

    // Load saved notes
    sharedNotes.value = localStorage.getItem(NOTES_KEY) || "";

    sharedNotes.addEventListener("input", () => {
      localStorage.setItem(NOTES_KEY, sharedNotes.value);
    });

    // Quizzes
    const quizList = document.getElementById("quiz-list");
    const quizQuestionInput = document.getElementById("quiz-question");
    const quizAnswerInput = document.getElementById("quiz-answer");
    const addQuizBtn = document.getElementById("add-quiz-btn");
    const startQuizBtn = document.getElementById("start-quiz-btn");
    const quizGame = document.getElementById("quiz-game");
    const quizQuestionDisplay = document.getElementById("quiz-question-display");
    const quizAnswerInputGame = document.getElementById("quiz-answer-input");
    const submitAnswerBtn = document.getElementById("submit-answer-btn");
    const quitQuizBtn = document.getElementById("quit-quiz-btn");
    const quizFeedback = document.getElementById("quiz-feedback");

    let quizzes = [];
    let currentQuizIndex = 0;
    let score = 0;

    function renderQuizList() {
      quizList.innerHTML = "";
      quizzes.forEach((q, i) => {
        const li = document.createElement("li");
        li.textContent = `${i + 1}. ${q.question}`;
        quizList.appendChild(li);
      });
    }

    addQuizBtn.addEventListener("click", () => {
      const question = quizQuestionInput.value.trim();
      const answer = quizAnswerInput.value.trim();
      if (!question || !answer) {
        alert("Please enter both question and answer.");
        return;
      }
      quizzes.push({ question, answer });
      renderQuizList();
      quizQuestionInput.value = "";
      quizAnswerInput.value = "";
    });

    startQuizBtn.addEventListener("click", () => {
      if (quizzes.length === 0) {
        alert("Add at least one quiz question to start.");
        return;
      }
      currentQuizIndex = 0;
      score = 0;
      quizGame.classList.remove("hidden");
      startQuizBtn.disabled = true;
      addQuizBtn.disabled = true;
      quizQuestionInput.disabled = true;
      quizAnswerInput.disabled = true;
      showCurrentQuiz();
    });

    function showCurrentQuiz() {
      quizFeedback.textContent = "";
      quizAnswerInputGame.value = "";
      quizQuestionDisplay.textContent = quizzes[currentQuizIndex].question;
      quizAnswerInputGame.focus();
    }

    submitAnswerBtn.addEventListener("click", () => {
      const userAnswer = quizAnswerInputGame.value.trim().toLowerCase();
      if (!userAnswer) {
        alert("Please enter your answer.");
        return;
      }
      const correctAnswer = quizzes[currentQuizIndex].answer.toLowerCase();
      if (userAnswer === correctAnswer) {
        quizFeedback.textContent = "Correct! 🎉";
        score++;
      } else {
        quizFeedback.textContent = `Wrong! Correct answer: ${quizzes[currentQuizIndex].answer}`;
      }
      currentQuizIndex++;
      if (currentQuizIndex < quizzes.length) {
        setTimeout(showCurrentQuiz, 1500);
      } else {
        setTimeout(() => {
          alert(`Quiz finished! Your score: ${score} / ${quizzes.length}`);
          quizGame.classList.add("hidden");
          startQuizBtn.disabled = false;
          addQuizBtn.disabled = false;
          quizQuestionInput.disabled = false;
          quizAnswerInput.disabled = false;
          quizFeedback.textContent = "";
        }, 1500);
      }
    });

    quitQuizBtn.addEventListener("click", () => {
      if (
        confirm(
          "Are you sure you want to quit the quiz? Your progress will be lost."
        )
      ) {
        quizGame.classList.add("hidden");
        startQuizBtn.disabled = false;
        addQuizBtn.disabled = false;
        quizQuestionInput.disabled = false;
        quizAnswerInput.disabled = false;
        quizFeedback.textContent = "";
      }
    });

    // Break Time Fun - Poll
    const pollButtons = document.querySelectorAll(".poll-btn");
    const pollResult = document.getElementById("poll-result");
    const pollVotes = { Chips: 0, Fruit: 0, Chocolate: 0, Nothing: 0 };

    pollButtons.forEach((btn) => {
      btn.addEventListener("click", () => {
        const choice = btn.getAttribute("data-poll");
        pollVotes[choice]++;
        updatePollResult();
      });
    });

    function updatePollResult() {
      const totalVotes = Object.values(pollVotes).reduce(
        (a, b) => a + b,
        0
      );
      if (totalVotes === 0) {
        pollResult.textContent = "";
        return;
      }
      let resultText = "Poll Results: ";
      for (const [key, value] of Object.entries(pollVotes)) {
        const percent = ((value / totalVotes) * 100).toFixed(0);
        resultText += `${key} ${percent}%  `;
      }
      pollResult.textContent = resultText;
    }

    // Break Time Fun - Mini Trivia
    const triviaQuestions = [
      {
        question: "What is the capital of France?",
        answer: "Paris",
      },
      {
        question: "What is 5 + 7?",
        answer: "12",
      },
      {
        question: "Who wrote 'Romeo and Juliet'?",
        answer: "Shakespeare",
      },
      {
        question: "What planet is known as the Red Planet?",
        answer: "Mars",
      },
      {
        question: "What is the boiling point of water in Celsius?",
        answer: "100",
      },
    ];

    const triviaQuestionEl = document.getElementById("trivia-question");
    const triviaAnswerInput = document.getElementById("trivia-answer");
    const submitTriviaBtn = document.getElementById("submit-trivia-btn");
    const newTriviaBtn = document.getElementById("new-trivia-btn");
    const triviaFeedback = document.getElementById("trivia-feedback");

    let currentTriviaIndex = 0;

    function showTriviaQuestion() {
      currentTriviaIndex = Math.floor(Math.random() * triviaQuestions.length);
      triviaQuestionEl.textContent = triviaQuestions[currentTriviaIndex].question;
      triviaAnswerInput.value = "";
      triviaFeedback.textContent = "";
      triviaAnswerInput.focus();
    }

    submitTriviaBtn.addEventListener("click", () => {
      const userAnswer = triviaAnswerInput.value.trim().toLowerCase();
      if (!userAnswer) {
        alert("Please enter your answer.");
        return;
      }
      const correctAnswer = triviaQuestions[currentTriviaIndex].answer.toLowerCase();
      if (userAnswer === correctAnswer) {
        triviaFeedback.textContent = "Correct! 🎉";
        triviaFeedback.classList.remove("text-red-600");
        triviaFeedback.classList.add("text-green-600");
      } else {
        triviaFeedback.textContent = `Wrong! Correct answer: ${triviaQuestions[currentTriviaIndex].answer}`;
        triviaFeedback.classList.remove("text-green-600");
        triviaFeedback.classList.add("text-red-600");
      }
    });

    newTriviaBtn.addEventListener("click", () => {
      showTriviaQuestion();
    });

    showTriviaQuestion();

    // AI Assistant (simple simulated chatbot)
    const aiChat = document.getElementById("ai-chat");
    const aiForm = document.getElementById("ai-form");
    const aiInput = document.getElementById("ai-input");

    const motivationalQuotes = [
      "Keep going, you're doing great!",
      "Every study session counts!",
      "Focus and success will follow.",
      "Believe in yourself and all that you are.",
      "Small steps lead to big achievements.",
    ];

    function appendMessage(sender, text) {
      const msgDiv = document.createElement("div");
      msgDiv.className =
        sender === "user"
          ? "text-right mb-2"
          : "text-left mb-2 text-indigo-700 font-semibold";
      msgDiv.textContent = (sender === "user" ? "You: " : "AI: ") + text;
      aiChat.appendChild(msgDiv);
      aiChat.scrollTop = aiChat.scrollHeight;
    }

    aiForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const question = aiInput.value.trim();
      if (!question) return;
      appendMessage("user", question);
      aiInput.value = "";
      // Simulate AI response with delay
      setTimeout(() => {
        let response = "";
        const qLower = question.toLowerCase();
        if (
          qLower.includes("motivate") ||
          qLower.includes("encourage") ||
          qLower.includes("quote")
        ) {
          response =
            motivationalQuotes[
              Math.floor(Math.random() * motivationalQuotes.length)
            ];
        } else if (
          qLower.includes("help") ||
          qLower.includes("explain") ||
          qLower.includes("doubt")
        ) {
          response =
            "I'm here to help! Please ask your specific question or topic.";
        } else {
          response =
            "Sorry, I can only provide motivational quotes or help with study doubts right now.";
        }
        appendMessage("ai", response);
      }, 1000);
    });
  </script>
 </body>
</html>
