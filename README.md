<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Feettennis</title>
    <link rel="stylesheet" href="css/styles.css">
    <style>
   <!-- Modal de Login  --¡>
<div id="loginModal" class="modal">
  <div class="modal-content">
    <span class="close">&times;</span>
    <h2>Iniciar Sesión</h2>
    <form id="loginForm">
      <input type="text" id="username" placeholder="Usuario" required>
      <input type="password" id="password" placeholder="Contraseña" required>
      <button type="submit" class="btn-submit">Ingresar</button>
    </form>
  </div>
</div>

<!-- ===== Dashboard de Administrador --¡>
<section id="adminDashboard" class="admin-dashboard" style="display:none;">
  <aside class="sidebar">
    <h3>Menú</h3>
    <a href="#adminHome">Inicio</a>
    <a href="#clientes">Clientes</a>
    <a href="#ventas">Ventas</a>
    <a href="#productos">Productos</a>
    <a href="#proveedores">Proveedores</a>
    <a href="#empleados">Empleados</a>
    <a href="#" id="logoutAdmin">Cerrar Sesión</a>
  </aside>

  <main class="dashboard-content">
    <header>
      <h2 id="adminTitle">Bienvenida</h2>
    </header>

    <section id="adminHome" class="panel-section">
      <h2>Inicio del Administrador</h2>
      <p>Bienvenida al panel de control.</p>
    </section>

    <section id="clientes" class="panel-section" style="display:none;">
      <h2>Gestión de Clientes</h2>
      <p>Aquí podrás administrar los clientes.</p>
    </section>

    <section id="ventas" class="panel-section" style="display:none;">
      <h2>Gestión de Ventas</h2>
      <p>Aquí podrás ver y registrar ventas.</p>
    </section>

    <section id="productos" class="panel-section" style="display:none;">
      <h2>Gestión de Productos</h2>
      <p>Aquí podrás administrar los productos.</p>
    </section>

    <section id="proveedores" class="panel-section" style="display:none;">
      <h2>Gestión de Proveedores</h2>
      <p>Aquí podrás administrar los proveedores.</p>
    </section>

    <section id="empleados" class="panel-section" style="display:none;">
      <h2>Gestión de Empleados</h2>
      <p>Aquí podrás administrar los empleados.</p>
    </section>
  </main>
</section>

<!-- ===== Script de Login y Dashboard ===== -->
<script>
  <!-- Lista de administradoras--¡>
  .const admins = {
    "yelen_admi1410": "diazbravo",
    "tatiana_admi1410": "martintriana",
    "karol_admi1410": "rubianosalcedo"
  };

  // Abrir modal
  document.querySelectorAll('.sesion').forEach(btn=>{
    btn.addEventListener('click', (e)=>{
      e.preventDefault();
      document.getElementById('loginModal').style.display = 'block';
    });
  });

  // Cerrar modal
  document.querySelector('.close').onclick = function() {
    document.getElementById('loginModal').style.display = 'none';
  }

  // Cerrar clickeando fuera
  window.onclick = function(e) {
    if (e.target == document.getElementById('loginModal')) {
      document.getElementById('loginModal').style.display = 'none';
    }
  }

  // Validar Login
  document.getElementById('loginForm').addEventListener('submit', function(e){
    e.preventDefault();
    const user = document.getElementById('username').value.toLowerCase();
    const pass = document.getElementById('password').value;

    if(admins[user] && admins[user] === pass){
      document.getElementById('loginModal').style.display = 'none';
      document.getElementById('adminDashboard').style.display = 'flex';
      document.getElementById('adminHome').style.display = 'block';
      document.getElementById('adminTitle').innerText = "Bienvenida " + user.split("_")[0].charAt(0).toUpperCase() + user.split("_")[0].slice(1);
    } else {
      alert("Usuario o contraseña incorrectos");
    }
  });

  // Sidebar navegación
  document.querySelectorAll('.sidebar a').forEach(link=>{
    link.addEventListener('click', function(e){
      if(this.getAttribute("href") === "#") return; // logout
      e.preventDefault();
      document.querySelectorAll('.panel-section').forEach(sec=>sec.style.display="none");
      let target = this.getAttribute("href");
      if(document.querySelector(target)){
        document.querySelector(target).style.display="block";
        document.getElementById("adminTitle").innerText = document.querySelector(target+" h2").innerText;
      }
    });
  });

  // Logout
  document.getElementById('logoutAdmin').addEventListener('click', function(e){
    e.preventDefault();
    document.getElementById('adminDashboard').style.display = 'none';
    alert("Sesión cerrada");
  });
</script>
    
    
</head>
<body>
    <header class="header">
        <nav class="nav">

            <div class
            <div class="logo"><img src="img/logo.png" width="90px"></div>
            <h1>Feettennis</h1>
            <ul class="nav-links">
                <li><a href="#home">Inicio</a></li>
                <li><a href="#products">Productos</a></li>
                <li><a href="#about">Nosotros</a></li>
                <li><a href="#contact">Contacto</a></li>
                <li><a href="#contact"><img src="assets/img/carrito.png" width="50px"></a></li>
                <li><a href="#sesion" class="sesion">Iniciar Sesión</a></li>
            </ul>
            <div class="mobile-menu-btn" id="mobileMenuBtn">
                <span></span>
                <span></span>
                <span></span>
            </div>
            <div class="mobile-menu" id="mobileMenu">
                <a href="#home">Inicio</a>
                <a href="#products">Productos</a>
                <a href="#about">Nosotros</a>
                <a href="#contact">Contacto</a>
                <a href="#sesion" class="sesion">Iniciar Sesión</a>
            </div>
        </nav>
    </header>

    <!-- Eslogan -->
    <section id="home" class="hero">
        
        <div class="hero-content">
            <h1>Flow&Style</h1>
            <p>Feettennis: Tus pasos con estilo al alcance de un click</p>
        </div>
        <div class="hero-content2">
            <a href="#products" class="btn">Explorar Productos</a>
        </div>
        </section>
            

    <!-- Productos -->
    <section id="products" class="products">
        <div class="container">
            <h2 class="section-title">Nuestros Productos</h2>
            <div class="products-grid">
                <div class="product-card">
                    <div class="product-icon"><img src="img/logotenis.jpg" width="80px"></div>
                    <h3>Tennis</h3>
                    <p>Modelos ergonómicos y resistentes, cuentan con tecnologías de amortiguación, ventilación y soporte que maximizan el desempeño y la comodidad. </p>
                    <div class="price">desde $120.000</div>
                    <a href="#" class="btn">Ver Detalles</a>
                </div>
                <div class="product-card">
                    <div class="product-icon"><img src="img/logoropa.jpg" width="80px"></div>
                    <h3>Ropa Deportiva</h3>
                    <p>Prendas cómodas, transpirables y con excelente ajuste, ideales para entrenamientos, deporte o un look deportivo casual. Incluye camisetas, sudaderas, pantalones, licras, tops y más, con materiales de alta calidad que ofrecen libertad de movimiento y durabilidad.</p>
                    <div class="price">desde $80.000</div>
                    <a href="#" class="btn">Ver Detalles</a>
                </div>
                <div class="product-card">
                    <div class="product-icon"><img src="img/logozapatillas.png" width="110px"></div>
                    <h3>Zapatillas</h3>
                    <p>Diseños modernos y versátiles para el uso diario. Combina estilo y funcionalidad con modelos que reflejan las últimas tendencias en moda urbana, perfectos para quienes buscan comodidad sin perder el flow.</p>
                    <div class="price">desde $120.000</div>
                    <a href="#" class="btn">Ver Detalles</a>
                    <link href="Feetennis/img/botonflotante.jpg" rel="stylesheet">
                    
                </div>
            </div>
        </div>
    </section>
<section id="about" class="about">
        <div class="container">
            <h2 class="section-title">¿Por qué elegirnos?</h2>
            <div class="about-content">
                <div class="about-text">
                    <h2>Calidad y Confianza</h2>
                    <p>En Feetennis creemos que cada paso y outfit merece seguridad y estilo. Por eso ofrecemos tenis , zapatillas y ropa deportivas de la más alta calidad, con diseños que se adaptan a tu ritmo de vida. Nuestro compromiso es brindarte una experiencia de compra confiable, transparente y segura, respaldada por un servicio cercano y la garantía de que siempre recibirás un producto original y duradero. Con nosotros caminas con confianza, porque tu satisfacción es nuestra mayor prioridad.</p>
                    <a href="#contact" class="btn">Conocer Más</a>
                </div>
                <div class="about-image">
                    <img src="img/calidadconfianza.jpeg" width="500px">
                </div>
            </div>
        </div>
    </section>
    <!-- About Section -->
    <section id="about" class="about">
        <div class="container">
            
            
                <div class="about-text">
                    <h2>Misión</h2>
                    <p>Feetennis busca ofrecer a nuestros clientes tenis , zapatillas y ropa  deportiva de calidad, con variedad en modelos, tallas, estilos y marcas, adaptadas tanto al uso diario como al alto rendimiento. A través de la transformación digital y la implementación de herramientas tecnológicas innovadoras, buscamos brindar una experiencia de compra ágil, segura y confiable, que fortalezca la relación con nuestros clientes y potencie su satisfacción.</p>
                    <h2>Visión</h2>
                    <p>Para el año 2030, Feetennis será reconocida en Bogotá y a nivel nacional como una empresa líder en la comercialización digital de calzado deportivo, destacándose por su innovación tecnológica, excelencia en el servicio y capacidad de conectar con las necesidades de un público diverso. Aspiramos a consolidarnos como una marca referente en el comercio electrónico de moda y deporte.</p>
                    <a href="#contact" class="btn">Conocer Más</a>
                </div>
                <div class="about-image">
                    <img src="assets/img/tecnology.png">
                </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <div class="container">
            <div class="contact-content">
                <h2>¡Contáctanos!</h2>
                <p>¿Tienes preguntas? Estamos aquí para ayudarte a encontrar el producto perfecto</p>
                
                <form class="contact-form" id="contactForm">
                    <div class="form-row">
                        <input type="text" id="name" placeholder="Tu nombre" required>
                        <input type="email" id="email" placeholder="Tu email" required>
                    </div>
                    <input type="text" id="subject" placeholder="Asunto">
                    <textarea id="message" placeholder="Tu mensaje" required></textarea>
                    <button type="submit" class="btn-submit">Enviar Mensaje</button>
                </form>
            </div>
        </div>
    </section>
 <!-- Botón de WhatsApp -->
  <div class="btn_flotante">
    <a href="https://web.whatsapp.com" target="_blank">
      <img src="img/botonflotante.png">
    </a>
  </div>
    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <p>&copy; 2025  Feet Tennis. Todos los derechos reservados.</p>
        </div>
        <div>
            <a href="https://web.whatsapp.com"></a>
        </div>

    </footer>

    
   
  <script src="assets/js/script.js"></script>
</body>
</html>
