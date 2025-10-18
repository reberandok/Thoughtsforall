<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Thoughtsforall</title>
  <style>
    body {
      font-family: "Poppins", sans-serif;
      background: linear-gradient(135deg, #e3f2fd, #f8bbd0);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      margin: 0;
    }
    h1 {
      font-size: 2.5rem;
      margin-bottom: 10px;
      color: #333;
    }
    p {
      color: #555;
      margin-bottom: 20px;
      text-align: center;
    }
    textarea {
      width: 90%;
      max-width: 600px;
      height: 150px;
      padding: 10px;
      font-size: 1rem;
      border-radius: 10px;
      border: 1px solid #ccc;
      resize: none;
    }
    button {
      margin: 10px;
      padding: 10px 20px;
      font-size: 1rem;
      border: none;
      border-radius: 10px;
      background: #1976d2;
      color: white;
      cursor: pointer;
      transition: 0.2s;
    }
    button:hover {
      background: #0d47a1;
    }
    .message {
      margin-top: 15px;
      font-size: 1rem;
      color: #333;
    }
    .premium-box {
      position: absolute;
      top: 10px;
      right: 10px;
    }
    .saved {
      margin-top: 30px;
      width: 90%;
      max-width: 600px;
      background: white;
      border-radius: 10px;
      padding: 10px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.2);
    }
    .saved h2 {
      margin-top: 0;
    }
    .tip {
      color: #1b5e20;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <div class="premium-box">
    <button id="togglePremium">Activate Premium</button>
  </div>

  <h1>Thoughtsforall</h1>
  <p>Write what’s on your mind — let it go, or keep it if you’re Premium.</p>

  <textarea id="thought" placeholder="Type your thoughts here..."></textarea>
  <div>
    <button id="submitBtn">Send</button>
  </div>

  <div class="message" id="message"></div>

  <div class="saved" id="savedSection" style="display:none;">
    <h2>Your Saved Thoughts</h2>
    <ul id="savedList"></ul>
  </div>

  <script>
    const thought = document.getElementById("thought");
    const message = document.getElementById("message");
    const savedSection = document.getElementById("savedSection");
    const savedList = document.getElementById("savedList");
    const togglePremium = document.getElementById("togglePremium");

    let isPremium = localStorage.getItem("premium") === "true";
    updatePremiumUI();

    function updatePremiumUI() {
      if (isPremium) {
        togglePremium.innerText = "Premium: ON";
        savedSection.style.display = "block";
        loadSaved();
      } else {
        togglePremium.innerText = "Activate Premium";
        savedSection.style.display = "none";
      }
    }

    togglePremium.addEventListener("click", () => {
      isPremium = !isPremium;
      localStorage.setItem("premium", isPremium);
      updatePremiumUI();
    });

    document.getElementById("submitBtn").addEventListener("click", () => {
      const text = thought.value.trim();
      if (!text) {
        message.innerText = "Please write something first!";
        return;
      }

      if (isPremium) {
        const saved = JSON.parse(localStorage.getItem("thoughts") || "[]");
        saved.push(text);
        localStorage.setItem("thoughts", JSON.stringify(saved));
        message.innerHTML = "✅ Thought saved! <span class='tip'>You earned a tip 💡</span>";
        loadSaved();
      } else {
        message.innerText = "🕊️ Your thought has been released and deleted.";
      }

      thought.value = "";
    });

    function loadSaved() {
      const saved = JSON.parse(localStorage.getItem("thoughts") || "[]");
      savedList.innerHTML = "";
      saved.forEach((t) => {
        const li = document.createElement("li");
        li.textContent = t;
        savedList.appendChild(li);
      });
    }
  </script>
</body>
</html>
