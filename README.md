<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PulseWatch OS - Smartwatch</title>
  <style>
    /* Podstawowy reset stylów */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Arial, sans-serif;
    }

    body {
      background-color: #0b0d10;
      color: #ffffff;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    /* Główny kontener zegarka - wymusza układ pionowy (pasek góra -> koperta -> pasek dół) */
    .zegarek {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    /* Paski zegarka (górny i dolny) */
    .pasek-gora, .pasek-dol {
      width: 150px;
      height: 95px;
      background: linear-gradient(to bottom, #16181d, #22252c);
      border: 1px solid #2e323b;
      display: flex;
      flex-direction: column;
      justify-content: space-evenly;
      align-items: center;
    }

    .pasek-gora {
      border-radius: 20px 20px 0 0;
      border-bottom: none;
    }

    .pasek-dol {
      border-radius: 0 0 20px 20px;
      border-top: none;
    }

    /* Przetłoczenia na paskach */
    .rowek-paska {
      width: 100px;
      height: 3px;
      background-color: #111317;
      border-radius: 3px;
    }

    /* Mocowania pasków (uszy koperty) */
    .mocowanie {
      width: 170px;
      height: 12px;
      background-color: #2c2f36;
      border-left: 1px solid #3c4049;
      border-right: 1px solid #3c4049;
    }

    /* Środkowa część z kopertą i przyciskami */
    .srodek-zegarka {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Obudowa (koperta) zegarka */
    .koperta {
      width: 300px;
      height: 360px;
      background: linear-gradient(135deg, #34373e, #14161a);
      border-radius: 55px;
      padding: 14px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.8);
    }

    /* Ekran OLED */
    .ekran {
      width: 100%;
      height: 100%;
      background-color: #0c0e12;
      border-radius: 42px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      border: 1px solid #252830;
    }

    /* Przyciski z boku obudowy */
    .przyciski-boczne {
      position: absolute;
      left: 100%;
      top: 50%;
      transform: translateY(-50%);
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .koronka {
      width: 14px;
      height: 48px;
      background-color: #3d414a;
      border: none;
      border-radius: 0 8px 8px 0;
      cursor: pointer;
    }

    .przycisk-boczny {
      width: 10px;
      height: 32px;
      background-color: #2d3038;
      border: none;
      border-radius: 0 6px 6px 0;
      cursor: pointer;
    }

    .koronka:hover, .przycisk-boczny:hover {
      background-color: #00e5ff;
    }

    /* Górny pasek stanu (godzina i bateria) */
    .pasek-stanu {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 12px;
      color: #a0aab2;
    }

    .bateria {
      display: flex;
      align-items: center;
      gap: 3px;
      color: #ffffff;
      font-weight: bold;
    }

    /* System przełączania widoków (aplikacji) */
    .widok {
      display: none;
      flex: 1;
      flex-direction: column;
      justify-content: space-between;
      padding: 8px 0;
    }

    .widok.aktywny {
      display: flex;
    }

    /* WIDOK 1: Tarcza główna */
    .tarcza-gora {
      text-align: center;
    }

    .data {
      font-size: 12px;
      color: #00e5ff;
      text-transform: uppercase;
      font-weight: bold;
    }

    .godzina-duza {
      font-size: 46px;
      font-weight: bold;
      margin-top: 2px;
    }

    .pierscienie {
      display: flex;
      justify-content: center;
      align-items: center;
      position: relative;
    }

    .ikona-srodek {
      position: absolute;
      color: #00e5ff;
      display: flex;
    }

    .skroty-dol {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .kafelek {
      background-color: #1e2024;
      border: none;
      color: white;
      padding: 10px;
      border-radius: 12px;
      font-size: 13px;
      font-weight: bold;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .kafelek:hover {
      background-color: #2a2d34;
    }

    /* WIDOK 2: Menu aplikacji (siatka 3x2) */
    .tytul-sekcji {
      text-align: center;
      font-size: 12px;
      color: #a0aab2;
      text-transform: uppercase;
      margin-bottom: 10px;
    }

    .siatka-aplikacji {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      text-align: center;
    }

    .ikona-app {
      background: none;
      border: none;
      color: #d0d7de;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 5px;
      font-size: 11px;
    }

    .kolko-ikony {
      width: 48px;
      height: 48px;
      border-radius: 50%;
      background-color: #1e2024;
      display: flex;
      justify-content: center;
      align-items: center;
      transition: transform 0.2s;
    }

    .ikona-app:hover .kolko-ikony {
      transform: scale(1.08);
    }

    /* WIDOK 3: Tętno */
    .naglowek-app {
      display: flex;
      justify-content: space-between;
      font-size: 13px;
      font-weight: bold;
    }

    .tetno-wynik {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      font-size: 40px;
      font-weight: bold;
    }

    .tetno-wynik .jednostka {
      font-size: 14px;
      color: #a0aab2;
    }

    .wykres-slupki {
      background-color: #1e2024;
      padding: 10px;
      border-radius: 12px;
    }

    .slupki {
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      height: 50px;
      gap: 6px;
    }

    .slupek {
      width: 100%;
      background-color: #ff4d6d;
      border-radius: 4px;
    }

    .statystyki-dol {
      display: flex;
      justify-content: space-between;
      font-size: 11px;
      color: #a0aab2;
      margin-top: 6px;
    }

    /* WIDOK 4: Aktywność */
    .lista-kart {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .karta-info {
      background-color: #1e2024;
      padding: 10px;
      border-radius: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 13px;
    }

    .etykieta-z-kropka {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .kropka {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      display: inline-block;
    }

    /* WIDOK 5: Muzyka */
    .odtwarzacz-info {
      background-color: #1e2024;
      padding: 12px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .okladka {
      width: 48px;
      height: 48px;
      background: linear-gradient(45deg, #00e5ff, #005f73);
      border-radius: 8px;
      display: flex;
      justify-content: center;
      align-items: center;
      color: #001f24;
    }

    .pasek-postepu {
      width: 100%;
      height: 6px;
      background-color: #282a2e;
      border-radius: 4px;
      overflow: hidden;
    }

    .postep-wypelnienie {
      width: 40%;
      height: 100%;
      background-color: #00e5ff;
    }

    .sterowanie-muzyka {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 15px;
    }

    .btn-muzyka {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      border: none;
      background-color: #1e2024;
      color: white;
      cursor: pointer;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .btn-muzyka:hover {
      background-color: #2c2f36;
    }

    .btn-play {
      width: 48px;
      height: 48px;
      background-color: #00e5ff;
      color: #000000;
    }

    .btn-play:hover {
      background-color: #33ebff;
    }

    /* WIDOK 6: Pogoda */
    .pogoda-teraz {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .prognoza-godziny {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      background-color: #1e2024;
      padding: 10px;
      border-radius: 12px;
      text-align: center;
      font-size: 12px;
    }

    .ikona-prognoza {
      display: flex;
      justify-content: center;
      margin: 4px 0;
    }

    /* WIDOK 7: Powiadomienia */
    .powiadomienie {
      background-color: #1e2024;
      padding: 10px;
      border-radius: 12px;
      font-size: 12px;
    }

    .powiadomienie-naglowek {
      display: flex;
      justify-content: space-between;
      color: #00e5ff;
      font-weight: bold;
      margin-bottom: 4px;
    }

    /* WIDOK 8: Stoper */
    .stoper-czas {
      font-size: 42px;
      font-weight: bold;
      text-align: center;
    }

    .stoper-przyciski {
      display: flex;
      justify-content: center;
      gap: 10px;
    }

    .btn-stoper {
      padding: 8px 18px;
      border-radius: 20px;
      border: none;
      font-weight: bold;
      cursor: pointer;
    }

    .btn-reset {
      background-color: #1e2024;
      color: white;
    }

    .btn-start {
      background-color: #00e5ff;
      color: black;
    }

    /* Dolny pasek powrotu do tarczy */
    .dolny-pasek {
      display: flex;
      justify-content: center;
      padding-top: 4px;
    }

    .pasek-home {
      width: 50px;
      height: 4px;
      background-color: #444851;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }

    .pasek-home:hover {
      background-color: #ffffff;
    }
  </style>
</head>
<body>

  <div class="zegarek">
    <!-- Górny pasek -->
    <div class="pasek-gora">
      <div class="rowek-paska"></div>
      <div class="rowek-paska"></div>
      <div class="rowek-paska"></div>
    </div>
    <div class="mocowanie"></div>

    <!-- Koperta i przyciski -->
    <div class="srodek-zegarka">
      <div class="koperta">
        <div class="ekran">
          
          <!-- Górny pasek stanu -->
          <div class="pasek-stanu">
            <span id="status-godzina">10:42</span>
            <span class="bateria">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="#22ef7e">
                <path d="M11 21h-1l1-7H7.5c-.88 0-.33-.75-.31-.78C8.48 10.94 10.42 7.54 13.01 3h1l-1 7h3.51c.4 0 .62.19.4.66C12.97 17.55 11 21 11 21z"/>
              </svg>
              84%
            </span>
          </div>

          <!-- 1. TARCZA GŁÓWNA -->
          <div class="widok aktywny" id="widok-tarcza">
            <div class="tarcza-gora">
              <div class="data" id="tarcza-data">Środa, 14 Maj</div>
              <div class="godzina-duza" id="tarcza-godzina">10:42</div>
            </div>

            <!-- Pierścienie aktywności (SVG) -->
            <div class="pierscienie">
              <svg width="110" height="110" viewBox="0 0 100 100" style="transform: rotate(-90deg);">
                <circle cx="50" cy="50" r="44" fill="none" stroke="#282a2e" stroke-width="6" />
                <circle cx="50" cy="50" r="44" fill="none" stroke="#22ef7e" stroke-width="6" stroke-dasharray="276" stroke-dashoffset="55" stroke-linecap="round" />
                
                <circle cx="50" cy="50" r="34" fill="none" stroke="#282a2e" stroke-width="6" />
                <circle cx="50" cy="50" r="34" fill="none" stroke="#00e5ff" stroke-width="6" stroke-dasharray="213" stroke-dashoffset="64" stroke-linecap="round" />
                
                <circle cx="50" cy="50" r="24" fill="none" stroke="#282a2e" stroke-width="6" />
                <circle cx="50" cy="50" r="24" fill="none" stroke="#ff4d6d" stroke-width="6" stroke-dasharray="150" stroke-dashoffset="30" stroke-linecap="round" />
              </svg>
              <span class="ikona-srodek">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="#00e5ff">
                  <path d="M13.49 5.48c1.1 0 2-.9 2-2s-.9-2-2-2-2 .9-2 2 .9 2 2 2zm-3.6 13.9l1-4.4 2.1 2v6h2v-7.5l-2.1-2 .6-3c1.3 1.5 3.3 2.5 5.5 2.5v-2c-1.9 0-3.5-1-4.3-2.4l-1-1.6c-.4-.6-1-1-1.7-1-.3 0-.5.1-.8.1l-5.2 2.2v4.7h2v-3.4l1.8-.7-1.6 8.1-4.9-1-.4 2 7 1.4z"/>
                </svg>
              </span>
            </div>

            <!-- Skróty na dole tarczy -->
            <div class="skroty-dol">
              <button class="kafelek" onclick="pokazWidok('widok-tetno')">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="#ffb3b6">
                  <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                </svg>
                72 BPM
              </button>
              <button class="kafelek" onclick="pokazWidok('widok-aktywnosc')">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="#22ef7e">
                  <path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/>
                </svg>
                7 420
              </button>
            </div>
          </div>

          <!-- 2. MENU APLIKACJI -->
          <div class="widok" id="widok-menu">
            <div class="tytul-sekcji">Aplikacje</div>
            <div class="siatka-aplikacji">
              <button class="ikona-app" onclick="pokazWidok('widok-tetno')">
                <div class="kolko-ikony" style="background-color: rgba(199, 0, 58, 0.25);">
                  <svg width="22" height="22" viewBox="0 0 24 24" fill="#ffb3b6">
                    <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                  </svg>
                </div>
                <span>Tętno</span>
              </button>
              <button class="ikona-app" onclick="pokazWidok('widok-aktywnosc')">
                <div class="kolko-ikony" style="background-color: rgba(34, 239, 126, 0.2);">
                  <svg width="22" height="22" viewBox="0 0 24 24" fill="#22ef7e">
                    <path d="M13.49 5.48c1.1 0 2-.9 2-2s-.9-2-2-2-2 .9-2 2 .9 2 2 2zm-3.6 13.9l1-4.4 2.1 2v6h2v-7.5l-2.1-2 .6-3c1.3 1.5 3.3 2.5 5.5 2.5v-2c-1.9 0-3.5-1-4.3-2.4l-1-1.6c-.4-.6-1-1-1.7-1-.3 0-.5.1-.8.1l-5.2 2.2v4.7h2v-3.4l1.8-.7-1.6 8.1-4.9-1-.4 2 7 1.4z"/>
                  </svg>
                </div>
                <span>Aktywność</span>
              </button>
              <button class="ikona-app" onclick="pokazWidok('widok-muzyka')">
                <div class="kolko-ikony" style="background-color: rgba(0, 229, 255, 0.2);">
                  <svg width="22" height="22" viewBox="0 0 24 24" fill="#00e5ff">
                    <path d="M12 3v10.55c-.59-.34-1.27-.55-2-.55-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4V7h4V3h-6z"/>
                  </svg>
                </div>
                <span>Muzyka</span>
              </button>
              <button class="ikona-app" onclick="pokazWidok('widok-pogoda')">
                <div class="kolko-ikony" style="background-color: rgba(195, 245, 255, 0.2);">
                  <svg width="22" height="22" viewBox="0 0 24 24" fill="#c3f5ff">
                    <path d="M6.76 4.84l-1.8-1.79-1.41 1.41 1.79 1.79 1.42-1.41zM4 10.5H1v2h3v-2zm9-9.95h-2V3.5h2V.55zm7.45 3.91l-1.41-1.41-1.79 1.79 1.41 1.41 1.79-1.79zm-3.21 13.7l1.79 1.8 1.41-1.41-1.8-1.79-1.4 1.4zM20 10.5v2h3v-2h-3zm-8-5c-3.31 0-6 2.69-6 6s2.69 6 6 6 6-2.69 6-6-2.69-6-6-6zm-1 16.95h2V19.5h-2v2.95zm-7.45-3.91l1.41 1.41 1.79-1.8-1.41-1.41-1.79 1.8z"/>
                  </svg>
                </div>
                <span>Pogoda</span>
              </button>
              <button class="ikona-app" onclick="pokazWidok('widok-alerty')">
                <div class="kolko-ikony" style="background-color: rgba(255, 179, 182, 0.2);">
                  <svg width="22" height="22" viewBox="0 0 24 24" fill="#ffb3b6">
                    <path d="M12 22c1.1 0 2-.9 2-2h-4c0 1.1.89 2 2 2zm6-6v-5c0-3.07-1.64-5.64-4.5-6.32V4c0-.83-.67-1.5-1.5-1.5s-1.5.67-1.5 1.5v.68C7.63 5.36 6 7.92 6 11v5l-2 2v1h16v-1l-2-2z"/>
                  </svg>
                </div>
                <span>Alerty</span>
              </button>
              <button class="ikona-app" onclick="pokazWidok('widok-stoper')">
                <div class="kolko-ikony" style="background-color: #282a2e;">
                  <svg width="22" height="22" viewBox="0 0 24 24" fill="#ffffff">
                    <path d="M15 1H9v2h6V1zm-4 13h2V8h-2v6zm8.03-6.61l1.42-1.42c-.43-.51-.9-.99-1.41-1.41l-1.42 1.42C16.07 4.74 14.12 4 12 4c-4.97 0-9 4.03-9 9s4.02 9 9 9 9-4.03 9-9c0-2.12-.74-4.07-1.97-5.61zM12 20c-3.87 0-7-3.13-7-7s3.13-7 7-7 7 3.13 7 7-3.13 7-7 7z"/>
                  </svg>
                </div>
                <span>Stoper</span>
              </button>
            </div>
          </div>

          <!-- 3. TĘTNO -->
          <div class="widok" id="widok-tetno">
            <div class="naglowek-app">
              <span style="color: #ffb3b6;">Tętno</span>
              <span style="color: #a0aab2;">Spoczynek</span>
            </div>
            <div class="tetno-wynik">
              <svg width="34" height="34" viewBox="0 0 24 24" fill="#ffb3b6">
                <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
              </svg>
              <div>72 <span class="jednostka">BPM</span></div>
            </div>
            <div class="wykres-slupki">
              <div class="slupki">
                <div class="slupek" style="height: 40%;"></div>
                <div class="slupek" style="height: 65%;"></div>
                <div class="slupek" style="height: 50%;"></div>
                <div class="slupek" style="height: 90%;"></div>
                <div class="slupek" style="height: 60%;"></div>
                <div class="slupek" style="height: 45%;"></div>
                <div class="slupek" style="height: 75%;"></div>
              </div>
              <div class="statystyki-dol">
                <span>Min: 58</span>
                <span>Śr: 72</span>
                <span>Maks: 118</span>
              </div>
            </div>
          </div>

          <!-- 4. AKTYWNOŚĆ -->
          <div class="widok" id="widok-aktywnosc">
            <div style="color: #22ef7e; font-weight: bold; font-size: 13px;">Aktywność dzisiaj</div>
            <div class="lista-kart">
              <div class="karta-info">
                <span class="etykieta-z-kropka"><span class="kropka" style="background-color: #22ef7e;"></span> Ruch</span>
                <span style="color: #22ef7e;">485 / 600 kcal</span>
              </div>
              <div class="karta-info">
                <span class="etykieta-z-kropka"><span class="kropka" style="background-color: #00e5ff;"></span> Ćwiczenia</span>
                <span style="color: #00e5ff;">24 / 30 min</span>
              </div>
              <div class="karta-info">
                <span class="etykieta-z-kropka"><span class="kropka" style="background-color: #c7003a;"></span> Na nogach</span>
                <span style="color: #ffb3b6;">9 / 12 godz.</span>
              </div>
            </div>
            <div style="text-align: center; font-size: 11px; color: #a0aab2;">7 420 kroków · 5,4 km</div>
          </div>

          <!-- 5. MUZYKA -->
          <div class="widok" id="widok-muzyka">
            <div class="odtwarzacz-info">
              <div class="okladka">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="#001f24">
                  <path d="M12 3v10.55c-.59-.34-1.27-.55-2-.55-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4V7h4V3h-6z"/>
                </svg>
              </div>
              <div>
                <div id="tytul-piosenki" style="font-weight: bold; font-size: 14px;">Nocny Puls</div>
                <div id="autor-piosenki" style="color: #a0aab2; font-size: 12px;">Klara Nova</div>
              </div>
            </div>
            <div class="pasek-postepu">
              <div class="postep-wypelnienie"></div>
            </div>
            <div class="sterowanie-muzyka">
              <button class="btn-muzyka" onclick="poprzedniUtwor()">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M6 6h2v12H6zm3.5 6l8.5 6V6z"/>
                </svg>
              </button>
              <button class="btn-muzyka btn-play" id="ikona-play" onclick="przelaczMuzyke()">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M8 5v14l11-7z"/>
                </svg>
              </button>
              <button class="btn-muzyka" onclick="nastepnyUtwor()">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M6 18l8.5-6L6 6v12zM16 6v12h2V6h-2z"/>
                </svg>
              </button>
            </div>
          </div>

          <!-- 6. POGODA -->
          <div class="widok" id="widok-pogoda">
            <div class="pogoda-teraz">
              <div>
                <div style="color: #a0aab2; font-size: 13px;">Warszawa</div>
                <div style="font-size: 42px; font-weight: bold;">21°C</div>
                <div style="color: #00e5ff; font-size: 12px;">Słonecznie</div>
              </div>
              <svg width="44" height="44" viewBox="0 0 24 24" fill="#c3f5ff">
                <path d="M6.76 4.84l-1.8-1.79-1.41 1.41 1.79 1.79 1.42-1.41zM4 10.5H1v2h3v-2zm9-9.95h-2V3.5h2V.55zm7.45 3.91l-1.41-1.41-1.79 1.79 1.41 1.41 1.79-1.79zm-3.21 13.7l1.79 1.8 1.41-1.41-1.8-1.79-1.4 1.4zM20 10.5v2h3v-2h-3zm-8-5c-3.31 0-6 2.69-6 6s2.69 6 6 6 6-2.69 6-6-2.69-6-6-6zm-1 16.95h2V19.5h-2v2.95zm-7.45-3.91l1.41 1.41 1.79-1.8-1.41-1.41-1.79 1.8z"/>
              </svg>
            </div>
            <div class="prognoza-godziny">
              <div>
                <div style="color: #a0aab2;">12:00</div>
                <div class="ikona-prognoza">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="#c3f5ff">
                    <path d="M6.76 4.84l-1.8-1.79-1.41 1.41 1.79 1.79 1.42-1.41zM4 10.5H1v2h3v-2zm9-9.95h-2V3.5h2V.55zm7.45 3.91l-1.41-1.41-1.79 1.79 1.41 1.41 1.79-1.79zm-3.21 13.7l1.79 1.8 1.41-1.41-1.8-1.79-1.4 1.4zM20 10.5v2h3v-2h-3zm-8-5c-3.31 0-6 2.69-6 6s2.69 6 6 6 6-2.69 6-6-2.69-6-6-6zm-1 16.95h2V19.5h-2v2.95zm-7.45-3.91l1.41 1.41 1.79-1.8-1.41-1.41-1.79 1.8z"/>
                  </svg>
                </div>
                <div>22°</div>
              </div>
              <div>
                <div style="color: #a0aab2;">15:00</div>
                <div class="ikona-prognoza">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="#a0aab2">
                    <path d="M19.35 10.04C18.67 6.59 15.64 4 12 4 9.11 4 6.6 5.64 5.35 8.04 2.34 8.36 0 10.91 0 14c0 3.31 2.69 6 6 6h13c2.76 0 5-2.24 5-5 0-2.64-2.05-4.78-4.65-4.96z"/>
                  </svg>
                </div>
                <div>23°</div>
              </div>
              <div>
                <div style="color: #a0aab2;">18:00</div>
                <div class="ikona-prognoza">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="#00e5ff">
                    <path d="M12.34 2.02C6.59 1.82 2 6.42 2 12c0 5.52 4.48 10 10 10 3.71 0 6.93-2.02 8.66-5.02-7.51-.25-12.09-8.43-8.32-14.96z"/>
                  </svg>
                </div>
                <div>18°</div>
              </div>
            </div>
          </div>

          <!-- 7. POWIADOMIENIA -->
          <div class="widok" id="widok-alerty">
            <div style="color: #ffb3b6; font-weight: bold; font-size: 13px;">Powiadomienia</div>
            <div class="lista-kart">
              <div class="powiadomienie">
                <div class="powiadomienie-naglowek">
                  <span>Marek Kowalski</span>
                  <span style="color: #a0aab2; font-weight: normal;">2 min</span>
                </div>
                <div>Biegamy dzisiaj o 18:00 nad Wisłą?</div>
              </div>
              <div class="powiadomienie">
                <div class="powiadomienie-naglowek">
                  <span style="color: #22ef7e;">PulseWatch</span>
                  <span style="color: #a0aab2; font-weight: normal;">15 min</span>
                </div>
                <div>Osiągnięto 75% dziennego celu ruchu!</div>
              </div>
            </div>
          </div>

          <!-- 8. STOPER -->
          <div class="widok" id="widok-stoper">
            <div style="text-align: center; color: #a0aab2; font-size: 13px;">Stoper</div>
            <div class="stoper-czas" id="stoper-wynik">00:00.0</div>
            <div class="stoper-przyciski">
              <button class="btn-stoper btn-reset" onclick="resetujStoper()">Reset</button>
              <button class="btn-stoper btn-start" id="btn-stoper-start" onclick="startStopStoper()">Start</button>
            </div>
          </div>

          <!-- Dolny pasek powrotu -->
          <div class="dolny-pasek">
            <button class="pasek-home" title="Powrót do tarczy" onclick="pokazWidok('widok-tarcza')"></button>
          </div>

        </div>
      </div>

      <!-- Przyciski fizyczne po prawej stronie -->
      <div class="przyciski-boczne">
        <button class="koronka" title="Menu / Tarcza" onclick="klikKoronka()"></button>
        <button class="przycisk-boczny" title="Powrót do tarczy" onclick="pokazWidok('widok-tarcza')"></button>
      </div>
    </div>

    <!-- Dolny pasek -->
    <div class="mocowanie"></div>
    <div class="pasek-dol">
      <div class="rowek-paska"></div>
      <div class="rowek-paska"></div>
      <div class="rowek-paska"></div>
    </div>
  </div>

  <script>
    // 1. ZMIANA EKRANÓW (WIDOKÓW)
    let aktualnyWidok = 'widok-tarcza';

    function pokazWidok(idWidoku) {
      const wszystkieWidoki = document.querySelectorAll('.widok');
      wszystkieWidoki.forEach(widok => {
        widok.classList.remove('aktywny');
      });

      document.getElementById(idWidoku).classList.add('aktywny');
      aktualnyWidok = idWidoku;
    }

    function klikKoronka() {
      if (aktualnyWidok === 'widok-tarcza') {
        pokazWidok('widok-menu');
      } else {
        pokazWidok('widok-tarcza');
      }
    }

    // 2. ZEGAR I DATA NA ŻYWO
    function aktualizujZegar() {
      const teraz = new Date();
      let godziny = teraz.getHours();
      let minuty = teraz.getMinutes();

      if (godziny < 10) godziny = '0' + godziny;
      if (minuty < 10) minuty = '0' + minuty;

      const czasTekst = godziny + ':' + minuty;

      const dniTygodnia = ['Niedziela', 'Poniedziałek', 'Wtorek', 'Środa', 'Czwartek', 'Piątek', 'Sobota'];
      const miesiace = ['Sty', 'Lut', 'Mar', 'Kwi', 'Maj', 'Cze', 'Lip', 'Sie', 'Wrz', 'Paź', 'Lis', 'Gru'];
      const dataTekst = dniTygodnia[teraz.getDay()] + ', ' + teraz.getDate() + ' ' + miesiace[teraz.getMonth()];

      document.getElementById('status-godzina').textContent = czasTekst;
      document.getElementById('tarcza-godzina').textContent = czasTekst;
      document.getElementById('tarcza-data').textContent = dataTekst;
    }

    aktualizujZegar();
    setInterval(aktualizujZegar, 1000);

    // 3. ODTWARZACZ MUZYKI
    const piosenki = [
      { tytul: 'Nocny Puls', autor: 'Klara Nova' },
      { tytul: 'Elektryczny Świt', autor: 'Borys & Synths' },
      { tytul: 'Horyzont 2049', autor: 'Studio Warszawa' }
    ];
    let numerPiosenki = 0;
    let czyGra = false;

    const svgPlay = '<svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>';
    const svgPause = '<svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/></svg>';

    function zmienDanePiosenki() {
      document.getElementById('tytul-piosenki').textContent = piosenki[numerPiosenki].tytul;
      document.getElementById('autor-piosenki').textContent = piosenki[numerPiosenki].autor;
    }

    function przelaczMuzyke() {
      czyGra = !czyGra;
      const przycisk = document.getElementById('ikona-play');
      przycisk.innerHTML = czyGra ? svgPause : svgPlay;
    }

    function nastepnyUtwor() {
      numerPiosenki++;
      if (numerPiosenki >= piosenki.length) {
        numerPiosenki = 0;
      }
      zmienDanePiosenki();
    }

    function poprzedniUtwor() {
      numerPiosenki--;
      if (numerPiosenki < 0) {
        numerPiosenki = piosenki.length - 1;
      }
      zmienDanePiosenki();
    }

    // 4. STOPER
    let stoperDziala = false;
    let milisekundy = 0;
    let interwalStopera = null;

    function startStopStoper() {
      const przycisk = document.getElementById('btn-stoper-start');

      if (stoperDziala) {
        clearInterval(interwalStopera);
        stoperDziala = false;
        przycisk.textContent = 'Start';
      } else {
        stoperDziala = true;
        przycisk.textContent = 'Pauza';
        interwalStopera = setInterval(() => {
          milisekundy += 100;
          odswiezStoper();
        }, 100);
      }
    }

    function resetujStoper() {
      clearInterval(interwalStopera);
      stoperDziala = false;
      milisekundy = 0;
      odswiezStoper();
      document.getElementById('btn-stoper-start').textContent = 'Start';
    }

    function odswiezStoper() {
      let minuty = Math.floor(milisekundy / 60000);
      let sekundy = Math.floor((milisekundy % 60000) / 1000);
      let dziesiate = Math.floor((milisekundy % 1000) / 100);

      if (minuty < 10) minuty = '0' + minuty;
      if (sekundy < 10) sekundy = '0' + sekundy;

      document.getElementById('stoper-wynik').textContent = minuty + ':' + sekundy + '.' + dziesiate;
    }
  </script>

</body>
</html>
