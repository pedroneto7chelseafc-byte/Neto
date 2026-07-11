<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Oscar Shop — Le marché en ligne du Togo</title>
<meta name="theme-color" content="#E8391D">
<link rel="manifest" href="manifest.json">
<link rel="apple-touch-icon" href="icons/icon-192.png">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --red:#E8391D;
    --orange:#FF7A1A;
    --cream:#FFF6EE;
    --dark:#2A1810;
    --gold:#FFC145;
    --green:#1FAA59;
    --gray:#8A7A70;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  body{font-family:'Inter',sans-serif; background:var(--cream); color:var(--dark); padding-bottom:70px;}
  h1,h2,h3{font-family:'Poppins',sans-serif;}

  /* ---- TOP NAV (switch client / vendeur) ---- */
  .app-switch{position:fixed; bottom:0; left:0; right:0; background:#fff; display:flex; border-top:1px solid #eee; z-index:50;}
  .app-switch button{flex:1; padding:12px 0; border:none; background:none; font-weight:600; font-size:13px; color:var(--gray);}
  .app-switch button.active{color:var(--red);}

  /* ---- HEADER ---- */
  header{background:linear-gradient(135deg,var(--red),var(--orange)); color:#fff; padding:18px 16px 14px;}
  header .top-row{display:flex; justify-content:space-between; align-items:center;}
  header .logo{font-family:'Poppins',sans-serif; font-weight:800; font-size:22px; letter-spacing:-0.5px;}
  header .logo span{color:var(--gold);}
  .search-bar{margin-top:12px; background:#fff; border-radius:20px; padding:9px 14px; display:flex; align-items:center; gap:8px;}
  .search-bar input{border:none; outline:none; flex:1; font-size:14px;}

  /* ---- FLASH SALE BANNER ---- */
  .flash-banner{margin:14px; background:var(--dark); border-radius:14px; padding:14px 16px; display:flex; justify-content:space-between; align-items:center; color:#fff;}
  .flash-banner .label{font-family:'Poppins'; font-weight:700; font-size:15px;}
  .flash-banner .label small{display:block; font-weight:400; font-size:11px; color:#ffb199;}
  .countdown{display:flex; gap:6px;}
  .countdown div{background:var(--gold); color:var(--dark); font-weight:700; font-size:14px; border-radius:6px; padding:5px 8px; min-width:32px; text-align:center;}

  /* ---- CATEGORY CHIPS ---- */
  .chips{display:flex; gap:8px; overflow-x:auto; padding:0 14px 6px;}
  .chips span{background:#fff; border:1px solid #f0e0d5; padding:7px 14px; border-radius:20px; font-size:12px; font-weight:600; white-space:nowrap; color:var(--dark);}

  /* ---- PRODUCT GRID ---- */
  .grid{display:grid; grid-template-columns:1fr 1fr; gap:12px; padding:14px;}
  .card{background:#fff; border-radius:12px; overflow:hidden; box-shadow:0 2px 8px rgba(0,0,0,0.06); position:relative;}
  .card img{width:100%; height:120px; object-fit:cover; display:block;}
  .badge{position:absolute; top:8px; left:8px; background:var(--red); color:#fff; font-size:11px; font-weight:700; padding:3px 8px; border-radius:6px;}
  .card .info{padding:9px 10px;}
  .card .name{font-size:13px; font-weight:600; margin-bottom:4px; line-height:1.3;}
  .price-row{display:flex; align-items:baseline; gap:6px;}
  .price{color:var(--red); font-weight:800; font-size:15px;}
  .old-price{text-decoration:line-through; color:var(--gray); font-size:11px;}
  .sold{font-size:10px; color:var(--gray); margin-top:3px;}

  /* ---- SECTION TITLES ---- */
  .section-title{padding:16px 14px 0; font-size:16px; font-weight:700; display:flex; justify-content:space-between; align-items:center;}

  /* ---- CHECKOUT / PAYMENT ---- */
  .pay-methods{display:flex; flex-direction:column; gap:10px; padding:14px;}
  .pay-methods button{display:flex; align-items:center; gap:10px; padding:13px 14px; border-radius:12px; border:1.5px solid #f0e0d5; background:#fff; font-weight:600; font-size:14px; text-align:left;}
  .pay-methods button .dot{width:34px; height:34px; border-radius:9px; display:flex; align-items:center; justify-content:center; color:#fff; font-size:11px; font-weight:800;}

  /* ---- VENDOR PANEL ---- */
  .vendor-header{background:var(--dark); color:#fff; padding:20px 16px;}
  .vendor-header h1{font-size:18px;}
  .vendor-header p{font-size:12px; color:#c9b6ab; margin-top:2px;}
  .vendor-body{padding:14px;}
  .form-card{background:#fff; border-radius:12px; padding:16px; box-shadow:0 2px 8px rgba(0,0,0,0.05); margin-bottom:16px;}
  .form-card label{display:block; font-size:12px; font-weight:600; margin:10px 0 4px;}
  .form-card input{width:100%; padding:10px 12px; border:1.5px solid #eee; border-radius:8px; font-size:13px;}
  .form-card button.submit{margin-top:14px; width:100%; background:var(--red); color:#fff; border:none; padding:12px; border-radius:10px; font-weight:700;}
  .prod-row{display:flex; gap:10px; background:#fff; border-radius:10px; padding:10px; margin-bottom:8px; align-items:center; box-shadow:0 1px 4px rgba(0,0,0,0.05);}
  .prod-row img{width:50px; height:50px; border-radius:8px; object-fit:cover;}
  .prod-row .meta{flex:1;}
  .prod-row .meta .n{font-weight:600; font-size:13px;}
  .prod-row .meta .p{color:var(--red); font-weight:700; font-size:13px;}
  .prod-row .actions button{border:none; background:none; font-size:16px; padding:4px 6px;}

  .hidden{display:none !important;}
  .footer-note{padding:20px 14px; text-align:center; font-size:11px; color:var(--gray);}
</style>
</head>
<body>

<!-- =================== INTERFACE CLIENT =================== -->
<div id="client-view">
  <header>
    <div class="top-row">
      <div class="logo">Oscar<span>Shop</span></div>
      <div onclick="openPay()" style="cursor:pointer;">🛒</div>
    </div>
    <div class="search-bar">🔎 <input placeholder="Rechercher un produit..."></div>
  </header>

  <div class="flash-banner">
    <div class="label">⚡ Vente Flash<small>Jusqu'à -60% aujourd'hui</small></div>
    <div class="countdown">
      <div id="hh">02</div><div id="mm">14</div><div id="ss">59</div>
    </div>
  </div>

  <div class="chips">
    <span>Tout</span><span>Mode</span><span>Électronique</span><span>Maison</span><span>Beauté</span><span>Chaussures</span>
  </div>

  <div class="section-title">Offres du moment 🔥</div>
  <div class="grid" id="product-grid"></div>

  <div class="footer-note">Paiement sécurisé T-Money · Flooz · Orange Money · Carte bancaire</div>
</div>

<!-- =================== ÉCRAN DE PAIEMENT =================== -->
<div id="pay-view" class="hidden" style="background:var(--cream); min-height:100vh;">
  <div style="background:linear-gradient(135deg,var(--red),var(--orange)); color:#fff; padding:18px 16px; display:flex; align-items:center; gap:12px;">
    <span onclick="closePay()" style="font-size:20px; cursor:pointer;">←</span>
    <strong>Choisir un moyen de paiement</strong>
  </div>
  <div class="pay-methods">
    <button><span class="dot" style="background:#1e88e5;">TM</span> T-Money</button>
    <button><span class="dot" style="background:#f7931e;">FL</span> Flooz</button>
    <button><span class="dot" style="background:#e6521e;">OM</span> Orange Money</button>
    <button><span class="dot" style="background:#333;">💳</span> Carte bancaire</button>
  </div>
  <div class="footer-note">Transactions sécurisées via CinetPay</div>
</div>

<!-- =================== INTERFACE VENDEUR =================== -->
<div id="vendor-view" class="hidden">
  <div class="vendor-header">
    <h1>Espace vendeur</h1>
    <p>Gérez vos produits et vos commandes</p>
  </div>
  <div class="vendor-body">
    <div class="form-card">
      <strong>Ajouter un produit</strong>
      <label>Nom du produit</label>
      <input id="v-name" placeholder="Ex: Robe wax imprimée">
      <label>Prix (FCFA)</label>
      <input id="v-price" type="number" placeholder="Ex: 8000">
      <label>Réduction (%)</label>
      <input id="v-discount" type="number" placeholder="Ex: 30">
      <label>Mot-clé pour la photo</label>
      <input id="v-photo" placeholder="Ex: robe, chaussure, sac...">
      <button class="submit" onclick="addProduct()">Ajouter le produit</button>
    </div>

    <div class="section-title" style="padding-left:0;">Mes produits</div>
    <div id="vendor-list" style="margin-top:10px;"></div>
  </div>
</div>

<!-- =================== NAVIGATION BAS =================== -->
<div class="app-switch">
  <button id="btn-client" class="active" onclick="showClient()">🛍️ Boutique</button>
  <button id="btn-vendor" onclick="showVendor()">🏪 Espace vendeur</button>
</div>

<script>
// ---------- Données produits (démo) ----------
let products = [
  {name:"Robe wax imprimée", price:8000, oldPrice:15000, discount:47, photo:"robe", sold:128},
  {name:"Écouteurs Bluetooth", price:5000, oldPrice:12000, discount:58, photo:"ecouteurs", sold:340},
  {name:"Sac à main cuir", price:12000, oldPrice:22000, discount:45, photo:"sac", sold:76},
  {name:"Chaussures homme", price:9500, oldPrice:18000, discount:47, photo:"chaussures", sold:210},
  {name:"Montre connectée", price:15000, oldPrice:30000, discount:50, photo:"montre", sold:95},
  {name:"Crème visage bio", price:3500, oldPrice:6000, discount:42, photo:"creme", sold:412},
];

function photoUrl(keyword){
  return `https://picsum.photos/seed/${encodeURIComponent(keyword)}/300/200`;
}

function renderClientGrid(){
  const grid = document.getElementById('product-grid');
  grid.innerHTML = products.map(p => `
    <div class="card">
      <span class="badge">-${p.discount}%</span>
      <img src="${photoUrl(p.photo)}" alt="${p.name}">
      <div class="info">
        <div class="name">${p.name}</div>
        <div class="price-row">
          <span class="price">${p.price.toLocaleString('fr-FR')} F</span>
          <span class="old-price">${p.oldPrice.toLocaleString('fr-FR')} F</span>
        </div>
        <div class="sold">${p.sold} vendus</div>
      </div>
    </div>
  `).join('');
}

function renderVendorList(){
  const list = document.getElementById('vendor-list');
  list.innerHTML = products.map((p,i) => `
    <div class="prod-row">
      <img src="${photoUrl(p.photo)}" alt="${p.name}">
      <div class="meta">
        <div class="n">${p.name}</div>
        <div class="p">${p.price.toLocaleString('fr-FR')} F · -${p.discount}%</div>
      </div>
      <div class="actions">
        <button onclick="deleteProduct(${i})">🗑️</button>
      </div>
    </div>
  `).join('');
}

function addProduct(){
  const name = document.getElementById('v-name').value.trim();
  const price = parseFloat(document.getElementById('v-price').value);
  const discount = parseFloat(document.getElementById('v-discount').value) || 0;
  const photo = document.getElementById('v-photo').value.trim() || 'produit';
  if(!name || !price){ alert("Merci de renseigner au moins le nom et le prix."); return; }
  const oldPrice = discount > 0 ? Math.round(price / (1 - discount/100)) : price;
  products.unshift({name, price, oldPrice, discount, photo, sold:0});
  renderVendorList();
  renderClientGrid();
  document.getElementById('v-name').value='';
  document.getElementById('v-price').value='';
  document.getElementById('v-discount').value='';
  document.getElementById('v-photo').value='';
}

function deleteProduct(i){
  products.splice(i,1);
  renderVendorList();
  renderClientGrid();
}

function openPay(){
  document.getElementById('pay-view').classList.remove('hidden');
}
function closePay(){
  document.getElementById('pay-view').classList.add('hidden');
}
function showClient(){
  document.getElementById('client-view').classList.remove('hidden');
  document.getElementById('vendor-view').classList.add('hidden');
  document.getElementById('btn-client').classList.add('active');
  document.getElementById('btn-vendor').classList.remove('active');
}
function showVendor(){
  document.getElementById('vendor-view').classList.remove('hidden');
  document.getElementById('client-view').classList.add('hidden');
  document.getElementById('btn-vendor').classList.add('active');
  document.getElementById('btn-client').classList.remove('active');
}

// ---------- Compte à rebours vente flash ----------
let totalSeconds = 2*3600 + 14*60 + 59;
setInterval(()=>{
  if(totalSeconds > 0) totalSeconds--;
  const h = Math.floor(totalSeconds/3600);
  const m = Math.floor((totalSeconds%3600)/60);
  const s = totalSeconds%60;
  document.getElementById('hh').textContent = String(h).padStart(2,'0');
  document.getElementById('mm').textContent = String(m).padStart(2,'0');
  document.getElementById('ss').textContent = String(s).padStart(2,'0');
}, 1000);

renderClientGrid();
renderVendorList();

// ---------- Enregistrement du Service Worker (PWA) ----------
if('serviceWorker' in navigator){
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('sw.js').catch(()=>{});
  });
}
</script>
</body>
</html>

