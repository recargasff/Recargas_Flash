<!DOCTYPE html>
<html lang="es">

<head>
  <meta charset="UTF-8">
  <title>Recargas Flash Pro</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      background: linear-gradient(to bottom, #0a0a0a, #1a1a1a);
      font-family: 'Segoe UI', sans-serif;
      color: #00ccff;
      padding: 20px;
    }

    h2,
    h3,
    p,
    label {
      background: linear-gradient(90deg, #00ccff, #0066ff, #00ccff);
      background-size: 200% auto;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: shine 3s linear infinite;
    }

    @keyframes shine {
      to {
        background-position: 200% center;
      }
    }

    .section {
      display: none;
      margin-top: 20px;
      animation: fadeIn 0.5s ease-in-out;
    }

    .active {
      display: block;
    }

    select,
    input {
      width: 90%;
      max-width: 400px;
      padding: 12px;
      margin: 10px 0;
      border-radius: 6px;
      border: none;
      background-color: #111;
      color: #00ccff;
      box-shadow: 0 0 5px #00ccff;
    }

    .btn {
      background: linear-gradient(to right, #00ccff, #0066ff);
      color: #fff;
      padding: 10px 20px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-weight: bold;
      box-shadow: 0 0 10px #00ccff;
      margin-top: 10px;
    }

    .btn:hover {
      transform: scale(1.05);
    }

    .loader {
      border: 6px solid #222;
      border-top: 6px solid #00ccff;
      border-radius: 50%;
      width: 50px;
      height: 50px;
      animation: spin 1s linear infinite;
      margin: 20px auto;
    }

    @keyframes spin {
      0% {
        transform: rotate(0deg);
      }

      100% {
        transform: rotate(360deg);
      }
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(-10px);
      }

      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* --- CAMBIO: Estilo para el contenedor de anuncios --- */
    #zona-anuncios {
      margin-top: 30px;
      padding: 15px;
      border: 1px dashed #00ccff;
      border-radius: 8px;
      min-height: 40px;
    }

    /* --- Flecha para volver atrás --- */
    .back-arrow {
      position: absolute;
      top: 10px;
      left: 10px;
      font-size: 2em;
      color: #00ccff;
      cursor: pointer;
    }

    .back-arrow:hover {
      color: #0066ff;
    }
  </style>
</head>

<body>

  <div class="back-arrow" onclick="volverAtras()">
    &#8592;
  </div>
  <h2>Recargas Flash Pro</h2>

  <label for="juego">Selecciona tu juego:</label>
  <select id="juego" onchange="mostrarCategorias()">
    <option value="">-- Elige --</option>
    <option value="freefire">Free Fire</option>
    <option value="cod">Call of Duty</option>
  </select>

  <div id="categoriaSection" class="section">
    <label for="categoria">Selecciona categoría:</label>
    <select id="categoria" onchange="mostrarPaquetes()"></select>
  </div>

  <div id="paqueteSection" class="section"></div>

  <div id="idSection" class="section">
    <label for="playerId">Ingresa tu ID (mínimo 6 dígitos):</label>
    <input type="text" id="playerId" inputmode="numeric" pattern="[0-9]*">
    <button class="btn" onclick="validarID()">Continuar</button>
  </div>

  <div id="whatsappSection" class="section">
    <label for="whatsapp">Número de WhatsApp:</label>
    <input type="text" id="whatsapp" inputmode="tel">
    <button class="btn" onclick="mostrarPago()">Continuar</button>
  </div>

  <div id="pagoSection" class="section">
    <h3>Datos de Pago</h3>
    <p>Banco: Mercantil</p>
    <p>Cuenta: 0105 21254082</p>
    <p>Teléfono: 0412-6710899</p>
    <input type="text" id="referencia" placeholder="Referencia de pago">
    <button class="btn" onclick="enviarInformacion()">Confirmar</button>
  </div>

  <div id="esperaSection" class="section">
    <h3>¡Gracias! Hemos recibido tu solicitud.</h3>
    <div class="loader"></div>
    <p>Tu pago está siendo verificado. <strong>Recibirás tu recarga en un lapso de 15 a 30 minutos.</strong></p>
    <p>Puedes cerrar esta página. ¡Gracias por tu paciencia!</p>

    <div id="zona-anuncios">
      <p id="anuncio-texto"></p>
    </div>
  </div>

  <script>
    const categorias = {
      freefire: ["Diamantes", "Tarjetas", "Pases", "Paquetes"],
      cod: ["CP", "Suministros", "Pase de batalla"]
    };

    const precios = {
      Diamantes: ["💎 110 = 260 Bs", "💎 220 = 450 Bs OFERTA⚡", "💎 341 = 650 Bs", "💎 572 = 1200 Bs",
        "💎 680 = 1300 Bs OFERTA⚡", "💎 1144 = 2000 Bs OFERTA⚡", "💎 2332 = 5000 Bs OFERTA⚡", "💎 6160 = 10000 Bs",
        "💎 12320 = 19550 Bs OFERTA⚡"
      ],
      Tarjetas: ["💳 Básica (80💎) : 150 Bs", "💳 Semanal (340💎) : 520 Bs", "💳 Mensual (1800💎) : 2510 Bs"],
      Pases: ["🎫 Pase Booyah : 500 Bs", "🎫 Pase Nivel (1270💎) : 1400 Bs"],
      Paquetes: ["Nivel 6 : 160 Bs", "Nivel 10 : 153 Bs", "Nivel 15 : 155 Bs", "Nivel 20 : 160 Bs", "Nivel 25 : 165 Bs",
        "Nivel 30 : 362 Bs"
      ],
      CP: ["80 CP = 400 Bs", "420 CP = 1900 Bs", "880 CP = 3700 Bs", "2400 CP = 9200 Bs", "5000 CP = 18500 Bs",
        "10800 CP = 37000 Bs"
      ],
      Suministros: ["Suministro semanal : 400 Bs", "Suministro mensual : 1550 Bs"],
      "Pase de batalla": ["Pase de batalla (220 CP) : 1200 Bs"]
    };

    let paqueteSeleccionado = "";
    // --- CAMBIO: Variable para controlar el intervalo de anuncios ---
    let anuncioInterval;
    let currentSection = null;

    function hideAllSections() {
      const sections = document.querySelectorAll('.section');
      sections.forEach(section => section.classList.remove('active'));
    }

    function mostrarCategorias() {
      hideAllSections();
      const juego = document.getElementById("juego").value;
      const categoriaSelect = document.getElementById("categoria");
      categoriaSelect.innerHTML = '<option value="">-- Elige --</option>';
      if (juego && categorias[juego]) {
        categorias[juego].forEach(cat => {
          const opt = document.createElement("option");
          opt.value = cat;
          opt.textContent = cat;
          categoriaSelect.appendChild(opt);
        });
        document.getElementById("categoriaSection").classList.add("active");
        currentSection = "categoriaSection";
      }
    }

    function mostrarPaquetes() {
      hideAllSections();
      const categoria = document.getElementById("categoria").value;
      const contenedor = document.getElementById("paqueteSection");
      contenedor.innerHTML = "";
      if (categoria && precios[categoria]) {
        contenedor.classList.add("active");
        currentSection = "paqueteSection";
        precios[categoria].forEach(p => {
          const btn = document.createElement("button");
          btn.className = "btn";
          btn.textContent = p;
          btn.onclick = () => {
            paqueteSeleccionado = p;
            document.querySelectorAll('#paqueteSection .btn').forEach(b => b.style.boxShadow =
              '0 0 10px #00ccff');
            btn.style.boxShadow = '0 0 15px #fff, 0 0 10px #fff';
            mostrarSeccion('idSection');
          };
          contenedor.appendChild(btn);
        });
      }
    }

    function validarID() {
      const id = document.getElementById("playerId").value.trim();
      if (id.length >= 6 && !isNaN(id)) {
        mostrarSeccion('whatsappSection');
      } else {
        alert("ID inválido. Debe tener mínimo 6 dígitos y ser solo números.");
      }
    }

    function mostrarPago() {
      const whatsapp = document.getElementById("whatsapp").value.trim();
      if (whatsapp.length >= 10 && !isNaN(whatsapp.replace(/\s/g, ''))) {
        mostrarSeccion('pagoSection');
      } else {
        alert("Número de WhatsApp inválido.");
      }
    }

    // --- CAMBIO: Array con los textos de los anuncios ---
    const anuncios = [
      "¿Sabías que también ofrecemos pases de batalla para CoD Mobile?",
      "Síguenos en Instagram @TuUsuario para enterarte de ofertas especiales.",
      "Invita a un amigo y recibe un descuento en tu próxima recarga.",
      "¡Tu próxima recarga podría tener un bono de diamantes! Mantente atento.",
      "Aceptamos pagos desde cualquier banco a nuestro Pago Móvil."
    ];
    let anuncioActual = 0;

    function rotarAnuncios() {
      const elementoAnuncio = document.getElementById("anuncio-texto");
      if (elementoAnuncio) {
        elementoAnuncio.style.opacity = 0;
        setTimeout(() => {
          elementoAnuncio.innerHTML = anuncios[anuncioActual];
          elementoAnuncio.style.opacity = 1;
          anuncioActual = (anuncioActual + 1) % anuncios.length;
        }, 500); // Pequeña transición
      }
    }


    function enviarInformacion() {
      const referencia = document.getElementById("referencia").value.trim();
      if (!referencia) {
        alert("Por favor, ingresa la referencia de pago.");
        return;
      }

      mostrarSeccion('esperaSection');

      // --- CAMBIO: Iniciar la rotación de anuncios ---
      rotarAnuncios(); // Muestra el primero inmediatamente
      anuncioInterval = setInterval(rotarAnuncios, 5000); // Cambia cada 5 segundos

      const idJugador = document.getElementById("playerId").value;
      const whatsappCliente = document.getElementById("whatsapp").value;
      const juegoSeleccionado = document.getElementById("juego").options[document.getElementById("juego").selectedIndex].text;
      const categoriaSeleccionada = document.getElementById("categoria").options[document.getElementById("categoria")
        .selectedIndex].text;
      const horaActual = new Date().toLocaleString('es-VE', {
        timeZone: 'America/Caracas'
      });

      const datosDeEnvio = {
        "🎮 Juego": juegoSeleccionado,
        "📦 Paquete Solicitado": paqueteSeleccionado,
        "🆔 ID del Jugador": idJugador,
        "📱 WhatsApp del Cliente": whatsappCliente,
        "🧾 Referencia de Pago": referencia,
        "🕒 Hora de Solicitud": horaActual,
        "🏷️ Categoría": categoriaSeleccionada,
        _subject: `💎 Nueva Recarga: ${paqueteSeleccionado}`,
      };

      // --- CAMBIO: Correo electrónico actualizado ---
      fetch('https://formsubmit.co/ajax/minino123cza@gmail.com', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Accept': 'application/json'
          },
          body: JSON.stringify(datosDeEnvio)
        })
        .then(response => response.json())
        .then(data => console.log("Correo de notificación enviado con éxito."))
        .catch(error => console.error('Error al enviar notificación:', error));

      // Ya no se muestra una alerta ni se recarga la página.
      // El usuario se queda en la pantalla de espera.
    }

    function mostrarSeccion(id) {
      hideAllSections();
      document.getElementById(id).classList.add('active');
      currentSection = id;
    }

    function volverAtras() {
      if (currentSection === 'categoriaSection') {
        hideAllSections();
        document.getElementById('juego').value = ''; // Resetea la selección del juego
      } else if (currentSection === 'paqueteSection') {
        mostrarCategorias();
      } else if (currentSection === 'idSection') {
        mostrarPaquetes();
      } else if (currentSection === 'whatsappSection') {
        document.getElementById('playerId').value = ''; // Resetea el ID
        mostrarSeccion('idSection');
      } else if (currentSection === 'pagoSection') {
        document.getElementById('whatsapp').value = ''; // Resetea el WhatsApp
        mostrarSeccion('whatsappSection');
      }
       else if (currentSection === 'esperaSection') {
        document.getElementById('referencia').value = ''; // Resetea la referencia
        mostrarSeccion('pagoSection');
         // --- CAMBIO: Detener la rotación de anuncios ---
        clearInterval(anuncioInterval);
      }
    }
  </script>
</body>

</html># Recargas_Flash
Recarga tus juegos favoritos rápido y seguro 
