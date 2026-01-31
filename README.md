<!DOCTYPE html>
<html lang="no">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Elg Mørning Prototype</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
body { font-family: -apple-system; padding: 15px; }
input, select, button { width: 100%; padding: 10px; margin: 5px 0; font-size: 16px; }
button { background:#2c5f2d; color:white; border:none; border-radius:6px; }
.warning { color: darkred; font-weight: bold; }
.good { color: darkgreen; font-weight: bold; }
.small { font-size:14px; }
table { width:100%; border-collapse:collapse; margin-top:10px; }
td, th { border-bottom:1px solid #ccc; padding:5px; text-align:right; }
td:first-child, th:first-child { text-align:left; }
</style>
</head>
<body>
<h2>🦌 Elg Mørning Prototype</h2>

<input id="sted" placeholder="Sted (tettsted/fjell)">
<input type="date" id="startdato">
<select id="dyr">
  <option value="40">Elg (40 døgngrader)</option>
  <option value="35">Hjort (35 døgngrader)</option>
  <option value="35">Rein (35 døgngrader)</option>
</select>

<button onclick="beOmVarselTillatelse()">🔔 Tillat varsler</button>
<button onclick="start()">▶️ Start beregning</button>
<button onclick="pause()">⏸️ Pause</button>
<button onclick="fortsett()">▶️ Fortsett</button>
<button onclick="lagPDF()">📤 Eksporter PDF</button>

<p id="status" class="small"></p>
<p id="warning" class="warning"></p>
<p id="ferdig" class="good"></p>

<canvas id="graf"></canvas>
<table id="tabell"></table>

<script>
let pauset=false, sisteData=[], chart=null;

function beOmVarselTillatelse() {
  if ('Notification' in window) {
    Notification.requestPermission().then(p => { if(p==="granted") alert("Varsler aktivert!"); });
  }
}

function pause(){ pauset=true; document.getElementById("status").innerText="⏸️ Mørning pauset"; }
function fortsett(){ pauset=false; start(); }

async function start(){
  pauset=false;
  const mål=parseInt(document.getElementById("dyr").value);
  const stedNavn=document.getElementById("sted").value;
  const startDato=new Date(document.getElementById("startdato").value);
  if(!stedNavn||!startDato){ alert("Fyll inn sted og startdato"); return; }

  document.getElementById("status").innerText=`Sted: ${stedNavn}`;

  // Demo værdata (5-8°C)
  let døgn={};
  for(let i=0;i<10;i++){
    let d=new Date(startDato); d.setDate(d.getDate()+i);
    døgn[d.toISOString().split("T")[0]]=[Math.random()*3+5];
  }

  let labels=[], dg=[], sum=0;
  sisteData=[]; let dag=0;
  for(let d in døgn){
    if(pauset) break;
    let snitt=døgn[d].reduce((a,b)=>a+b)/døgn[d].length;
    sum+=snitt; dag++;
    labels.push(d); dg.push(sum);
    sisteData.push({dato:d,snitt:snitt.toFixed(1),akk:sum.toFixed(1)});
    if(sum>=mål){
      document.getElementById("ferdig").innerText=dag===1?"✅ Ferdig i dag":`⏳ Ferdig om ${dag-1} døgn`;
      if('Notification' in window && Notification.permission==="granted")
        new Notification(`🦌 Mørning ferdig! ${stedNavn} - ${document.getElementById("dyr").selectedOptions[0].text}`);
      break;
    }
  }

  if(chart) chart.destroy();
  const ctx=document.getElementById("graf").getContext("2d");
  chart=new Chart(ctx,{type:"line",data:{labels,datasets:[{label:"Døgngrader",data:dg}]},options:{plugins:{legend:{display:false}}}});
  
  let t="<tr><th>Dato</th><th>Snitt °C</th><th>Akk.</th></tr>";
  sisteData.forEach(r=>{ t+=`<tr><td>${r.dato}</td><td>${r.snitt}</td><td>${r.akk}</td></tr>`; });
  document.getElementById("tabell").innerHTML=t;
}

function lagPDF(){
  const { jsPDF } = window.jspdf;
  let pdf = new jsPDF();
  pdf.text("Elg Mørning – Oversikt",10,10);
  let y=20;
  sisteData.forEach(r=>{ pdf.text(`${r.dato}  Snitt:${r.snitt}  Akk:${r.akk}`,10,y); y+=8; });
  pdf.save("morning.pdf");
}
</script>
</body>
</html>
