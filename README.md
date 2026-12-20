<!DOCTYPE html>
<html>
<body style="background:#06121f;color:#5fd4ff;text-align:center;font-family:Arial;padding-top:80px">
<h1>JARVIS</h1>
<button id="b" style="font-size:24px;padding:20px">🎤 Talk</button>
<p id="t" style="font-size:20px">Press the button and speak</p>
<script>
const t = document.getElementById("t");
function say(words) {
  t.textContent = words;
  speechSynthesis.speak(new SpeechSynthesisUtterance(words));
}
function answer(q) {
  if (q.includes("hello")) say("Hello Khan. How can I help?");
     else if (q.includes("duct") || q.includes("duck")) {
    const pricePerPound = ; // change this number
    const n = q.replace(/,/g, "").match(/\d+(\.\d+)?/);
    if (n) say(n[0] + " pounds of duct is about " + (n[0] * pricePerPound).toLocaleString() + " dollars");
    else say("Tell me how many pounds");
  } 
  else if (q.includes("time")) say("It is " + new Date().toLocaleTimeString());
  else if (q.includes("date")) say("Today is " + new Date().toDateString());
  else if (q.includes("youtube")) { say("Opening YouTube"); location.href = "https://www.youtube.com"; }
  else say("You said: " + q + ". I have not learned that yet.");
}
document.getElementById("b").onclick = () => {
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (!SR) { say("Please open me in Google Chrome"); return; }
  const ears = new SR();
  ears.lang = "en-CA";
  ears.onresult = e => answer(e.results[0][0].transcript.toLowerCase());
  ears.onerror = e => { t.textContent = "Problem: " + e.error; };
  ears.start();
  t.textContent = "Listening...";
};
</script>
</body>
</html>
