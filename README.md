<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Jarvis AI</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body{
  background:black;
  color:#00eaff;
  text-align:center;
  font-family:Orbitron, Arial;
}
button{
  margin-top:30px;
  padding:15px 40px;
  border-radius:50px;
  border:none;
  background:#00eaff;
  font-size:18px;
}
#status{
  margin-top:20px;
}
</style>
</head>

<body>

<h1>🤖 JARVIS</h1>
<p>Say <b>"Hey Jarvis"</b></p>
<button onclick="start()">Activate</button>
<div id="status"></div>

<script>
const status = document.getElementById("status");

function speak(text){
  const s = new SpeechSynthesisUtterance(text);
  s.lang = "hi-IN";
  window.speechSynthesis.speak(s);
}

const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
const recognition = new SpeechRecognition();
recognition.lang = "hi-IN";
recognition.continuous = true;

function start(){
  speak("Jarvis activated");
  recognition.start();
  status.innerHTML="🎧 Listening...";
}

recognition.onresult = (e)=>{
  let cmd = e.results[e.results.length-1][0].transcript.toLowerCase();
  status.innerHTML="You: "+cmd;

  if(cmd.includes("hey jarvis")){
    speak("हाँ सर, बोलिए");
  }
  else if(cmd.includes("youtube")){
    speak("यूट्यूब खोल रहा हूँ");
    window.open("https://youtube.com","_blank");
  }
  else if(cmd.includes("time")){
    speak(new Date().toLocaleTimeString("hi-IN"));
  }
  else{
    speak("यह कमांड ऑफलाइन मोड में उपलब्ध नहीं है");
  }
}
</script>

</body>
</html>
