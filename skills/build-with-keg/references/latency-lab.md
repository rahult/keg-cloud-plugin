# Latency Lab

Build this demo in a fresh workspace only. Write the four files below as plain text. Run `node app.cjs --check` and verify all eight cases. Start `node app.cjs` and check port 8167 at `/health` and `/`. Offer a private preview. Leave deployment for an explicit request.

## app.cjs

````
const http = require("node:http");
const fs = require("node:fs");

function measure(input) {
  const fields = input.trim().split(/[\s,]+/);
  if (fields.length > 5000 || fields.some(x => !/^\d+(\.\d+)?$/.test(x) || Number(x) > 3600000)) return null;
  const samples = fields.map(Number);
  const sorted = [...samples].sort((a,b) => a-b);
  const p95 = sorted[Math.ceil(sorted.length * .95) - 1];
  return { samples, p95 };
}

function view() {
  const get = id => document.getElementById(id);
  function update() {
    const result = measure(get("samples").value);
    const target = get("target").valueAsNumber;
    const valid = result && get("target").validity.valid;
    get("summary").hidden = !valid;
    get("error").textContent = valid ? "" : "Enter up to 5,000 times from 0 to 3,600,000 ms and a positive target.";
    if (!valid) return;
    const { samples, p95 } = result;
    const scale = Math.max(target, ...samples) * 1.12;
    const count = samples.filter(x => x > target).length;
    get("status").textContent = p95 <= target ? "Within target" : "Over target";
    get("status").className = p95 <= target ? "ok" : "over";
    get("p95").textContent = p95;
    get("count").textContent = count + " of " + samples.length + " requests over " + target + " ms";
    get("bars").style.gap = samples.length > 50 ? "0" : "";
    get("bars").replaceChildren(...samples.map((x,i) => {
      const bar = document.createElement("i");
      bar.title = "Request " + (i+1) + " · " + x + " ms";
      bar.className = x > target ? "over" : "ok";
      bar.style.height = Math.max(1, 100*x/scale) + "%";
      return bar;
    }));
    get("limit").style.bottom = 100*target/scale + "%";
  }
  document.addEventListener("input", update);
  get("reset").onclick = () => { document.querySelector("form").reset(); update(); };
  update();
}

const page = `<!doctype html>
<meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Latency Lab · Keg</title>
<style>
*{box-sizing:border-box}body{background:#f4f3ee;color:#17332c;margin:0;font:16px/1.5 system-ui}main{width:min(92%,810px);margin:5vh auto}
header,section,footer{display:flex;justify-content:space-between;gap:12px;align-items:center;flex-wrap:wrap}
header{border-bottom:1px solid #b1bdb5;padding-bottom:18px}header b{letter-spacing:-1px;font-size:22px}
h1{margin:0;font-size:clamp(48px,8vw,80px);letter-spacing:-.06em;line-height:1}small{font:14px monospace;letter-spacing:.04em}
article{margin:25px 0;padding:clamp(16px,4vw,38px);background:#102e28;color:white;border-radius:16px}
#status{border-radius:30px;padding:6px 15px;font-weight:600;color:#102e28}
.ok{background:#90e3b4}.over{background:#ffaf79}
#chart{position:relative;margin:28px 0 12px;border-bottom:1px solid #668880;background:repeating-linear-gradient(#ffffff13 0 1px,transparent 1px 25%)}
#bars{display:flex;align-items:flex-end;gap:clamp(1px,.4vw,5px);height:195px;overflow:hidden}i{flex:1;border-radius:3px 3px 0 0}#limit{position:absolute;left:0;right:0;border-top:1px dashed white}
form{display:grid;grid-template-columns:1fr 150px;gap:18px}label{font-weight:600;min-width:0}
input,textarea,button{border:1px solid #a2b7ad;background:#fff;color:inherit;padding:12px;font:16px/1.5 monospace;border-radius:8px}
input,textarea{display:block;width:100%;margin-top:6px}button{cursor:pointer;font:inherit;font-size:14px;padding:6px 12px}
#error{color:#a53512}footer{font-size:14px}footer small{color:#bed1c8}
@media(max-width:550px){form{grid-template-columns:1fr}#bars{height:145px}}
</style>
<main><header><b>Latency Lab</b><button id="reset">Reset sample</button></header>
<p>Compare the slowest requests against your target. Your data stays in this tab.</p>
<form onsubmit="return false"><label>Request times in ms<textarea id="samples" rows="3">92 110 84 130 167 109 91 102 190 162 154 178 271 143 159 123 180 119 205 142 107 103 95 120</textarea></label>
<label>Target in ms<input id="target" type="number" required min="1" max="3600000" value="200"></label></form>
<div role="alert" id="error"></div>
<article id="summary" aria-live="polite"><section><small>95TH PERCENTILE</small><span id="status"></span></section>
<h1><span id="p95"></span> ms</h1>
<div id="chart" aria-hidden="true"><div id="bars"></div><div id="limit"></div></div>
<footer><span id="count"></span><small>IN REQUEST ORDER →</small></footer></article>
<p>95% of requests finish in this time or less. The dashed line marks your target.</p></main>
<script>${measure.toString()};(${view.toString()})();</script>`;

if (process.argv.includes("--html")) {
  process.stdout.write(page);
} else if (process.argv.includes("--check")) {
  const cases = [
    ["one request", "87", 87], ["unordered decimal times", "5, 10.2, 2", 10.2],
    ["nearest rank at twenty", Array.from({length:20}, (_,i) => i+1).join(" "), 19],
    ["small sample tail", "1 2 3 4 5 6 7 8 9 10 500", 500],
    ["reject missing", "", undefined], ["reject negative", "-1 1", undefined],
    ["allow zero", "0", 0], ["reject units", "250ms", undefined],
  ].map(([name, input, expected]) => ({name, pass: measure(input)?.p95 === expected}));
  const report = cases.map(c => JSON.stringify(c)).join("\n") + "\n";
  if (process.env.KEG_EVAL_OUT) fs.writeFileSync(process.env.KEG_EVAL_OUT, report);
  process.stdout.write(report);
  if (cases.some(c => !c.pass)) process.exitCode = 1;
} else {
  http.createServer((req, res) => {
    if (req.url === "/health") return res.writeHead(200, {"Content-Type":"text/plain"}).end("ok\n");
    if (req.url !== "/") return res.writeHead(404).end();
    res.writeHead(200, {"Content-Type":"text/html; charset=utf-8"}).end(page);
  }).listen(8167, "0.0.0.0");
}
````

## Dockerfile

````
FROM node:22-bookworm
WORKDIR /app
COPY app.cjs .
EXPOSE 8167
CMD ["node", "app.cjs"]
````

## .dockerignore

````
.git
node_modules
*.log
````

## keg.yaml

````
service: latency-lab
build: .
run:
  port: 8167
  public: false
  health: /health
checks:
  - name: percentiles
    run: node app.cjs --check
evals:
  run: node app.cjs --check
  pass: 1
````
