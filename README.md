<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Convertisseur Pro Complet</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root {
      --primary: #2b6cb0;
      --secondary: #3182ce;
      --bg-light: #f7f9fc;
      --bg-dark: #1a202c;
      --text-light: #fff;
      --text-dark: #333;
    }
    body {
      font-family: 'Segoe UI', sans-serif;
      background: var(--bg-light);
      margin: 0;
      color: var(--text-dark);
      transition: 0.3s;
    }
    body.dark { background: var(--bg-dark); color: var(--text-light); }

    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      padding: 1rem;
      background: var(--primary);
      color: #fff;
      font-weight: bold;
    }
    header nav button { margin: 0.3rem; background:#fff; color:var(--primary); border:none; border-radius:5px; cursor:pointer; padding:0.5rem 1rem; }

    .container {
      background: #fff;
      padding: 1rem;
      border-radius: 1rem;
      box-shadow: 0 8px 18px rgba(0,0,0,0.2);
      width: 90%;
      max-width: 600px;
      margin: 1rem auto;
      transition: 0.3s;
    }
    body.dark .container { background: #2d3748; color: var(--text-light); }

    h1 { color: var(--primary); font-size: 1.5rem; margin-bottom: 1rem; text-align:center; }
    input, select, button { width: 100%; padding: 0.8rem; margin: 0.5rem 0; border-radius: 0.5rem; font-size: 1rem; border:1px solid #ccc; box-sizing: border-box; }
    button { background: var(--primary); color: #fff; font-weight: bold; cursor:pointer; }
    button:hover { background: var(--secondary); }
    .result { margin-top: 0.8rem; font-size: 1.2rem; font-weight: bold; color: var(--primary); background:#e6f0ff; padding:0.8rem; border-radius:0.5rem; }
    body.dark .result { background:#4a5568; color:#fff; }
    .history { margin-top:0.5rem; max-height:120px; overflow-y:auto; font-size:0.9rem; text-align:left; }
    .history p { margin:0.3rem 0; padding:0.3rem; border-bottom:1px solid #ccc; }

    #chart { margin-top:1rem; width:100%; height:auto; }

    footer { text-align:center; padding:1rem; background:#f1f1f1; margin-top:1rem; font-size:0.85rem; }
    body.dark footer { background:#1a202c; color:#fff; }

    #guide { display:none; margin-top:0.5rem; background:#e6f0ff; padding:0.8rem; border-radius:0.5rem; font-size:0.9rem; }
    body.dark #guide { background:#4a5568; color:#fff; }

    /* Media Queries pour petits écrans */
    @media (max-width: 480px){
      header { flex-direction: column; align-items: flex-start; }
      header nav { width: 100%; display:flex; flex-wrap:wrap; justify-content:flex-start; }
      h1 { font-size:1.3rem; }
      input, select, button { font-size:0.9rem; padding:0.6rem; }
      .result { font-size:1rem; padding:0.6rem; }
      #guide { font-size:0.85rem; padding:0.6rem; }
    }

    /* Media Queries pour grands écrans */
    @media (min-width: 1200px){
      .container { width: 60%; }
      h1 { font-size:2rem; }
      input, select, button { font-size:1.1rem; padding:1rem; }
      .result { font-size:1.4rem; padding:1rem; }
    }
  </style>
</head>
<body>

<header>
  <span>🌍 Convertisseur Pro</span>
  <nav>
    <button onclick="toggleMode()">🌙 Mode sombre/clair</button>
    <button onclick="toggleGuide()">❓ Guide</button>
  </nav>
</header>

<div class="container">
  <h1>Convertisseur de devises</h1>

  <input type="number" id="amount1" placeholder="Montant">
  <input type="text" id="searchCurrency1" placeholder="Rechercher devise de départ">
  <select id="currency1"></select>

  <input type="text" id="searchCurrency2" placeholder="Rechercher devise cible">
  <select id="currency2"></select>

  <button onclick="convert()">Convertir</button>

  <div class="result" id="result"></div>
  <div class="history" id="history"></div>

  <canvas id="chart"></canvas>

  <div id="guide">
    <h3>Guide d'utilisation</h3>
    <p>1️⃣ Entrez un montant.</p>
    <p>2️⃣ Sélectionnez la devise de départ et la devise cible.</p>
    <p>3️⃣ Cliquez sur "Convertir".</p>
    <p>4️⃣ Les conversions précédentes apparaissent en historique.</p>
    <p>5️⃣ Le graphique montre l’évolution du taux pour la devise cible.</p>
    <p>6️⃣ Utilisez le mode sombre pour plus de confort sur mobile.</p>
  </div>
</div>

<footer>
  &copy; 2025 Mohamed Hadissa | Tous droits réservés
</footer>

<script>
  let rates = {};
  let currencyCodes = [];
  const select1 = document.getElementById("currency1");
  const select2 = document.getElementById("currency2");
  const result = document.getElementById("result");
  const historyDiv = document.getElementById("history");
  const search1 = document.getElementById("searchCurrency1");
  const search2 = document.getElementById("searchCurrency2");

  async function loadRates() {
    try {
      let res = await fetch("https://open.er-api.com/v6/latest/USD"); // Base USD pour toutes conversions
      let data = await res.json();
      rates = data.rates;
      currencyCodes = Object.keys(rates);
      populateSelect(select1, currencyCodes);
      populateSelect(select2, currencyCodes);
      // Devise locale
      let local = navigator.language.includes("fr")?"EUR":"USD";
      if(currencyCodes.includes(local)) select2.value = local;
      loadHistory();
    } catch { result.innerHTML="⚠️ Erreur API."; }
  }

  function populateSelect(select, list) {
    select.innerHTML="";
    list.forEach(code=>{
      let option=document.createElement("option");
      option.value=code;
      // Ajouter drapeau 🇺🇸 🇪🇺 🇯🇵 etc.
      let flag = code.slice(0,2).toLowerCase();
      option.textContent = `${code} ${String.fromCodePoint(...flag.split('').map(c=>0x1F1E6+c.charCodeAt(0)-97))}`;
      select.appendChild(option);
    });
  }

  search1.addEventListener("input", ()=>{ filterSelect(select1, search1.value); });
  search2.addEventListener("input", ()=>{ filterSelect(select2, search2.value); });

  function filterSelect(select, text){
    let filter = text.toUpperCase();
    let filtered = currencyCodes.filter(c=>c.includes(filter));
    populateSelect(select, filtered);
  }

  function convert(){
    let amt = parseFloat(document.getElementById("amount1").value);
    let cur1 = select1.value;
    let cur2 = select2.value;
    if(!amt || amt<=0){ result.innerHTML="⚠️ Entrez un montant."; return; }
    let usd = amt / rates[cur1]; 
    let converted = usd * rates[cur2];
    result.innerHTML = `${amt} ${cur1} = ${converted.toFixed(2)} ${cur2}`;
    addHistory(`${amt} ${cur1} → ${converted.toFixed(2)} ${cur2}`);
    updateChart(cur2);
  }

  function addHistory(text){
    let p=document.createElement("p"); p.textContent=text; historyDiv.prepend(p);
    let saved=JSON.parse(localStorage.getItem("history")||"[]");
    saved.unshift(text); if(saved.length>10) saved.pop();
    localStorage.setItem("history", JSON.stringify(saved));
  }

  function loadHistory(){
    let saved=JSON.parse(localStorage.getItem("history")||"[]");
    saved.forEach(t=>{ let p=document.createElement("p"); p.textContent=t; historyDiv.appendChild(p); });
  }

  function toggleMode(){ document.body.classList.toggle("dark"); }
  function toggleGuide(){ let g=document.getElementById("guide"); g.style.display=g.style.display==="none"?"block":"none"; }

  let chart;
  function updateChart(currency){
    // Graphique statique pour démo (remplacer par API historique si disponible)
    let ctx=document.getElementById("chart").getContext("2d");
    if(chart) chart.destroy();
    chart=new Chart(ctx,{
      type:'line',
      data:{
        labels:['J-6','J-5','J-4','J-3','J-2','J-1','Aujourd’hui'],
        datasets:[{
          label:`Taux ${currency}`,
          data:[Math.random()*1.5,Math.random()*1.5,Math.random()*1.5,Math.random()*1.5,Math.random()*1.5,Math.random()*1.5,Math.random()*1.5],
          borderColor:'#2b6cb0',
          tension:0.2
        }]
      },
      options:{responsive:true, plugins:{legend:{display:true}}}
    });
  }

  loadRates();
</script>

</body>
</html>
