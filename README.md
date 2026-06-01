<!DOCTYPE html>
<html>
<head>
  <title>Orust unga teaterförening</title>
  <style>
    body {
      margin: 20px;
      font-family:poppins;
      background: linear-gradient( 135deg,#5C4033, #A67B5B);
      color: white;
      padding: 20px 20px 30px 20px;
    }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 10px;
      padding: 50px;
    }

    .gallery img {
      width: 100%;
      aspect-ratio: 1 / 1;  
      object-fit: cover;    
      border-radius: 10px;
    }
    #viewer {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgb(51, 30, 8);
      display: none;
      justify-content: center;
      align-items: center;
    }

    #viewer img {
      max-width: 95%;
      max-height: 95%;
      object-fit: contain; 
    }
    h3 {
      font-size: 80px;
      font-weight: bold;
      letter-spacing: 2px;
    }

    .arrow {
      position: absolute;
      font-size: 30px;
      color: rgb(232, 203, 167);
      background: rgba(203, 178, 146, 0.6);
      width: 60px;
      height: 60px;
      display: flex;
      justify-content: center;
      align-items: center;
      border-radius: 50%;
      cursor: pointer;
      transition: 0.3s;
    }

    .arrow:hover {
      background: rgba(255, 140, 0, 0.3);
    }
    .left { left: 20px; }
    .right { right: 20px; }

    header {
      display: flex;
      justify-content: space-between;
      padding: 20px;
      align-items: center;
    }
   
    .hero {
      height: 300px;
      background: url("Chat") center/cover;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding-left: 50px;
      border-radius: 20px;
      margin: 20px;
    }
    .hero h1 {
      font-size: 40px;
    }
    .hero button {
      width: 150px;
      padding: 10px;
      border: none;
      background: brown;
      color:rgb(248, 241, 227);
      border-radius: 20px;
      cursor: pointer;
    }
    .categories {
      text-align: center;
      margin-top: 50px;
    }
    .cards {
      display: flex;
      justify-content: center;
      gap: 20px;
      margin-top: 20px;
      text-align: center;
    }
    .card {
      width: 200px;
      background: rgb(248, 241, 227);
      color: rgb(76, 35, 7);
      border-radius: 15px;
      overflow: hidden;
      transition: 0.3s;
    }
    .card img {
      width: 100%;
      height: 130px;
      object-fit: cover;
    }
    .card p {
      padding: 10px;
      font-weight: bold;
    }
    .card:hover {
      transform: scale(1.05);
    }
    
    #infoViewer {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0,0,0,0.9);
      display: none;
      justify-content: center;
      align-items: center;
    }
    
    .infoBox {
      background: rgb(74, 45, 12);
      padding: 100%;
      border-radius: 100%;
      width: 80%;
      max-width: 900px;
      line-height: 1.7;
      font-size: 18px;
      text-align: left;
    }
    .infoBox p {
      max-width: 700px;
      margin: auto;
    }
    .backBtn {
      background: black;
      color: white;
      border: none;
      padding: 10px 20px;
      margin-bottom: 20px;
      cursor: pointer;
      border-radius: 10px;
      font-size: 14px;
      position: absolute;
      top: 20px;
      left: 10px;
    }

    .backBtn:hover {
      background: gray;
    }
    .page {
      display: none;
      min-height: 100vh; 
      padding: 40px;
    }

    .page.active {
      display: block;
    }
    
    .people {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      column-gap: 10px;

      align-items: start; 
    }
    .person {
      text-align: center;
    }

    .person p {
      margin-bottom: 10px;
    }

    .person img {
      width: 150px;
      border-radius: 10px;
    }
    .email {
      text-decoration: underline;
      color: rgb(255, 255, 255);
    }
  </style>

</head>

<body>
  <div>
    <h3 style="text-align: center;"><b>Orust Unga Teaterförening</b></h3>
    <h2 style="text-align: center;">Tycker du om teater och vill utveckla din kreativitet tilsammans med andra unga?<br> OUT är en ideell förening av, med och för unga människor. Vill du vara med på eller bakom scenen? <br>Hör av dig eller bli medlem direkt! </h2> <br>
  </div>
<div id="home" class="page active">
    
  <div class="cards">
    <div class="card" onclick="showPage('styrelsen')">
      <img src="styrelse.jpeg">
      <p>Styrelsen</p>
    </div>

    <div class="card" onclick="showPage('Projekt')">
      <img src="projekt.jpeg">
      <p>Våra projekt</p>
    </div>

    <div class="card" onclick="showPage('OUT')">
      <img src="ChatGPT Image 14 apr. 2026 10_14_18.png">
      <p>OUT</p>
    </div>

    <div class="card" onclick="showPage('Kontakt')">
      <img src="ChatGPT Image 14 apr. 2026 10_17_55.png">
      <p>Kontakt</p>
    </div>

    <div class="card" onclick="showPage('Bilder')">
      <img src="ChatGPT Image 15 apr. 2026 12_35_51.png">
      <p>Bilder</p>
    </div>
  </div>

</div>

  <div id="styrelsen" class="page">
    <button onclick="showPage('home')">⬅ Tillbåks</button>

    <h1 style="text-align: center;">Styrelsen</h1>
    <div class="people">
      <div class="person">
        <p><b>Ordförande:</b> Jill Bergersjö</p>
        <img src="Jill.jpeg" width="200px">
      </div>

      <div class="person">
        <p><b>Vice Ordförande:</b> Veronica Bergersjö</p>
        <img src="Vero.jpeg" width="200px">
      </div>

      <div class="person">
        <p><b>Kassör och Sekreterare:</b> Antonina Muniak</p>
        <img src="ja.jpeg" width="200px">
      </div>

      <div class="person">
        <p><b>Ledamot:</b> Alvar Wingård</p>
        <img src="" width="200px">
      </div>

      <div class="person">
        <p><b>Ledamot:</b> Agnes Glans</p>
        <img src="" width="200px">
      </div>

      <div class="person">
        <p><b>Suppleant:</b> Maud Jonsing</p>
        <img src="" width="200px">
      </div>
      <div class="person">
        <p><b>Suppleant:</b> Alfred Abrahamsson</p>
        <img src="" width="200px">
      </div>
      <div class="person">
        <p><b>Suppleant:</b> Ellinor Bergersjö</p>
        <img src="" width="200px">
      </div>
      <div class="person">
        <p><b>Suppleant:</b> Sara Glans</p>
        <img src="" width="200px">
      </div>
    </div>
</div>

    <div id="Projekt" class="page">
      <button onclick="showPage('home')">⬅ Tillbaks</button>
      <h1><b>Sagovandring</b></h1>
      <img src="ChatGPT Image 15 apr. 2026 18_05_12.png" width="300px"> <p>Vi organiserade <b>påsksagovandringen</b> den 5 april 2026. Vandringen var riktad mot barn mellan 3-6 år. Men från feedbacken vet vi att även äldre barn och vuxna upskattade vårt arrangemang! Sagovandring är en historia som barn dras in i med hjälp av skådespelare. Genom samarbete hjälper vi barn att lösa problemet vilket är extremt spännande och roligt för både oss och dem! Förutom själva vandringen erbjöd vi ett Sagocafé, familjetipspromenaden och ritstugan. Hela evenemanget har vi organiserat på Stenshults föreningslokal.<br></p>
    </div>

    <div id="OUT" class="page">
      <button onclick="showPage('home')">⬅ Tillbaks</button>
      <h1> Om OUT</h1>
      <p>Orust Unga Teaterförening är en ideell teaterförening som drivs av unga mellan 6 - 25 år.
        Unga innehar alla styrelseposter och verksamheten syftar till att barn och unga ska ha ett
        forum att utöva och arrangera teater i, i form av föreställningar, workshops, happenings och
        dylika arrangemang.
        Föreningen möjliggör för unga att få en inblick i föreningslivet, öva sig i demokratiska
        principer, sätta upp mål och arbeta för dem </p>
      <p> Vi vill att OUT ska vara en trygg plats som är öppen för alla. Dessutom vill vi:  </p>
      <ul>
        <li>Påverka möjligheterna för unga att utifrån egna önskemål och behov utöva teater i olika former</li>
        <li>Skapa möjligheter och förutsättningar för barn och unga att på sina egna villkor få mötas, dela upplevelser och på så sätt bättre kunna förstå sig själv och andra.</li>
        <li>Ge plats för rum skapade av barn och unga där vuxenvärlden kan delta</li>
      </ul>
      <video width="400" controls>
        <source src="1000099867.mp4" type="video/mp4">
        Twoja przeglądarka nie obsługuje video.
      </video>
    </div>

    <div id="Kontakt" class="page">
      <button onclick="showPage('home')">⬅ Tillbaks</button>
      <h1>Kontakt</h1>
      <p><b>Gmail</b></p><a href="mailto:ungteaterorust@gmail.com" class="email"> ungteaterorust@gmail.com</a> <br> 
      <p><b>Instagram</b></p><a href="https://www.instagram.com/orustungateaterforening/" class="ig" target="_blank">
          @orustungateaterforening
        </a> <br>
        <p><b>Bli medlem</b></p>
        <p>Är du kreativ och vill vara med och utveckla föreningen, då behöver du bara bli medlem! <br> Som medlem har du möjligheten att jobba med dina egna kreativa interessen i olika sammanhang. Att delta är frivilligt och kostnadsfritt. </p>
        
        <a href="https://ebas.ungteaterscen.se/blimedlem/OUT" 
          class="link" 
          onclick="goWithSound(event)" 
          data-link="https://ebas.ungteaterscen.se/blimedlem/OUT">
          Ung Teaterscen
        </a>

        <style>
        .link {
          text-decoration: underline;
          color: rgb(255, 255, 255);
        }
        </style>
        <style>
        .ig {
          text-decoration: underline;
          color: #de6f94;
        }

        .ig:hover {
          color: #f183dd;
        }
        </style>
        
        <script>
        function showPage(id) {
          document.querySelectorAll(".page").forEach(page => {
            page.classList.remove("active");
          });

          document.getElementById(id).classList.add("active");
        }

        function goWithSound(e) {
          e.preventDefault();

          let audio = document.getElementById("sound");
          let link = e.currentTarget.dataset.link;

          audio.currentTime = 0;
          audio.play();

          audio.onended = function() {
            window.location.href = link;
          };
        }
        </script>
    </div>

 <div id="Bilder" class="page">
    <button onclick="showPage('home')">⬅  Tillbaks</button>
    <h1 style="text-align: center;">Bilder</h1>

    <div class="gallery">
      <img src="1000098216.jpeg" onclick="openImg(0)">
      <img src="1000098217.jpeg" onclick="openImg(1)">
      <img src="1000098218.jpeg" onclick="openImg(2)">
      <img src="1000098220.jpeg" onclick="openImg(3)">
      <img src="1000098222.jpeg" onclick="openImg(4)">
      <img src="1000098228.jpeg" onclick="openImg(5)">
      <img src="1000098231.jpeg" onclick="openImg(6)">
      <img src="pask hare.jpeg" onclick="openImg(7)">
      <img src="1000098250.jpeg" onclick="openImg(8)">
      <img src="1000098251.jpeg" onclick="openImg(9)">
      <img src="1000098252.jpeg" onclick="openImg(10)">
    </div>

    <div id="viewer" onclick="closeImg()">
      <span class="arrow left" onclick="event.stopPropagation(); prev()">❮</span>
      <img id="bigImg">
      <span class="arrow right" onclick="event.stopPropagation(); next()">❯</span>
    </div>

    <script>
      let images = ["1000098216.jpeg","1000098217.jpeg","1000098218.jpeg","1000098220.jpeg","1000098222.jpeg","1000098228.jpeg","1000098231.jpeg","pask hare.jpeg","1000098250.jpeg","1000098251.jpeg","1000098252.jpeg"];
      let current = 0;

      function openImg(index) {
        current = index;
        document.getElementById("viewer").style.display = "flex";
        document.getElementById("bigImg").src = images[current];
      }

      function closeImg() {
        document.getElementById("viewer").style.display = "none";
      }

      function next() {
        current = (current + 1) % images.length;
        document.getElementById("bigImg").src = images[current];
      }

      function prev() {
        current = (current - 1 + images.length) % images.length;
        document.getElementById("bigImg").src = images[current];
      }
    </script>
    </div>
 </div>
 <audio id="sound" src="456966__funwithsound__success-fanfare-trumpets.mp3"></audio>
</body>
</html>
