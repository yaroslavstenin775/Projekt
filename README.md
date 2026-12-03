<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PulseWatch OS - Smartwatch</title>
  <!-- Import ikon Google Material Symbols -->
  <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&display=swap" rel="stylesheet">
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

    /* Klasa pomocnicza dla wypełnionych ikon (np. serce, słońce) */
    .ikona-pelna {
      font-variation-settings: 'FILL' 1;
    }

    /* Główny kontener zegarka */
    .zegarek {
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    /* Paski zegarka (górny i dolny) */
    .pasek-gora, .pasek-dol {
      width: 150px;
      height: 100px;
      background: linear-gradient(to bottom, #16181d, #22252c);
      border: 1px solid #2e323b;
    }

    .pasek-gora {
      border-radius: 20px 20px 0 0;
      border-bottom: none;
    }

    .pasek-dol {
      border-radius: 0 0 20px 20px;
      border-top: none;
    }

    /* Mocowania pasków (uszy koperty) */
    .mocowanie {
      width: 170px;
      height: 12px;
      background-color: #2c2f36;
    }

    /* Środkowa część z kopertą i przyciskami */
    .srodek-zegarka {
      position: relative;
      display: flex;
      align-items: center;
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
      right: -14px;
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
      gap: 2px;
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
      font-size: 22px;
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
      background-color: #2b2f36;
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
      gap: 8px;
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
      color: #000;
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
    <div class="pasek-gora"></div>
    <div class="mocowanie"></div>

    <!-- Koperta i przyciski -->
    <div class="srodek-zegarka">
      <div class="koperta">
        <div class="ekran">
          
          <!-- Górny pasek stanu -->
          <div class="pasek-stanu">
            <span id="status-godzina">10:42</span>
            <span class="bateria">
              <span class="material-symbols-outlined" style="font-size: 14px; color: #22ef7e;">bolt</span>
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
              <span class="material-symbols-outlined ikona-srodek">directions_run</span>
            </div>

            <!-- Skróty na dole tarczy -->
            <div class="skroty-dol">
              <button class="kafelek" onclick="pokazWidok('widok-tetno')">
                <span class="material-symbols-outlined ikona-pelna" style="color: #ffb3b6; font-size: 16px;">favorite</span>
                72 BPM
              </button>
              <button class="kafelek" onclick="pokazWidok('widok-aktywnosc')">
                <span class="material-symbols-outlined" style="color: #22ef7e; font-size: 16px;">file_download_done</span>
                7 420
              </button>
            </div>
          </div>

          <!-- 2. MENU APLIKACJI -->
          <div class="widok" id="widok-menu">
            <div class="tytul-sekcji">Aplikacje</div>
            <div class="siatka-aplikacji">
              <button class="ikona-app" onclick="pokazWidok('widok-tetno')">
                <div class="kolko-ikony" style="background-color: rgba(199, 0, 58, 0.25); color: #ffb3b6;">
                  <span class="material-symbols-outlined ikona-pelna">favorite</span>
                </div>
                <span>Tętno</span>
              </button>
              <button class="ikona-app" onclick="pokazWidok('widok-aktywnosc')">
                <div class="kolko-ikony" style="background-color: rgba(34, 239, 126, 0.2); color: #22ef7e;">
                  <span class="material-symbols-outlined">directions_run</span>
                </div>
                <span>Aktywność</span>
              </button>
              <button class="ikona-app" onclick="pokazWidok('widok-muzyka')">
                <div class="kolko-ikony" style="background-color: rgba(0, 229, 255, 0.2); color: #00e5ff;">
                  <span class="material-symbols-outlined">music_note</span>
                </div>
                <span>Muzyka</span>
              </button>
              <button class="ikona-app" onclick="pokazWidok('widok-pogoda')">
                <div class="kolko-ikony" style="background-color: rgba(195, 245, 255, 0.2); color: #c3f5ff;">
                  <span class="material-symbols-outlined">wb_sunny</span>
                </div>
                <span>Pogoda</span>
              </button>
              <button class="ikona-app" onclick="pokazWidok('widok-alerty')">
                <div class="kolko-ikony" style="background-color: rgba(255, 179, 182, 0.2); color: #ffb3b6;">
                  <span class="material-symbols-outlined">notifications</span>
                </div>
                <span>Alerty</span>
              </button>
              <button class="ikona-app" onclick="pokazWidok('widok-stoper')">
                <div class="kolko-ikony" style="background-color: #282a2e; color: #ffffff;">
                  <span class="material-symbols-outlined">timer</span>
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
              <span class="material-symbols-outlined ikona-pelna" style="color: #ffb3b6; font-size: 36px;">favorite</span>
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
                <span class="material-symbols-outlined">music_note</span>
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
                <span class="material-symbols-outlined">skip_previous</span>
              </button>
              <button class="btn-muzyka btn-play" onclick="przelaczMuzyke()">
                <span class="material-symbols-outlined" id="ikona-play">play_arrow</span>
              </button>
              <button class="btn-muzyka" onclick="nastepnyUtwor()">
                <span class="material-symbols-outlined">skip_next</span>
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
              <span class="material-symbols-outlined ikona-pelna" style="color: #c3f5ff; font-size: 44px;">wb_sunny</span>
            </div>
            <div class="prognoza-godziny">
              <div>
                <div style="color: #a0aab2;">12:00</div>
                <span class="material-symbols-outlined" style="color: #c3f5ff; font-size: 18px; margin: 4px 0;">wb_sunny</span>
                <div>22°</div>
              </div>
              <div>
                <div style="color: #a0aab2;">15:00</div>
                <span class="material-symbols-outlined" style="color: #a0aab2; font-size: 18px; margin: 4px 0;">partly_cloudy_day</span>
                <div>23°</div>
              </div>
              <div>
                <div style="color: #a0aab2;">18:00</div>
                <span class="material-symbols-outlined" style="color: #00e5ff; font-size: 18px; margin: 4px 0;">nights_stay</span>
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
    <div class="pasek-dol"></div>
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

    function zmienDanePiosenki() {
      document.getElementById('tytul-piosenki').textContent = piosenki[numerPiosenki].tytul;
      document.getElementById('autor-piosenki').textContent = piosenki[numerPiosenki].autor;
    }

    function przelaczMuzyke() {
      czyGra = !czyGra;
      const ikona = document.getElementById('ikona-play');
      ikona.textContent = czyGra ? 'pause' : 'play_arrow';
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
