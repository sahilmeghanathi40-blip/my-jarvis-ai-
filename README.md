index,html# my-jarvis-ai-
!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My JARVIS AI</title>
<style>
body {
  background: #050b1b;
  color: #00d9ff;
  font-family: Arial;
  text-align: center;
  padding: 25px 12px;
}
h1 {
  margin-top: 45px;
  letter-spacing: 5px;
  text-shadow: 0 0 15px #00d9ff;
}
#mic {
  width: 145px;
  height: 145px;
  border-radius: 50%;
  border: 3px solid #00d9ff;
  background: #071b35;
  color: white;
  font-size: 48px;
  margin: 45px auto 20px;
  box-shadow: 0 0 30px #007bff;
}
#mic:active { background: #005577; }
#status { color: #fff; margin: 20px; }
#reply {
  color: white;
  background: #10213a;
  border-radius: 12px;
  padding: 18px;
  min-height: 60px;
  margin-top: 25px;
}
</style>
</head>
<body>

<h1>J.A.R.V.I.S</h1>
<p>YOUR PERSONAL AI ASSISTANT</p>

<button id="mic">🎙️</button>

<p id="status">Press microphone to talk</p>
<div id="reply">Hello! I am JARVIS. How can I help?</div>

<script>
const statusText = document.getElementById("status");
const reply = document.getElementById("reply");
const mic = document.getElementById("mic");

const SpeechRecognition =
  window.SpeechRecognition ||
  window.webkitSpeechRecognition;

function speak(text) {
  speechSynthesis.cancel();
  const voice = new SpeechSynthesisUtterance(text);
  voice.lang = "hi-IN";
  speechSynthesis.speak(voice);
}

function answer(question) {
  const q = question.toLowerCase();
  let response;

  if (q.includes("time") || q.includes("samay")) {
    response = "Abhi samay hai " +
      new Date().toLocaleTimeString("en-IN");
  } else if (q.includes("date") || q.includes("tarikh")) {
    response = "Aaj ki date hai " +
      new Date().toLocaleDateString("en-IN");
  } else if (q.includes("hello") || q.includes("namaste")) {
    response = "Hello Sir! Main JARVIS hoon. Kaise madad karun?";
  } else if (q.includes("your name") || q.includes("naam")) {
    response = "Mera naam JARVIS hai!";
  } else {
    response = "Sir, maine aapki baat suni: " +
      question + ". AI connection abhi setup karna baaki hai.";
  }

  reply.innerText = response;
  speak(response);
}

if (SpeechRecognition) {
  const recognition = new SpeechRecognition();
  recognition.lang = "hi-IN";
  recognition.interimResults = false;

  mic.onclick = () => {
    recognition.start();
    statusText.innerText = "Listening...";
  };

  recognition.onresult = (event) => {
    const question = event.results[0][0].transcript;
    statusText.innerText = "You said: " + question;
    answer(question);
  };

  recognition.onerror = () => {
    statusText.innerText = "Mic error. Please try again.";
  };

  recognition.onend = () => {
    mic.innerText = "🎙️";
  };

} else {
  statusText.innerText =
    "Speech recognition is not supported in this browser.";
  mic.disabled = true;
}
</script>
</body>
</html>
