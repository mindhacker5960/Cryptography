<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Cryptography — Quiz</title>
<style>
:root{
  color-scheme:dark;
  --bg:#0b0b0c;
  --row:#141415;
  --row-hover:#1b1b1d;
  --line:#262628;
  --text:#f4f4f5;
  --muted:#8e8e93;
  --blue:#3b82f6;
  --blue-bg:rgba(59,130,246,.12);
  --green:#22c55e;
  --green-bg:rgba(34,197,94,.12);
  --red:#ef4444;
  --red-bg:rgba(239,68,68,.12);
}
*{box-sizing:border-box}
html,body{min-height:100%}
body{
  margin:0;background:var(--bg);color:var(--text);
  font:16px/1.6 ui-sans-serif,-apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
  -webkit-font-smoothing:antialiased;
}
.progress{position:fixed;top:0;left:0;right:0;height:3px;background:transparent;z-index:10}
.bar{height:100%;width:0;background:var(--blue);transition:width .3s ease}

main{max-width:680px;margin:0 auto;padding:56px 20px 120px}
.eyebrow{display:flex;justify-content:space-between;align-items:center;
  font-size:.85rem;color:var(--muted);margin-bottom:14px}
.eyebrow b{color:var(--text);font-weight:600}
.qtext{font-size:1.45rem;font-weight:600;line-height:1.4;letter-spacing:-.01em;margin:0 0 26px}

.options{display:flex;flex-direction:column;gap:10px}
.option{
  display:flex;align-items:center;gap:14px;width:100%;
  background:var(--row);color:var(--text);text-align:left;font:inherit;
  border:1.5px solid var(--line);border-radius:14px;padding:15px 16px;
  cursor:pointer;transition:background .12s,border-color .12s;
}
.option:hover:not(:disabled){background:var(--row-hover)}
.option:disabled{cursor:default}
.radio{
  flex:none;width:22px;height:22px;border-radius:50%;
  border:1.5px solid #4a4a4e;display:flex;align-items:center;justify-content:center;
  font-size:.78rem;font-weight:700;color:transparent;transition:all .12s;
}
.otext{flex:1}
.option.selected{border-color:var(--blue);background:var(--blue-bg)}
.option.selected .radio{border-color:var(--blue);background:var(--blue);box-shadow:inset 0 0 0 4px var(--bg)}
.option.correct{border-color:var(--green);background:var(--green-bg)}
.option.correct .radio{border-color:var(--green);background:var(--green);color:#04130a;box-shadow:none}
.option.wrong{border-color:var(--red);background:var(--red-bg)}
.option.wrong .radio{border-color:var(--red);background:var(--red);color:#fff;box-shadow:none}
.option.dim{opacity:.45}

.explain{display:none;margin-top:22px;padding-left:14px;border-left:3px solid var(--line)}
.explain.show{display:block}
.explain.ok{border-color:var(--green)}
.explain.no{border-color:var(--red)}
.verdict{font-weight:600;margin-bottom:2px}
.explain.ok .verdict{color:var(--green)}
.explain.no .verdict{color:var(--red)}
.explain .muted{color:#b8b8bd}

.footer{
  position:fixed;left:0;right:0;bottom:0;padding:16px 20px 22px;
  background:linear-gradient(to top,var(--bg) 70%,transparent);
}
.footer .inner{max-width:680px;margin:0 auto;display:flex;justify-content:flex-end}
.btn{
  font:inherit;font-weight:600;border:0;border-radius:999px;
  padding:12px 26px;cursor:pointer;transition:opacity .12s,background .12s;
}
.btn.primary{background:#f4f4f5;color:#0b0b0c}
.btn.primary:hover:not(:disabled){background:#fff}
.btn.primary:disabled{background:#2a2a2d;color:#6b6b70;cursor:not-allowed}
.btn.ghost{background:transparent;color:var(--text);border:1px solid var(--line)}

.score{font-size:3.4rem;font-weight:700;letter-spacing:-.02em;margin:0 0 4px}
.review{margin-top:26px;border-top:1px solid var(--line)}
.review .r{display:flex;gap:12px;align-items:flex-start;padding:14px 0;border-bottom:1px solid var(--line)}
.review .mk{flex:none;width:22px;height:22px;border-radius:50%;display:flex;align-items:center;
  justify-content:center;font-size:.75rem;font-weight:700}
.review .mk.ok{background:var(--green);color:#04130a}
.review .mk.no{background:var(--red);color:#fff}
.review .rq{font-size:.95rem}
.review .ra{font-size:.85rem;color:var(--muted)}

@media(max-width:520px){
  main{padding-top:40px}
  .qtext{font-size:1.25rem}
  .btn{width:100%}
}
</style>
</head>
<body>
<div class="progress"><div class="bar" id="bar"></div></div>
<main id="app"></main>
<div class="footer"><div class="inner" id="footer"></div></div>

<script>
(function(){
  var QUESTIONS = [
    {
      q: "You want to send HELLO securely. What is HELLO before encryption?",
      options: ["Ciphertext", "Plaintext", "Key"],
      answer: 1,
      explain: "HELLO original message hai. Encryption se pehle jo readable message hota hai, use plaintext kehte hain."
    },
    {
      q: "After encryption, what do we call the transformed message?",
      options: ["Plaintext", "Key", "Ciphertext"],
      answer: 2,
      explain: "Encryption ke baad jo transformed message milta hai, use ciphertext kehte hain."
    },
    {
      q: "What is the purpose of decryption?",
      options: ["Recover the original message", "Create a new key", "Delete the message"],
      answer: 0,
      explain: "Decryption ka purpose ciphertext ko wapas original plaintext mein convert karna hai."
    },
    {
      q: "What role does a key play?",
      options: ["It is the original message", "It controls the cryptographic operation", "It is always the ciphertext"],
      answer: 1,
      explain: "Key ek information/value hoti hai jo cryptographic algorithm ke operation ko control karti hai."
    }
  ];

  var app = document.getElementById("app");
  var footer = document.getElementById("footer");
  var bar = document.getElementById("bar");

  var current = 0, picks = [], selected = null, checked = false, btns = [], primary = null;

  function el(tag, cls, text){
    var n = document.createElement(tag);
    if(cls) n.className = cls;
    if(text !== undefined) n.textContent = text;
    return n;
  }
  function setBar(n){ bar.style.width = (n / QUESTIONS.length * 100) + "%"; }

  function render(){
    var d = QUESTIONS[current];
    selected = null; checked = false; btns = [];
    app.innerHTML = ""; footer.innerHTML = "";
    setBar(current);

    var eb = el("div","eyebrow");
    var l = el("span"); l.innerHTML = "Question <b>" + (current + 1) + "</b> of " + QUESTIONS.length;
    eb.appendChild(l); eb.appendChild(el("span","","Cryptography"));
    app.appendChild(eb);
    app.appendChild(el("h2","qtext",d.q));

    var opts = el("div","options");
    opts.setAttribute("role","radiogroup");
    d.options.forEach(function(t, i){
      var b = el("button","option");
      b.type = "button";
      b.setAttribute("role","radio");
      b.appendChild(el("span","radio",""));
      b.appendChild(el("span","otext",t));
      b.addEventListener("click", function(){ select(i); });
      opts.appendChild(b); btns.push(b);
    });
    app.appendChild(opts);

    var ex = el("div","explain"); ex.setAttribute("aria-live","polite");
    app.appendChild(ex);

    primary = el("button","btn primary","Check answer");
    primary.type = "button";
    primary.disabled = true;
    primary.addEventListener("click", onPrimary);
    footer.appendChild(primary);
  }

  function select(i){
    if(checked) return;
    selected = i;
    btns.forEach(function(b, idx){
      b.classList.toggle("selected", idx === i);
      b.setAttribute("aria-checked", idx === i ? "true" : "false");
    });
    primary.disabled = false;
  }

  function onPrimary(){
    if(!checked){ check(); }
    else if(current < QUESTIONS.length - 1){ current++; render(); }
    else { result(); }
  }

  function check(){
    if(selected === null) return;
    checked = true;
    var d = QUESTIONS[current];
    picks[current] = selected;
    var ok = selected === d.answer;

    btns.forEach(function(b, idx){
      b.disabled = true;
      b.classList.remove("selected");
      var r = b.querySelector(".radio");
      if(idx === d.answer){ b.classList.add("correct"); r.textContent = "✓"; }
      else if(idx === selected){ b.classList.add("wrong"); r.textContent = "✕"; }
      else { b.classList.add("dim"); }
    });

    var ex = app.querySelector(".explain");
    ex.className = "explain show " + (ok ? "ok" : "no");
    ex.innerHTML = "";
    ex.appendChild(el("div","verdict", ok ? "Correct" : "Incorrect — sahi answer: " + d.options[d.answer]));
    ex.appendChild(el("div","muted", d.explain));

    primary.textContent = current === QUESTIONS.length - 1 ? "See result" : "Next";
    setBar(current + 1);
    ex.scrollIntoView({behavior:"smooth",block:"nearest"});
  }

  function result(){
    var score = 0;
    QUESTIONS.forEach(function(d,i){ if(picks[i] === d.answer) score++; });
    var n = QUESTIONS.length;
    app.innerHTML = ""; footer.innerHTML = "";
    setBar(n);

    app.appendChild(el("div","eyebrow","Your result"));
    app.appendChild(el("div","score", score + " / " + n));
    app.appendChild(el("h2","qtext",
      score === n ? "Perfect! Saare answers correct."
      : score >= n/2 ? "Achha attempt. Neeche review dekh lo."
      : "Ek baar in terms ko revise karte hain."));

    var rv = el("div","review");
    QUESTIONS.forEach(function(d,i){
      var ok = picks[i] === d.answer;
      var row = el("div","r");
      row.appendChild(el("span","mk " + (ok ? "ok" : "no"), ok ? "✓" : "✕"));
      var box = el("div");
      box.appendChild(el("div","rq", d.q));
      box.appendChild(el("div","ra", ok ? "Your answer: " + d.options[picks[i]]
        : "Your answer: " + d.options[picks[i]] + "  ·  Correct: " + d.options[d.answer]));
      row.appendChild(box);
      rv.appendChild(row);
    });
    app.appendChild(rv);

    var again = el("button","btn primary","Try again");
    again.type = "button";
    again.addEventListener("click", function(){ current = 0; picks = []; render(); window.scrollTo(0,0); });
    footer.appendChild(again);
  }

  document.addEventListener("keydown", function(e){
    var k = e.key;
    if(!btns.length) return;
    if(!checked && /^[1-9]$/.test(k)){ var i = parseInt(k,10) - 1; if(i < btns.length) select(i); }
    else if(!checked && /^[a-c]$/i.test(k)){ var j = k.toLowerCase().charCodeAt(0) - 97; if(j < btns.length) select(j); }
    else if(k === "Enter" && primary && !primary.disabled){ e.preventDefault(); onPrimary(); }
  });

  render();
})();
</script>
</body>
</html>
