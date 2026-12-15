<script>
  // import HamburgerMenu from './HamburgerMenu.svelte';
  import { getMaps } from './mapData.js';

  const ASSETS_BASE = `${import.meta.env.VITE_IMAGE_BASE}/home`;

  let mapSets = $state([]);
  let error = $state(null);
  let creditsOpen = $state(false);

  function showCredits() { creditsOpen = true; }

  async function loadMaps() {
    try {
      mapSets = await getMaps();
    } catch (e) {
      error = e.message;
    }
  }

  loadMaps();
</script>

<svelte:window onkeydown={(e) => { if (e.key === 'Escape') creditsOpen = false; }} />

<header>
  <div class="banner-slant-right">
    <div class="title-row">
      <h1>Mapping Maine</h1>
    </div>
    <h2>Explore this place we call Maine and learn how the land's use has changed over time.</h2>
    <p class="credits"><a href="/" onclick={(e) => { e.preventDefault(); showCredits(); }}>Credits</a></p>
  </div>
  <p class="prompt"><span class="desktop-only">Scroll for more maps.</span> Tap a map to explore.</p>
</header>

{#if error}
  <p class="error">Failed to load maps: {error}</p>
{:else if mapSets.length === 0}
  <p class="loading">Loading…</p>
{:else}
  <div class="main-menu">
    <ul>
      {#each mapSets as map}
        <li>
          <a href="#/map/{map.slug}">
            <img src="{ASSETS_BASE}/map{map.slug}.jpg" alt={map.title}>
            <h3 class="date">{map.date}</h3>
            <div class="name-block">
              <h3 class="map-name">{map.title}</h3>
              <p class="map-blurb">{map.short_description}</p>
            </div>
          </a>
        </li>
      {/each}
    </ul>
  </div>
{/if}

{#if creditsOpen}
  <div
    class="modal-overlay"
    role="presentation"
    onclick={(e) => { if (e.target === e.currentTarget) creditsOpen = false; }}
  >
    <div class="modal-box">
      <button class="modal-close" onclick={() => creditsOpen = false}>×</button>
      <h2>Credits</h2>
      <p>The Maine State Museum is grateful to Jay Clark and Bob Bistrais from the Maine Library of Geographic Information for their assistance in creating the contemporary wall map and the 2026 digital maps of Maine.</p>

      <p>Educational interactive content planning, design, and development</p>

      <h3>Maine State Museum</h3>
      <ul>
        <li>Andrew Beaupré, Curator of Archaeological Collections</li>
        <li>Angela Goebel-Bain, Curator of Historical Collections</li>
        <li>Brittany Jaarsma, Curator of Historical Collection</li> 
        <li>Zachariah Selley, Curator of Archival Collections</li>
        <li>Kate Webber, Lead Educator</li>
      </ul>

      <h3>Digital Gizmo</h3>
      <ul>
        <li>Don Button, Technical Director</li>
        <li>Juliet Jacobson, Design Director</li>
      </ul>

      <h3>Individual Map Credits:</h3>

      <div class="indi-maps">
        <h4>The Barry Lawrence Ruderman Map Collection, courtesy of Stanford University Libraries</h4>
        <ul>
          <li>Le Canada ou Nouvelle France &c. Ce qui est les plus advancé vers le Septentrion est tiré de diverses Relations des Anglois, Danois &c....1656</li>
          <li>Partie Orientale de la Nouvelle France ou du Canada, 1755</li>
        </ul>

        <h4>Lionel Pincus and Princess Firyal Map Division, The New York Public Library</h4>
        <ul>
          <li>Map of New England and New York, 1676</li>
        </ul>

        <h4>Maine Library of Geographic Information, Augusta, Maine</h4>
        <ul>
          <li>Map of Maine Lands Held by Wabanaki tribes, 2026</li>
          <li>Maine Today, 2026</li>
        </ul>

        <h4>Maine State Museum</h4>
        <ul>
          <li>“Greetings From Maine” Postcard, circa 1960</li>
        </ul>
        
        <h4>Musée des Abénakis</h4>
        <ul>
          <li>The Ndakina, the W8banaki Nation’s Territory, 2023</li>
        </ul>
        
        <h4>Osher Map Library and Smith Center for Cartographic Education, University of Southern Maine</h4>
        <ul>
          <li>The Province of Maine, From the Best Authorities, 1795</li>
          <li>Maine Entworfen von D.F. Sotzmann, 1798</li>
          <li>Maine and the Disputed Territory, 1839</li>
          <li>Colton’s Railroad & Township Map of the State of Maine, 1855</li>
          <li>Map of the State of Maine Showing Railroads, Towns, Plantations and Wild Lands, 1900</li>
          <li>State Highway Commission Map of Maine, 1935, reprinted 1936</li>
        </ul>
        
        <h4>Courtesy of M. Carlson Williams</h4>
        <ul>
          <li>Map of the District of Maine from the Latest and Best Authorities, 1815</li>
        </ul>
      </div>
    </div>
  </div>
{/if}

<style>
  header {
    height: 120px;
  }

  header div.banner-slant-right {
    background-color: #015f82;
    padding: .25em 1em 0 2em;
    height: 120px;
    position: relative;
    max-width: 25vw;
    min-width: 400px;
  }

  header div.banner-slant-right:before {
    content: "";
    position: absolute;
    right: -69.5px;
    top: 0;
    /* bottom: 0; */
    /* width: 0; */
    /* height: 0; */
    border-left: 70px solid #015f82;
    border-top: 0px solid transparent;
    border-bottom: 125px solid transparent;
  }

  header h1, header h2 {
    font-weight: 600;
    font-size: 2em;
    margin: 0;
  }

  header h2 {
    margin: 0;
    font-weight: 200;
    font-size: 1.25em;
    line-height: 1.2em;
  }

  header p.credits {
    margin: 2em 0;
    padding: 0;
  }

  header p.credits a {
    text-transform: uppercase;
  }
  
  header p.prompt {
    font-style: italic;
    font-weight: 200;
    font-size: 1.75em;
    padding: 1em;
    text-align: center;
  }

  .main-menu {
    overflow-x: scroll;
    bottom: 0;
  }

  .main-menu ul {
    list-style-type: none;
    width: max-content;
    margin-top: 15vh;
    padding: 0;
  }

  .main-menu ul li {
    display: inline-block;
    width: 20vw;
    max-width: 320px;
    height: 70vh;
    overflow: hidden;
    position: relative;
    margin-right: 3px;
  }

  /* Fill the whole tile so no gap opens above the name-block in square-ish windows */
  .main-menu ul li img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: top;
  }

  .main-menu ul li a {
    color: #ffffff;
  }

  .main-menu ul li h3.date {
    position: absolute;
    background-color: #015f82ad;
    top: -1em;
    width: 100%;
    padding: 0.5em;
    font-size: 2em;
    font-weight: 600;
  }

  .main-menu ul li a div.name-block {
    background-color: #015f82;
    /* 160px once tiles hit their 320px max width (viewport >= 1600px, e.g. the kiosk);
       grows below that as narrower tiles wrap the blurb onto more lines */
    height: max(160px, calc(160px + (1600px - 100vw) / 12));
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    padding: 1em;
  }

  .main-menu ul li h3.map-name,
  .main-menu ul li p.map-blurb {
    margin: 0;
  }

  .main-menu ul li h3.map-name {
    font-size: 1.25em;
  }

  .loading {
    padding: 1em;
  }

  /* ── Credits modal ── */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(33, 33, 33, 0.7);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 100;
  }

  .modal-box {
    background: #ffffff;
    color: rgb(30, 30, 30);
    padding: 2em;
    max-width: 600px;
    width: 90vw;
    max-height: 80vh;
    overflow-y: auto;
    position: relative;
    border-radius: 4px;
  }

  .modal-box h2 {
    margin: 0 0 1em;
    font-size: 1.75rem;
  }

  .modal-close {
    position: absolute;
    top: 0.75em;
    right: 0.75em;
    background: none;
    border: none;
    color: rgb(234, 146, 4);
    font-size: 1.75rem;
    line-height: 1;
    cursor: pointer;
    padding: 0 0.25em;
  }

  .modal-close:hover {
    color: #055082;
  }

  .indi-maps  {
    font-style: italic;
  }

  /* ── Stacked rows: narrow or short windows (phones, tablets, small laptop windows),
     where horizontal tiles leave too little map visible above the name-block ── */
  @media (max-width: 900px), (max-height: 650px) {
    header {
      height: auto;
    }

    /* Header: blue slanted bar holds only burger + title; intro text sits below */
    header div.banner-slant-right {
      min-width: unset;
      max-width: unset;
      height: auto;
      padding: 0;
      background: none;
    }

    header div.banner-slant-right:before {
      display: none;
    }

    .title-row {
      display: flex;
      align-items: center;
      gap: 0.5em;
      width: fit-content;
      background-color: #015f82;
      padding: 0.3em 2.25em 0.3em 0.75em;
      clip-path: polygon(0 0, 100% 0, calc(100% - 20px) 100%, 0 100%);
    }

    header h1 {
      font-size: 1.5rem;
    }

    header h2 {
      font-size: 1.05rem;
      font-weight: 400;
      line-height: 1.3;
      padding: 0.6em 1rem 0;
    }

    header p.credits {
      margin: 0.4em 1rem 0;
      font-size: 0.85rem;
    }

    header p.prompt {
      font-size: 1.05rem;
      font-weight: 400;
      text-align: left;
      padding: 0 1rem;
      margin: 0.5em 0 0.75em;
    }

    .desktop-only {
      display: none;
    }

    /* Map list: full-width stacked rows instead of horizontal scroll */
    .main-menu {
      overflow-x: visible;
    }

    .main-menu ul {
      width: auto;
      margin: 0;
    }

    .main-menu ul li {
      display: block;
      width: auto;
      max-width: none;
      height: auto;
      margin: 0 0 3px;
    }

    /* Grid: image fills left column; row 1 is the band (date | title), row 2 is the blurb.
       name-block becomes display: contents so title and blurb are grid items,
       which keeps the band the same height across both halves. */
    .main-menu ul li a {
      display: grid;
      grid-template-columns: 1fr 1fr;
      grid-template-rows: auto 1fr;
      min-height: 40vw;
      position: relative;
    }

    /* Absolute so the image's natural height doesn't stretch the row */
    .main-menu ul li img {
      position: absolute;
      top: 0;
      left: 0;
      width: 50%;
      height: 100%;
      object-fit: cover;
      object-position: center;
    }

    .main-menu ul li h3.date {
      grid-area: 1 / 1;
      position: relative;
      top: 0;
      width: auto;
      margin: 0;
      padding: 0.2em 0.5em;
      font-size: 1.5rem;
      display: flex;
      align-items: center;
    }

    .main-menu ul li a div.name-block {
      display: contents;
    }

    .main-menu ul li h3.map-name {
      grid-area: 1 / 2;
      background-color: #015f82;
      font-size: 1.05rem;
      line-height: 1.2;
      padding: 0.4em 0.6em;
      display: flex;
      align-items: center;
    }

    .main-menu ul li p.map-blurb {
      grid-area: 2 / 2;
      font-size: 0.9rem;
      line-height: 1.35;
      padding: 0.5em 0.6em 0.75em;
    }
  }
</style>
