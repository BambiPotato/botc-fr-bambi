---
layout: default
title: "Wiki Blood on the Clocktower FR"
share_title: "Wiki Blood on the Clocktower en français"
description: "Wiki Blood on the Clocktower en français : traductions, conseils, rôles et ressources pour jouer et conter à Blood on the Clocktower."
image: "/images/botcshare.png"
home_sidebar: true
---

<style>
/* ========================================================
   EFFET LOUPE SUR TOUTES LES IMAGES DES GRILLES / CARTES
   ======================================================== */
a:hover .rg-media img,
td > a:hover img[src*="Generic_"],
.home-card:hover img {
    transform: scale(1.12);
    filter: drop-shadow(0 10px 20px rgba(0,0,0,0.5));
}
.rg-media img,
td > a img[src*="Generic_"],
.home-card img {
    transition: transform 0.3s ease, filter 0.3s ease !important;
}

/* ========================================================
   STYLES GLOBAUX EXISTANTS
   ======================================================== */
.home-topbar{
display:flex;
align-items:center;
justify-content:space-between;
flex-wrap:wrap !important;
width:100%;
gap:14px;
margin-bottom:20px;
}

.home-logo{
display:block;
flex:0 0 auto;
position:relative;
line-height:0;
transition:transform 0.18s ease, filter 0.18s ease;
}

.home-logo:hover{
transform:translateY(-2px) scale(1.035);
filter:drop-shadow(0 5px 8px rgba(0,0,0,0.18));
}

.home-logo img{
display:block;
width:230px;
height:auto;
}

.home-socials{
display:flex!important;
flex-direction:row!important;
flex-wrap:nowrap!important;
align-items:center;
justify-content:flex-end;
gap:12px;
margin-left:auto;
margin-right:0;
}

.home-socials a{
display:inline-flex!important;
align-items:center;
justify-content:center;
width:48px!important;
height:48px!important;
flex:0 0 48px!important;
border-radius:12px;
background:#482d5b;
border:1px solid rgba(212,167,106,0.40);
text-decoration:none!important;
box-shadow:0 3px 8px rgba(0,0,0,0.22);
position:relative;
transition:transform 0.18s ease, background 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
}

.home-socials a:hover{
transform:translateY(-2px) scale(1.06);
background:#5c3a74;
border-color:rgba(212,167,106,0.85);
box-shadow:0 5px 12px rgba(0,0,0,0.35);
}

.home-socials svg{
display:block;
width:24px;
height:24px;
fill:#ffffff;
pointer-events:none;
}

/* ========================================================
   BOUTON RECTANGLE VIOLET (TEXTE BLANC FORCÉ)
   ======================================================== */
.home-cta-discord,
.home-cta-discord:visited,
.home-cta-discord span {
color:#ffffff!important;
}

.home-cta-discord {
display:inline-flex!important;
align-items:center;
justify-content:center;
height:48px;
padding:0 22px;
border-radius:12px;
background:#482d5b;
border:1px solid rgba(212,167,106,0.40);
color:#ffffff!important;
font-size:16px;
font-weight:700;
text-decoration:none!important;
white-space:nowrap;
box-shadow:0 3px 8px rgba(0,0,0,0.22);
position:relative;
box-sizing:border-box;
transition:transform 0.18s ease, background 0.18s ease, border-color 0.18s ease, box-shadow 0.18s ease;
}

.home-cta-discord:hover,
.home-cta-discord:hover span {
transform:translateY(-2px) scale(1.03);
background:#5c3a74;
border-color:rgba(212,167,106,0.85);
box-shadow:0 5px 12px rgba(0,0,0,0.35);
color:#ffffff!important;
}

/* INFOBULLES */
.home-logo::after,
.home-socials a::after,
.home-cta-discord::after{
content:attr(data-tooltip);
position:absolute;
left:50%;
bottom:calc(100% + 10px);
transform:translateX(-50%) translateY(4px);
background:rgba(72,45,91,0.96);
color:#f3ddb0;
font-size:13px;
font-weight:600;
line-height:1.25;
white-space:nowrap;
padding:7px 10px;
border:1px solid rgba(212,167,106,0.45);
border-radius:8px;
box-shadow:0 5px 12px rgba(0,0,0,0.30);
opacity:0;
visibility:hidden;
pointer-events:none;
z-index:100;
transition:opacity 0.18s ease, transform 0.18s ease, visibility 0.18s ease;
}

.home-logo:hover::after,
.home-socials a:hover::after,
.home-cta-discord:hover::after{
opacity:1;
visibility:visible;
transform:translateX(-50%) translateY(0);
}

@media (max-width: 1050px) {
.home-cta-discord {
flex: 1 1 100%;
margin-top: 6px;
}
}

@media (max-width:600px){
.home-topbar{
display:flex!important;
flex-direction:row!important;
align-items:center!important;
justify-content:space-between!important;
gap:6px!important;
width:100%!important;
}

.home-logo{
flex:0 0 auto!important;
}

.home-logo img{
width:115px!important;
max-width:115px!important;
}

.home-socials{
display:flex!important;
flex-direction:row!important;
flex-wrap:nowrap!important;
align-items:center!important;
justify-content:flex-end!important;
gap:4px!important;
flex:0 0 auto!important;
}

.home-socials a{
width:31px!important;
height:31px!important;
flex:0 0 31px!important;
border-radius:8px!important;
}

.home-socials svg{
width:16px!important;
height:16px!important;
}

.home-cta-discord {
height:44px;
font-size:15px;
padding:0 14px;
margin-top:8px;
}

.home-logo::after,
.home-socials a::after,
.home-cta-discord::after{
display:none!important;
}
}

.ccc-logo {
display:inline-block;
margin-top:12px;
line-height:0;
opacity:0.95;
cursor:pointer;
transition:transform 0.18s ease, filter 0.18s ease, opacity 0.18s ease;
}

.ccc-logo:hover {
transform:translateY(-2px) scale(1.035);
filter:drop-shadow(0 5px 8px rgba(0,0,0,0.22));
opacity:1;
}

.official-botc-link {
color:#d4a76a;
font-weight:bold;
text-decoration:none;
transition:color 0.18s ease, text-shadow 0.18s ease;
}

.official-botc-link:hover {
color:#f0c987;
text-shadow:0 0 6px rgba(212,167,106,0.35);
}

.rules-table { width:100%; border-collapse:separate; border-spacing:16px 14px; }
.rules-cell {
border:1px solid rgba(181,139,82,0.25);
border-radius:14px;
background:rgba(0,0,0,0.45);
box-shadow:0 6px 18px rgba(0,0,0,0.28);
padding:18px 12px;
text-align:center;
vertical-align:middle;
height:110px;
}
.rules-link { text-decoration:none; display:block; }
.rules-title { color:#d4a76a; font-weight:bold; font-size:20px; line-height:1.25; margin:0; }
.rules-sub { color:#c9b08a; font-size:14px; opacity:.9; margin-top:6px; }

@media (max-width:720px) {
.rules-table, .rules-table tbody, .rules-table tr, .rules-table td {
display:block;
width:100%;
}
.rules-cell {
margin-bottom:12px;
height:auto;
}
}

table.roles-grid{
width:100%;
max-width:1200px;
margin:12px 0 0 0;
border-collapse:separate;
border-spacing:16px;
}
table.roles-grid td{
width:33.333%;
background:rgba(0,0,0,0.45);
border:1px solid rgba(181,139,82,0.40);
border-radius:16px;
text-align:center;
padding:12px;
vertical-align:top;
}
table.roles-grid a{
text-decoration:none;
display:inline-block;
width:100%;
color:#e0b97a;
}

.rg-media{
display:inline-block;
width:100%;
max-width:360px;
height:160px;
background:rgba(0,0,0,0.18);
border-radius:12px;
overflow:hidden;
}
.rg-media img{
display:block;
max-width:100%;
max-height:100%;
width:auto;
height:100%;
object-fit:contain;
margin:0 auto;
}

.rg-title{
display:block;
font-weight:700;
font-size:16px;
line-height:1.3;
min-height:48px;
padding:10px 6px 0 6px;
color:#e0b97a;
}

.rg-badge{
display:inline-block;
margin:8px 0 4px 0;
padding:3px 8px;
font-size:12px;
font-weight:700;
letter-spacing:.2px;
border-radius:999px;
background:rgba(213,165,106,0.15);
color:#e0b97a;
}

@media (max-width: 740px){
table.roles-grid,
table.roles-grid tbody,
table.roles-grid tr,
table.roles-grid td{
display:block;
width:100% !important;
}
table.roles-grid{ border-spacing:14px; }
.rg-media{ height:140px; }
}
</style>

<div class="home-topbar">
<a class="home-logo" href="/botc-fr-bambi/" data-tooltip="Wiki Blood on the Clocktower pour jouer et conter en français"><img src="images/logogold.png" alt="Accueil BotC FR"></a>

<div class="home-socials">
<a href="https://www.twitch.tv/bambibluepotato" target="_blank" rel="noopener noreferrer" aria-label="Regarde les lives sur Twitch" data-tooltip="Regarde les lives sur Twitch"><svg viewBox="0 0 24 24"><path d="M4.26 2L2 6.57V20h5.14V22h3.43l2.86-2h4.57L22 16V2H4.26zm15.43 13.14l-3.43 3.43H11.7l-2.86 2v-2H5.43V4h14.26v11.14zm-4.29-6.86h-2.28v5.71h2.28V8.28zm-4.57 0H8.55v5.71h2.28V8.28z"/></svg></a>
<a href="https://www.youtube.com/@Bambipotato" target="_blank" rel="noopener noreferrer" aria-label="Découvre les vidéos sur YouTube" data-tooltip="Découvre les vidéos sur YouTube"><svg viewBox="0 0 24 24"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg></a>
<a href="https://discord.gg/tGDVmZfZpE" target="_blank" rel="noopener noreferrer" aria-label="Rejoins la communauté sur Discord" data-tooltip="Rejoins la communauté sur Discord"><svg viewBox="0 0 24 24"><path d="M20.317 4.37a19.791 19.791 0 0 0-4.885-1.515.074.074 0 0 0-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 0 0-5.487 0 12.64 12.64 0 0 0-.617-1.25.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.677 4.37a.07.07 0 0 0-.032.027C.533 9.046-.32 13.58.099 18.057a.082.082 0 0 0 .031.057 19.9 19.9 0 0 0 5.993 3.03.078.078 0 0 0 .084-.028c.462-.63.874-1.295 1.226-1.994.021-.041.001-.09-.041-.106a13.107 13.107 0 0 1-1.872-.892.077.077 0 0 1-.008-.128 10.2 10.2 0 0 0 .372-.292.074.074 0 0 1 .077-.01c3.929 1.793 8.18 1.793 12.061 0a.074.074 0 0 1 .078.01c.12.098.246.198.373.292a.077.077 0 0 1-.006.127 12.299 12.299 0 0 1-1.873.894.077.077 0 0 0-.041.107c.36.698.772 1.362 1.225 1.993a.076.076 0 0 0 .084.028 19.839 19.839 0 0 0 6.002-3.03.077.077 0 0 0 .032-.054c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 0 0-.031-.028zM8.02 15.33c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.956-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.956 2.418-2.157 2.418zm7.975 0c-1.183 0-2.157-1.085-2.157-2.419 0-1.333.955-2.419 2.157-2.419 1.21 0 2.176 1.096 2.157 2.42 0 1.333-.946 2.418-2.157 2.418z"/></svg></a>
<a href="https://www.instagram.com/bambibluepotato/" target="_blank" rel="noopener noreferrer" aria-label="Suis-nous sur Instagram" data-tooltip="Suis-nous sur Instagram"><svg viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg></a>
<a href="https://linktr.ee/bambibluepotato" target="_blank" rel="noopener noreferrer" aria-label="Retrouve tous mes liens sur Linktree" data-tooltip="Tous les liens Linktree"><svg viewBox="0 0 24 24"><path d="M13.736 5.853l4.005-4.117 2.325 2.38-4.2 4.005h5.908v3.305h-5.937l4.229 4.108-2.325 2.334-5.741-5.76v10.666h-3.305v-10.666l-5.741 5.76-2.325-2.334 4.229-4.108h-5.937v-3.305h5.908l-4.2-4.005 2.325-2.38 4.005 4.117v-4.627h3.305v4.627z"/></svg></a>
</div>

<a class="home-cta-discord" href="https://discord.gg/tGDVmZfZpE" target="_blank" rel="noopener noreferrer" data-tooltip="Parties gratuites chaque semaine • Débutants bienvenus" style="color:#ffffff !important;"><span style="color:#ffffff !important;">Jouer gratuitement en ligne</span></a>
</div>

<!-- PAGE D’ACCUEIL - WIKI BOTC FR -->

<div style="text-align:center; margin:40px auto 0 auto; max-width:980px; padding:22px 24px; border:1px solid rgba(212,167,106,0.3); border-radius:14px; box-shadow:0 8px 18px rgba(0,0,0,0.28); background-color:rgba(0,0,0,0.45);">

  <h1 style="color:#b58b52; font-size:24px; font-weight:600; text-shadow:2px 2px 6px #000; margin:10px 0 20px 0;">
    Bienvenue sur le Wiki <span style="color:#d4a76a;">Blood on the Clocktower</span> en français
  </h1>

  <p style="font-size:20px; color:#e0c99d; font-style:italic; line-height:1.7; margin:0;">
    « Un wiki en français complet pour jouer et conter. »
  </p>

  <div style="
    width:60%;
    height:1px;
    margin:28px auto;
    background:linear-gradient(
      to right,
      transparent,
      rgba(181,139,82,0.55),
      transparent
    );
  "></div>

  <p style="font-size:20px; color:#e0c99d; font-style:italic; line-height:1.7; margin:0;">
    Tout le contenu de
    <a href="https://bloodontheclocktower.com/"
       target="_blank"
       rel="noopener noreferrer"
       class="official-botc-link"
       title="Site officiel de Blood on the Clocktower">
      Blood on the Clocktower
    </a>
    appartient à
    <span style="color:#d4a76a; font-weight:bold;">The Pandemonium Institute</span>.
  </p>

  <a href="https://bloodontheclocktower.com/pages/community-created-content-policy"
     target="_blank"
     rel="noopener noreferrer"
     class="ccc-logo"
     title="Politique Community Created Content">
    <img src="images/ccc-parchment.png"
         alt="Community Created Content"
         width="220"
         style="display:block; max-width:100%; height:auto;">
  </a>

</div>

<!-- 1. Les rôles par module -->
<h1 style="
  color:#b58b52;
  font-size:20px;
  font-weight:bold;
  text-shadow:2px 2px 6px #000;
  padding-left:16px;
  margin-bottom:14px;
  margin-top:30px;
">
  Les rôles par module 
</h1>

<hr>

<table class="roles-grid" role="presentation" aria-label="Rôles">
  <tr>
    <!-- Trouble Brewing -->
    <td>
      <a href="./trouble_brewing.html">
        <span class="rg-media">
          <img src="./images/Logo_trouble_brewing.png" alt="Trouble Brewing">
        </span>
        <span class="rg-title">Trouble Brewing</span>
      </a>
    </td>

    <!-- Bad Moon Rising -->
    <td>
      <a href="./bmr.html">
        <span class="rg-media">
          <img src="./images/Logo_bad_moon_rising-1.png" alt="Bad Moon Rising">
        </span>
        <span class="rg-title">Bad Moon Rising</span>
      </a>
    </td>

    <!-- Sects & Violets -->
    <td>
      <a href="./sv.html">
        <span class="rg-media">
          <img src="./images/Logo_sects_and_violets.png" alt="Sects & Violets">
        </span>
        <span class="rg-title">Sects & Violets</span>
      </a>
    </td>
  </tr>

  <tr>
    <!-- The Carousel -->
    <td>
      <a href="./experimentaux.html">
        <span class="rg-media">
          <img src="./images/carousel.png" alt="The Carousel Expérimental">
        </span>
        <span class="rg-title">Le Carrousel</span>
      </a>
    </td>

    <!-- Garden of Sin -->
    <td>
      <a href="#" onclick="return false;">
        <span class="rg-media">
          <img src="./images/logo_garden_of_sin.png" alt="Garden of Sin">
        </span>
        <span class="rg-title">Garden of Sin</span>
        <span class="rg-badge">Prochainement</span>
      </a>
    </td>

    <!-- The Tomb -->
    <td>
      <a href="#" onclick="return false;">
        <span class="rg-media">
          <img src="./images/logo_the_tomb.png" alt="The Tomb">
        </span>
        <span class="rg-title">The Tomb</span>
        <span class="rg-badge">Prochainement</span>
      </a>
    </td>
  </tr>

  <tr>
    <!-- Midnight in the House of the Damned -->
    <td>
      <a href="#" onclick="return false;">
        <span class="rg-media">
          <img src="./images/logo_midnight_in_the_house_of_the_damned.png" alt="Midnight in the House of the Damned">
        </span>
        <span class="rg-title">Midnight in the House of the Damned</span>
        <span class="rg-badge">Prochainement</span>
      </a>
    </td>

    <!-- The Greatest Show on Earth -->
    <td>
      <a href="#" onclick="return false;">
        <span class="rg-media">
          <img src="./images/logo_the_greatest_show_on_earth.png" alt="The Greatest Show on Earth">
        </span>
        <span class="rg-title">The Greatest Show on Earth</span>
        <span class="rg-badge">Prochainement</span>
      </a>
    </td>

    <!-- Case vide invisible -->
    <td style="background: transparent !important; border: none !important; box-shadow: none !important;"></td>
  </tr>
</table>

<!-- 2. Les rôles par catégorie -->
<h1 style="
  color:#b58b52;
  font-size:20px;
  font-weight:bold;
  text-shadow:2px 2px 6px #000;
  padding-left:16px;
  margin-bottom:14px;
  margin-top:30px;
">
  Les rôles par catégorie
</h1>

<hr>

<div style="width:100%; text-align:left;">
  <table style="width:100%; border-collapse:separate; border-spacing:16px;">
    <tr>
      <!-- Villageois -->
      <td style="width:50%; text-align:center; padding:12px; background:rgba(0,0,0,0.45); border:1px solid #b58b52; border-radius:12px;">
        <a href="./villageois.html" style="text-decoration:none; display:inline-block;">
          <img src="./images/Generic_townsfolk.png" alt="Villageois" width="240" style="border-radius:12px;">
          <div style="margin-top:8px; color:#4ea3ff; font-weight:bold; font-size:20px;">Villageois</div>
        </a>
      </td>

      <!-- Marginaux -->
      <td style="width:50%; text-align:center; padding:12px; background:rgba(0,0,0,0.45); border:1px solid #b58b52; border-radius:12px;">
        <a href="./marginaux.html" style="text-decoration:none; display:inline-block;">
          <img src="./images/Generic_outsider.png" alt="Étrangers" width="240" style="border-radius:12px;">
          <div style="margin-top:8px; color:#4ea3ff; font-weight:bold; font-size:20px;">Marginaux</div>
        </a>
      </td>
    </tr>

    <tr>
      <!-- Sbires -->
      <td style="width:50%; text-align:center; padding:12px; background:rgba(0,0,0,0.45); border:1px solid #b58b52; border-radius:12px;">
        <a href="./sbires.html" style="text-decoration:none; display:inline-block;">
          <img src="./images/Generic_minion.png" alt="Sbires" width="240" style="border-radius:12px;">
          <div style="margin-top:8px; color:#d45b5b; font-weight:bold; font-size:20px;">Sbires</div>
        </a>
      </td>

      <!-- Démons -->
      <td style="width:50%; text-align:center; padding:12px; background:rgba(0,0,0,0.45); border:1px solid #b58b52; border-radius:12px;">
        <a href="./demons.html" style="text-decoration:none; display:inline-block;">
          <img src="./images/Generic_demon.png" alt="Démons" width="240" style="border-radius:12px;">
          <div style="margin-top:8px; color:#d45b5b; font-weight:bold; font-size:20px;">Démons</div>
        </a>
      </td>
    </tr>

    <tr>
      <!-- Voyageurs -->
      <td style="width:50%; text-align:center; padding:12px; background:rgba(0,0,0,0.45); border:1px solid #b58b52; border-radius:12px;">
        <a href="./voyageurs/voyageurs.html" style="text-decoration:none; display:inline-block;">
          <img src="./images/Generic_traveller.png" alt="Voyageurs" width="240" style="border-radius:12px;">
          <div style="margin-top:8px; color:#9b59b6; font-weight:bold; font-size:20px;">Voyageurs</div>
        </a>
      </td>

      <!-- Légendaires -->
      <td style="width:50%; text-align:center; padding:12px; background:rgba(0,0,0,0.45); border:1px solid #b58b52; border-radius:12px;">
        <a href="./legendaire.html" style="text-decoration:none; display:inline-block;">
          <img src="./images/Generic_fabled.png" alt="Légendaires" width="240" style="border-radius:12px; filter: brightness(1.15) contrast(1.10);">
          <div style="margin-top:8px; color:#d4a76a; font-weight:bold; font-size:20px;">Légendaires</div>
        </a>
      </td>
    </tr>

    <tr>
      <!-- Lorics -->
      <td style="width:50%; text-align:center; padding:12px; background:rgba(0,0,0,0.45); border:1px solid #b58b52; border-radius:12px;">
        <a href="./loric.html" style="text-decoration:none; display:inline-block;">
          <img src="./images/Generic_loric.png" alt="Lorics" width="240" style="border-radius:12px;">
          <div style="margin-top:8px; color:#7fd1ae; font-weight:bold; font-size:20px;">Loric</div>
        </a>
      </td>

      <!-- Cellule vide -->
      <td></td>
    </tr>
  </table>
</div>

<!-- 3. Informations sur le jeu -->
<h1 style="
  color:#b58b52;
  font-size:20px;
  font-weight:bold;
  text-shadow:2px 2px 6px #000;
  padding-left:16px;
  margin-bottom:10px;
  margin-top:30px;
">
  Informations sur le jeu
</h1>

<hr>

<table class="roles-grid" role="presentation" aria-label="Informations sur le jeu">
  <tr>
    <!-- Glossaire des termes -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./glossaire.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Glossaire des termes</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Liste des termes officiels en français</span>
      </a>
    </td>

    <!-- Glossaire des termes anglais -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./glossaireengfr.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Glossaire des termes anglais</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Termes anglais & équivalents français</span>
      </a>
    </td>

    <!-- Conseils pour les Conteurs et Conteuses -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./conteur.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Conseils pour les Conteurs et Conteuses</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Astuces, bonnes pratiques</span>
      </a>
    </td>
  </tr>

  <tr>
    <!-- Conseils & stratégies -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./strategie.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Conseils & stratégies pour les joueurs et joueuses</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Pistes de réflexion en partie</span>
      </a>
    </td>

    <!-- Accessibilité -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./accessibilite.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Accessibilité - Blood on the Clocktower</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Conseils et guides complets d'accessibilité pour inclure tous les joueurs dans BotC</span>
      </a>
    </td>

    <!-- BotC App : Guide pour jouer et conter en ligne -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./botc-app.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">BotC App : Guide pour jouer en ligne</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Tutoriel complet pour jouer sur l'application officielle</span>
      </a>
    </td>
  </tr>
</table>

<!-- 4. Livre des règles -->
<h1 style="
  color:#b58b52;
  font-size:20px;
  font-weight:bold;
  text-shadow:2px 2px 6px #000;
  padding-left:16px;
  margin-bottom:14px;
  margin-top:30px;
">
  Livre des règles
</h1>

<hr>

<table class="roles-grid" role="presentation" aria-label="Livre des règles">
  <tr>
    <!-- Les bases -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./bases.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Les bases</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Les bases du jeu Blood on the Clocktower, tout ce que vous devez savoir</span>
      </a>
    </td>

    <!-- Découvrir le jeu -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./blood_on_the_clocktower.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Découvrir le jeu</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Son créateur et l'esprit du jeu</span>
      </a>
    </td>

    <!-- Explications des règles -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./regles.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Explications des règles</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Univers, signaux, déroulé</span>
      </a>
    </td>
  </tr>

  <tr>
    <!-- Répartition du village -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./repartition.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Répartition du village</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Configuration officielle</span>
      </a>
    </td>

    <!-- Mise en place -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./installation.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Mise en place</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Mener une partie étape par étape</span>
      </a>
    </td>

    <!-- Mener une Partie -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./menerunepartie.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Mener une Partie</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Le guide complet pour orchestrer toutes les phases</span>
      </a>
    </td>
  </tr>

  <tr>
    <!-- Capacités -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./capacite.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Capacités</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Quand et comment elles s’appliquent</span>
      </a>
    </td>

    <!-- États -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./etats.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">États</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Ivresse, empoisonnement…</span>
      </a>
    </td>

    <!-- Teensyville -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./teensyville.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Teensyville</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Format pour 5–6 joueurs</span>
      </a>
    </td>
  </tr>

  <tr>
    <!-- Outil de script -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./outildescript.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Outil de script</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Créer des scripts personnalisés</span>
      </a>
    </td>

    <!-- Dans la boîte de jeu (NOUVEAU) -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./boite.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Dans la boîte de jeu</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Qu'est-ce qu'il ya dans la boîte de jeu ?</span>
      </a>
    </td>

    <!-- Case vide invisible -->
    <td style="background: transparent !important; border: none !important; box-shadow: none !important;"></td>
  </tr>
</table>


<!-- Guides pour les Conteurs -->
<h1 style="
  color:#b58b52;
  font-size:20px;
  font-weight:bold;
  text-shadow:2px 2px 6px #000;
  padding-left:16px;
  margin-bottom:14px;
  margin-top:30px;
">
  Guides pour les Conteurs & Conteuses par Steven Medway & Emma
</h1>

<hr>

<table class="roles-grid" role="presentation" aria-label="Guides pour les Conteurs & Conteuses">
  <tr>
    <!-- La Folie & la Pixie -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./foliepixie.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Conter la Folie & la Pixie</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Guide pour la folie & la Pixie par Steven Medway</span>
      </a>
    </td>

    <!-- Conter l'Athée -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./athee.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Conter l'Athée</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Guide pour conter l’Athée par Steven Medway</span>
      </a>
    </td>

    <!-- Conter la Grande Prêtresse -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./grandepretresse.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Conter la Grande Prêtresse</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Guide pour conter la Grande Prêtresse par Emma</span>
      </a>
    </td>
  </tr>

  <tr>
    <!-- Conter la Légion -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./legion.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Conter la Légion</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Guide pour conter la Légion par Steven Medway</span>
      </a>
    </td>

    <!-- Conter le Yaggablabla -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./Yaggablabla.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Conter le Yaggablabla</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Guide pour conter le Yaggablabla par Steven Medway</span>
      </a>
    </td>

    <!-- Conter Laissez un faire -->
    <td style="height: auto !important; min-height: 220px; vertical-align: top;">
      <a href="./laissezunfaire.html" style="display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 100%; min-height: 200px; padding: 20px 12px; text-decoration: none !important; box-sizing: border-box;">
        <div style="display: flex; flex-direction: column; align-items: center;">
          <span class="rg-media" style="margin-bottom: 12px;">
            <img src="./images/logomini.png" alt="Icone BotC" style="width:100px; height:auto; opacity:0.95; display:block; margin: 0 auto;">
          </span>
          <span class="rg-title" style="font-size:18px; font-weight:bold; line-height:1.2; margin-bottom:8px; text-align:center;">Conter Laissez un faire</span>
        </div>
        <span class="rules-sub" style="display:block; font-size:13px; opacity:0.85; margin:0; text-align:center; line-height:1.3;">Guide pour conter le script : Laissez un faire par Steven Medway</span>
      </a>
    </td>
  </tr>
</table>



<!-- ====== SCRIPTS PERSONNALISÉS ====== -->
<style>
.scripts-grid {
    display: flex;
    justify-content: flex-start;
    flex-wrap: wrap;
    gap: 30px;
    margin: 26px 0 12px 0;
    width: 100%;
}

  .home-card {
    display: inline-block;
    text-decoration: none;
    border-radius: 14px;
    overflow: hidden;
    border: 1px solid rgba(181,139,82,0.28);
    background: rgba(0,0,0,0.45);
    box-shadow: 0 6px 18px rgba(0,0,0,0.28);
    transition: transform .18s ease, box-shadow .18s ease, border-color .18s ease, background .18s ease;
    width: 100%;
    max-width: 290px;
    text-align: center;
  }

  .home-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 10px 24px rgba(0,0,0,0.38);
    border-color: rgba(212,167,106,0.55);
    background: rgba(255,255,255,0.04);
  }

  .home-card img {
    display: block;
    width: 100%;
    height: auto;
    aspect-ratio: 4 / 3;
    object-fit: contain;
    background: rgba(0,0,0,0.25);
  }

  .home-card .home-title {
    display: block;
    padding: 10px 10px 4px 10px;
    color: #b58b52;
    font-weight: 700;
    font-size: 20px;
    text-decoration: none;
    letter-spacing: .2px;
  }

  /* Nouveau style pour la description de la carte */
  .home-card .home-desc {
    display: block;
    padding: 0 12px 14px 12px;
    color: #e0c99d;
    font-size: 13.5px;
    line-height: 1.4;
    font-style: italic;
  }
</style>

<h2 style="
  color:#b58b52;
  font-weight:bold;
  font-size:20px;
  text-shadow:2px 2px 6px #000;
  padding-left:16px;
  margin-bottom:14px;
">
  Scripts personnalisés
</h2>

<hr>

<div class="scripts-grid">

  <!-- Scripts personnalisés -->
  <a class="home-card" href="/botc-fr-bambi/scripts.html" aria-label="Collection de scripts personnalisés">
    <img src="./images/Icon_mezepheles.png" alt="Collection de scripts personnalisés" style="opacity:.9;">
    <span class="home-title">Collection de scripts personnalisés</span>
    <span class="home-desc">Sélection de scripts testés et expérimentés avec illustration.</span>
  </a>

</div>
<!-- ====== /SCRIPTS PERSONNALISÉS ====== -->

<div style="
  width:100%;
  margin:40px 0;
  padding:25px 20px;
  text-align:left;
  border:1px solid rgba(212,167,106,0.3);
  border-radius:10px;
  background-color:rgba(0,0,0,0.45);
  box-shadow:0 0 12px rgba(0,0,0,0.4);
">

  <h2 style="
    color:#b58b52;
    font-weight:bold;
    font-size:20px;
    margin-bottom:10px;
  ">
     Ressources en ligne pour Blood on the Clocktower
  </h2>

  <!-- Petite icône Blood on the Clocktower -->
  <img src="./images/logomini.png"
       alt="Blood on the Clocktower"
       style="width:65px; height:auto; margin-bottom:12px; opacity:0.95; display:block;">

  <p style="color:#e0c99d; font-size:18px; margin-bottom:18px;">
     Le jeu <span style="color:#d4a76a; font-weight:bold;">Blood on the Clocktower</span>
     a été créé par <span style="color:#d4a76a; font-weight:bold;">The Pandemonium Institute</span>.
  </p>

  <ul style="
    list-style:none;
    padding-left:0;
    font-size:16px;
    color:#e0c99d;
  ">
    
    <!-- LIENS EN PREMIER -->
    <li>
      <a href="https://bloodontheclocktower.com/" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Site Officiel Blood on the Clocktower 
      </a>
    </li>

   <li>
      <a href="https://wiki.bloodontheclocktower.com/Main_Page" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Wiki officiel The Pandemonium Institute
      </a>
    </li>

    <!-- LIENS DÉJÀ EXISTANTS -->
    <li>
      <a href="https://botc.app/" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Application officielle pour jouer en ligne 
      </a>
    </li>


   <li>
      <a href="https://script.bloodontheclocktower.com/" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Outil officiel de création de scripts
      </a>
    </li>

  
    <li>
      <a href="https://www.botcscripts.com" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Librairie communautaire des scripts BotC
      </a>
    </li>

    <li>
      <a href="https://botc.letshare.fun/?lang=fr" target="_blank" rel="noopener noreferrer"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         BOTC Script Tool par Onion – imprimer la fiche des personnages et l’ordre de nuit séparément
      </a>
    </li>


    <li>
      <a href="https://savant.thegrim.gg/" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Générateur d’informations pour le rôle du Savant
      </a>
    </li>

    <!-- YOUTUBE -->
    <li>
      <a href="https://www.youtube.com/@BloodontheClocktower" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         YouTube  
      </a>
    </li>

    <!-- TWITCH OFFICIEL -->
    <li>
      <a href="https://www.twitch.tv/thepandemoniuminstitute" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
        Twitch 
      </a>
    </li>

    <!-- INSTAGRAM -->
    <li>
      <a href="https://www.instagram.com/stories/bloodontheclocktower/" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Instagram 
      </a>
    </li>

    <!-- PATREON -->
    <li>
      <a href="https://www.patreon.com/c/botconline/posts" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Patreon 
      </a>
    </li>

    <!-- CONTACT OFFICIEL -->
    <li>
      <a href="mailto:butler@bloodontheclocktower.com"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Contact : butler@bloodontheclocktower.com
      </a>
    </li>

  </ul>

</div>


<div style="
  width:100%;
  margin:40px 0;
  padding:25px 20px;
  text-align:left;
  border:1px solid rgba(212,167,106,0.3);
  border-radius:10px;
  background-color:rgba(0,0,0,0.45);
  box-shadow:0 0 12px rgba(0,0,0,0.4);
">

  <h2 style="color:#b58b52; font-weight:bold; font-size:18px; margin-bottom:10px;">
     Open Sesame Games
  </h2>

  <!-- Petite icône Open Sesame Games -->
  <img src="./images/opensesamegames.jpg"
       alt="Open Sesame Games"
       style="width:65px; height:auto; margin-bottom:15px; opacity:0.95; display:block;">

  <p style="color:#e0c99d; font-size:16px; margin-bottom:15px;">
     <span style="color:#d4a76a; font-weight:bold;">Le jeu Blood on the Clocktower en français</span> est édité par Open Sesame Games.
  </p>

  <ul style="list-style:none; padding-left:0; font-size:16px; color:#e0c99d;">

    <li>
      <a href="https://open-sesame.games" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Site officiel Open Sesame Games
      </a>
    </li>

 <li>
      <a href="https://discord.gg/tbJJfqew82" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Discord 
      </a>
    </li>


    <li>
      <a href="https://www.youtube.com/@opensesamegames1793" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         YouTube 
      </a>
    </li>

    <li>
      <a href="https://www.instagram.com/opensesamegames/" target="_blank"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Instagram 
      </a>
    </li>

    <li>
      <a href="mailto:contact@open-sesame.games"
         style="color:#ffb84d; font-weight:bold; text-decoration:none;">
         Contact : contact@open-sesame.games
      </a>
    </li>

  </ul>

</div>



<div style="
  width:100%;
  margin:40px 0;
  padding:25px 20px;
  text-align:left;
  border:1px solid rgba(212,167,106,0.3);
  border-radius:10px;
  background-color:rgba(0,0,0,0.45);
  box-shadow:0 0 12px rgba(0,0,0,0.4);
">

  <h2 style="color:#b58b52; font-weight:bold; font-size:18px; margin-bottom:10px;">
    Wiki Francophone Communautaire
  </h2>

  <!-- Petit icône communauté -->
  <img src="./images/bambibluepotato.png"
       alt="Communauté Bambi Blue Potato Clocktower"
       style="width:100px; height:auto; margin-bottom:15px; opacity:0.9; display:block;">

  <ul style="list-style:none; padding-left:0; font-size:16px; color:#e0c99d;">
    <li> <a href="https://discord.gg/tGDVmZfZpE" target="_blank" style="color:#ffb84d; font-weight:bold; text-decoration:none;">Discord</a></li>
    <li> <a href="https://www.youtube.com/@Bambipotato" target="_blank" style="color:#ffb84d; font-weight:bold; text-decoration:none;">YouTube</a></li>
    <li> <a href="https://www.twitch.tv/bambibluepotato" target="_blank" style="color:#ffb84d; font-weight:bold; text-decoration:none;">Twitch</a></li>
    <li> <a href="https://www.instagram.com/bambibluepotato/" target="_blank" style="color:#ffb84d; font-weight:bold; text-decoration:none;">Instagram</a></li>
  </ul>

  <!-- Ligne de contact -->
  <p style="
    margin-top:20px;
    font-size:16px;
    color:#e0c99d;
    line-height:1.6;
  ">
    Pour toute question ou amélioration du wiki, vous pouvez me contacter : <a href="mailto:bambibluepotato@gmail.com"
       style="color:#ffb84d; font-weight:bold; text-decoration:none;">
       BambiBluePotato
    </a>
  </p>

</div>


<div style="text-align:left; margin-top:40px; line-height:1.8; border:1px solid rgba(212,167,106,0.3); border-radius:10px; padding:25px; box-shadow:0 0 12px rgba(0,0,0,0.4); background-color:rgba(0,0,0,0.45);">

  <h2 style="color:#d4a76a; font-size:22px; font-weight:bold; text-shadow:1px 1px 4px #000; margin-top:0;">
    Jouer en personne ou en ligne ?
  </h2>

  <p style="font-size:18px; color:#e0c99d;">
    Que vous découvriez <em>Blood on the Clocktower</em> autour d’une table ou à distance,  
    ce wiki est là pour vous aider à organiser des parties passionnantes, accessibles et équilibrées.
  </p>

  <p style="font-size:18px; color:#e0c99d;">
    Chaque communauté, qu’elle soit locale ou en ligne, est encouragée à jouer dans un
    <span style="color:#d4a76a; font-weight:bold;">cadre bienveillant, respectueux et sain</span>,  
    où le plaisir de jeu, la confiance et l’inclusivité priment toujours sur la compétition.
  </p>

  <p style="font-size:18px; color:#e0c99d;">
    Si vous souhaitez jouer en personne dans cette ambiance conviviale,  
    plusieurs groupes francophones organisent régulièrement des parties :
  </p>

 <ul style="color:#e0c99d; font-size:18px; line-height:1.9; margin-left:20px;">
  <li>
    <strong>Paris 1<sup>er</sup></strong> <span style="color:#d4a76a; margin:0 4px;">→</span> 
    <a href="https://dernierbar.com/pages/paris"
       target="_blank" rel="noopener noreferrer"
       style="color:#ffb84d; font-weight:bold; text-decoration:none;">
      Dernier Bar avant la Fin du Monde
    </a>
    (avec 
    <a href="https://discord.gg/tGDVmZfZpE"
       target="_blank" rel="noopener noreferrer"
       style="color:#7289da; font-weight:bold; text-decoration:underline;">
      Bambi
    </a> 
    en association avec 
    <a href="https://discord.gg/F7jQrtNEFF"
       target="_blank" rel="noopener noreferrer"
       style="color:#7289da; font-weight:bold; text-decoration:underline;">
      La Meute 🐺
    </a>)
  </li>
  <li>
    <strong>Paris BotC Meetup (Paris 6<sup>e</sup>)</strong> <span style="color:#d4a76a; margin:0 4px;">→</span> 
    <a href="https://www.meetup.com/blood-on-the-clocktower-paris/"
       target="_blank" rel="noopener noreferrer"
       style="color:#ffb84d; font-weight:bold; text-decoration:none;">
      Les Caves Alliées
    </a>
  </li>
  <li>
    <strong>Paris 15<sup>e</sup></strong> <span style="color:#d4a76a; margin:0 4px;">→</span> 
    <a href="https://from-scratch-meet.com/evenements.html"
       target="_blank" rel="noopener noreferrer"
       style="color:#ffb84d; font-weight:bold; text-decoration:none;">
      From Scratch
    </a> 
    (avec Tony de 
    <a href="https://discord.gg/F7jQrtNEFF"
       target="_blank" rel="noopener noreferrer"
       style="color:#7289da; font-weight:bold; text-decoration:underline;">
      La Meute 🐺
    </a>)
  </li>
  <li>
    <strong>Nantes</strong> <span style="color:#d4a76a; margin:0 4px;">→</span> 
    <a href="https://www.meetup.com/blood-on-the-clocktower-nantes/"
       target="_blank" rel="noopener noreferrer"
       style="color:#ffb84d; font-weight:bold; text-decoration:none;">
      Meetup
    </a>
  </li>
  <li>
    <strong>Toulouse</strong> <span style="color:#d4a76a; margin:0 4px;">→</span> 
    <a href="https://discord.gg/J9GaUV9B9n"
       target="_blank" rel="noopener noreferrer"
       style="color:#ffb84d; font-weight:bold; text-decoration:none;">
      Avec Katie (Board Game Siren)
    </a>
  </li>
</ul>


</div>

  <!-- Séparation visuelle nette --> 
  <hr style="margin:22px 0; width:50%; border:1px solid rgba(212,167,106,0.25);">

  <p style="font-size:16px; color:#e0c99d; text-align:left; max-width:980px; margin:20px 0 10px 0; line-height:1.7;">
  Ce wiki a été créé et est maintenu par <span style="color:#d4a76a; font-weight:bold;">Bambi</span> pour la communauté 
  <span style="color:#d4a76a; font-weight:bold;">Blood on the Clocktower</span>
  et n’a aucun but lucratif.<br>    
  Tout le contenu lié à
  <span style="color:#d4a76a; font-weight:bold;">Blood on the Clocktower</span>
  appartient à
  <span style="color:#d4a76a; font-weight:bold;">The Pandemonium Institute</span>.
</p>

<p style="font-size:16px; color:#e0c99d; text-align:left; max-width:980px; margin:10px 0 0 0; line-height:1.7;">
  <span style="color:#e0c99d; font-style:italic;">Soutenez les éditeurs :</span><br>
  <a href="https://bloodontheclocktower.com/"
     target="_blank" rel="noopener noreferrer"
     style="color:#d4a76a; font-weight:bold; text-decoration:none;">
    The Pandemonium Institute
  </a>
  <span style="color:#d4a76a;"> • </span>
  <a href="https://open-sesame.games/"
     target="_blank" rel="noopener noreferrer"
     style="color:#d4a76a; font-weight:bold; text-decoration:none;">
    Open Sesame Games
  </a>
</p>

<p style="font-size:16px; color:#e0c99d; text-align:left; max-width:980px; margin:10px 0 0 0; line-height:1.7;">
  <span style="color:#e0c99d; font-style:italic;">Pour me soutenir :</span><br>
  Retrouvez-moi en live sur 
  <a href="https://www.twitch.tv/bambibluepotato/"
     target="_blank" rel="noopener noreferrer"
     style="color:#d4a76a; font-weight:bold; text-decoration:none;">
    ma chaîne Twitch
  </a> !
</p>

<hr class="explication">

<p align="left" style="margin-top:30px;">
  <a href="/botc-fr-bambi/">
    <img src="images/logogold.png" alt="Accueil BotC FR" width="200">
  </a>
</p>
