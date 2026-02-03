<template>
  <div class="espacios">
    <!-- Header -->
    <section class="page-header">
      <div class="header-bg-shapes">
        <div class="circle-shape circle-1"></div>
        <div class="circle-shape circle-2"></div>
        <div class="circle-shape circle-3"></div>
      </div>
      <div class="container">
        <div class="header-content">
          <div class="header-icon-group">
            <div class="icon-item">
              <svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/>
              </svg>
            </div>
            <div class="icon-item">
              <svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <rect x="3" y="3" width="7" height="7"/>
                <rect x="14" y="3" width="7" height="7"/>
                <rect x="14" y="14" width="7" height="7"/>
                <rect x="3" y="14" width="7" height="7"/>
              </svg>
            </div>
            <div class="icon-item">
              <svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="12" cy="12" r="10"/>
                <path d="M8 14s1.5 2 4 2 4-2 4-2"/>
                <line x1="9" y1="9" x2="9.01" y2="9"/>
                <line x1="15" y1="9" x2="15.01" y2="9"/>
              </svg>
            </div>
          </div>
          <h1 class="fade-in-up">Espacios</h1>
          <div class="header-line">
            <span class="line-dot"></span>
            <span class="line-bar"></span>
            <span class="line-dot"></span>
          </div>
          <p class="fade-in-up">Ambientes de aprendizaje innovadores</p>
        </div>
      </div>
    </section>

    <!-- Intro -->
    <section class="intro-section section">
      <div class="container">
        <div class="intro-content">
          <h2>Ambientes de Aprendizaje</h2>
          <p>
            Nuestros espacios están cuidadosamente diseñados siguiendo la metodología Reggio Emilia, donde cada
            rincón se convierte en una oportunidad para explorar, descubrir y aprender. Los ambientes son considerados
            el "tercer maestro" y están organizados para promover la autonomía, la creatividad y el trabajo colaborativo.
          </p>
        </div>
      </div>
    </section>

    <!-- Características de los Espacios -->
    <section class="features-section section" style="background: var(--light-blue);">
      <div class="container">
        <h2 class="section-title">Características de Nuestros Espacios</h2>
        <div class="features-grid">
          <div class="feature-card">
            <div class="feature-image">
              <img src="/images/space-organized.jpg" alt="Aprender con orden" />
            </div>
            <div class="feature-content">
              <h3>Aprender con Ordenestética y Organización</h3>
              <p>
                Espacios organizados que facilitan la autonomía y permiten a los niños y niñas encontrar
                y devolver materiales con independencia.
              </p>
            </div>
          </div>

          <div class="feature-card">
            <div class="feature-image">
              <img src="/images/space-materials.jpg" alt="Materiales funcionales" />
            </div>
            <div class="feature-content">
              <h3>Comprenden la Funcionalidad de los Materiales</h3>
              <p>
                Los niños y niñas entienden el propósito de cada material y lo utilizan de manera
                significativa en sus exploraciones y creaciones.
              </p>
            </div>
          </div>

          <div class="feature-card">
            <div class="feature-image">
              <img src="/images/space-provocations.jpg" alt="Provocaciones" />
            </div>
            <div class="feature-content">
              <h3>Se Encuentran con Provocaciones Suficientes</h3>
              <p>
                Ambientes ricos en estímulos que despiertan la curiosidad, invitan a la investigación
                y generan preguntas que impulsan el aprendizaje.
              </p>
            </div>
          </div>

          <div class="feature-card">
            <div class="feature-image">
              <img src="/images/space-relations.jpg" alt="Construyen relaciones" />
            </div>
            <div class="feature-content">
              <h3>Construyen Relaciones</h3>
              <p>
                Espacios que favorecen la interacción, el trabajo en equipo, el diálogo y la construcción
                de vínculos significativos entre pares y educadoras.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Galería de Espacios -->
    <section class="gallery-section section">
      <div class="container">
        <h2 class="section-title">Nuestra Galería de Espacios</h2>
        <p class="gallery-subtitle">
          Explora los diferentes ambientes de aprendizaje diseñados para estimular todos los sentidos
          y promover el desarrollo integral.
        </p>

        <div class="gallery-grid">
          <div class="gallery-item" v-for="(image, index) in galleryImages" :key="index">
            <img :src="image.src" :alt="image.alt" />
            <div class="gallery-overlay">
              <h4>{{ image.title }}</h4>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Metodología de Espacios -->
    <section class="methodology-section section" style="background: linear-gradient(135deg, #f8f9fa 0%, #ffffff 100%);">
      <div class="container">
        <h2 class="section-title">Estrategias Metodológicas en Nuestros Espacios</h2>
        <div class="methodology-grid">
          <div class="methodology-card">
            <div class="methodology-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="50" height="50" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/>
                <polyline points="3.27 6.96 12 12.01 20.73 6.96"/>
                <line x1="12" y1="22.08" x2="12" y2="12"/>
              </svg>
            </div>
            <h3>Proyectos de Aula</h3>
            <p>
              Investigaciones colectivas que surgen de los intereses de los niños y niñas, donde exploran
              temas en profundidad a través de diversas experiencias y lenguajes.
            </p>
          </div>

          <div class="methodology-card">
            <div class="methodology-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="50" height="50" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
                <circle cx="12" cy="10" r="3"/>
              </svg>
            </div>
            <h3>Aprendizaje Basado en la Exploración</h3>
            <p>
              Los niños y niñas aprenden a través del contacto directo con su entorno, manipulando
              materiales y descubriendo sus propiedades.
            </p>
          </div>

          <div class="methodology-card">
            <div class="methodology-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="50" height="50" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="12" cy="12" r="10"/>
                <path d="M8 14s1.5 2 4 2 4-2 4-2"/>
                <line x1="9" y1="9" x2="9.01" y2="9"/>
                <line x1="15" y1="9" x2="15.01" y2="9"/>
              </svg>
            </div>
            <h3>Juego Libre y Dirigido</h3>
            <p>
              Equilibrio entre momentos de juego espontáneo y experiencias guiadas que amplían
              las posibilidades de aprendizaje.
            </p>
          </div>

          <div class="methodology-card">
            <div class="methodology-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="50" height="50" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/>
                <circle cx="9" cy="7" r="4"/>
                <path d="M23 21v-2a4 4 0 0 0-3-3.87"/>
                <path d="M16 3.13a4 4 0 0 1 0 7.75"/>
              </svg>
            </div>
            <h3>Trabajo Colaborativo</h3>
            <p>
              Experiencias que promueven la cooperación, el diálogo, la negociación y la construcción
              colectiva del conocimiento.
            </p>
          </div>

          <div class="methodology-card">
            <div class="methodology-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="50" height="50" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
                <polyline points="14 2 14 8 20 8"/>
                <line x1="16" y1="13" x2="8" y2="13"/>
                <line x1="16" y1="17" x2="8" y2="17"/>
              </svg>
            </div>
            <h3>Documentación Pedagógica</h3>
            <p>
              Registro visual y narrativo de los procesos de aprendizaje que permite reflexionar,
              evaluar y comunicar las experiencias educativas.
            </p>
          </div>

          <div class="methodology-card">
            <div class="methodology-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="50" height="50" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <rect x="2" y="7" width="20" height="14" rx="2" ry="2"/>
                <path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/>
              </svg>
            </div>
            <h3>Recursos Naturales y No Estructurados</h3>
            <p>
              Materiales abiertos que permiten múltiples usos, estimulan la creatividad y conectan
              con la naturaleza y el entorno.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Ubicaciones -->
    <!-- <section class="locations-section section">
      <div class="container">
        <h2 class="section-title">Nuestras Ubicaciones</h2>
        <div class="locations-grid">
          <div class="location-card">
            <div class="location-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
                <circle cx="12" cy="10" r="3"/>
              </svg>
            </div>
            <h3>Sector Villaflora</h3>
            <p>Núñez de Balboa Oe2-23 y Pedro de Alfaro</p>
            <p class="location-zone">Zona norte de Quito</p>
          </div>

          <div class="location-card">
            <div class="location-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
                <circle cx="12" cy="10" r="3"/>
              </svg>
            </div>
            <h3>Sector Miravalle Alto</h3>
            <p>Av. Simón Bolívar y Camino de los Incas</p>
            <p class="location-zone">Valle de los Chillos</p>
          </div>
        </div>
      </div>
    </section> -->
  </div>
</template>

<script>
export default {
  name: 'EspaciosView',
  data() {
    return {
      galleryImages: [
        { src: '/images/gallery/space1.jpg', alt: 'Aula de exploración', title: 'Aula de Exploración' },
        { src: '/images/gallery/space2.jpg', alt: 'Rincón de lectura', title: 'Rincón de Lectura' },
        { src: '/images/gallery/space3.jpg', alt: 'Espacio de arte', title: 'Atelier de Arte' },
        { src: '/images/gallery/space4.jpg', alt: 'Área de juego', title: 'Área de Juego Libre' },
        { src: '/images/gallery/space5.jpg', alt: 'Comedor', title: 'Comedor' },
        { src: '/images/gallery/space6.jpg', alt: 'Área de psicomotricidad', title: 'Sala de Psicomotricidad' },
        { src: '/images/gallery/space7.jpg', alt: 'Jardín de exploración', title: 'Jardín de Exploración' },
        { src: '/images/gallery/space8.jpg', alt: 'Espacio de construcción', title: 'Rincón de Construcción' },
        { src: '/images/gallery/space9.jpg', alt: 'Área de música', title: 'Espacio Musical' },
        { src: '/images/gallery/space10.jpg', alt: 'Laboratorio sensorial', title: 'Laboratorio Sensorial' },
        { src: '/images/gallery/space11.jpg', alt: 'Área exterior', title: 'Patio Exterior' },
        { src: '/images/gallery/space12.jpg', alt: 'Espacio de luz', title: 'Mesa de Luz' }
      ]
    }
  }
}
</script>

<style scoped>
.page-header {
  background: linear-gradient(135deg, #00C9A7 0%, #4A90E2 100%);
  color: white;
  padding: 200px 0 120px;
  text-align: center;
  margin-top: -90px;
  position: relative;
  overflow: hidden;
}

.header-bg-shapes {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}

.circle-shape {
  position: absolute;
  border-radius: 50%;
  border: 2px solid rgba(255, 255, 255, 0.15);
  animation: expandCircle 15s infinite ease-in-out;
}

.circle-1 {
  width: 400px;
  height: 400px;
  top: -200px;
  left: -200px;
  animation-delay: 0s;
}

.circle-2 {
  width: 300px;
  height: 300px;
  top: 50%;
  right: -150px;
  animation-delay: 3s;
}

.circle-3 {
  width: 500px;
  height: 500px;
  bottom: -250px;
  left: 50%;
  transform: translateX(-50%);
  animation-delay: 1.5s;
}

@keyframes expandCircle {
  0%, 100% {
    transform: scale(1);
    opacity: 0.15;
  }
  50% {
    transform: scale(1.2);
    opacity: 0.05;
  }
}

.header-content {
  position: relative;
  z-index: 1;
}

.header-icon-group {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-bottom: 35px;
}

.icon-item {
  width: 90px;
  height: 90px;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid rgba(255, 255, 255, 0.3);
  animation: scaleIn 0.6s ease-out both;
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
  transition: all 0.4s ease;
}

.icon-item:nth-child(1) {
  animation-delay: 0.2s;
}

.icon-item:nth-child(2) {
  animation-delay: 0.3s;
  transform: translateY(-10px);
}

.icon-item:nth-child(3) {
  animation-delay: 0.4s;
}

.icon-item svg {
  filter: drop-shadow(0 3px 8px rgba(0, 0, 0, 0.2));
}

.page-header h1 {
  font-size: 4.5rem;
  margin-bottom: 25px;
  font-weight: 900;
  text-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
  letter-spacing: 5px;
  position: relative;
  z-index: 1;
  text-transform: uppercase;
}

.header-line {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  margin: 0 auto 25px;
  animation: fadeIn 0.8s ease-out 0.5s both;
}

.line-dot {
  width: 12px;
  height: 12px;
  background: white;
  border-radius: 50%;
  box-shadow: 0 0 20px rgba(255, 255, 255, 0.6);
}

.line-bar {
  width: 100px;
  height: 4px;
  background: white;
  border-radius: 2px;
  opacity: 0.8;
}

.page-header p {
  font-size: 1.6rem;
  opacity: 0.95;
  font-weight: 400;
  text-shadow: 0 2px 20px rgba(0, 0, 0, 0.2);
  position: relative;
  z-index: 1;
  max-width: 700px;
  margin: 0 auto;
  line-height: 1.6;
}

/* Intro Section */
.intro-content {
  max-width: 800px;
  margin: 0 auto;
  text-align: center;
}

.intro-content h2 {
  font-size: 2.5rem;
  color: var(--dark-blue);
  margin-bottom: 25px;
}

.intro-content p {
  font-size: 1.15rem;
  line-height: 1.9;
  color: var(--text-dark);
}

/* Features */
.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(450px, 1fr));
  gap: 40px;
}

.feature-card {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.feature-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
}

.feature-image {
  height: 250px;
  overflow: hidden;
}

.feature-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.feature-card:hover .feature-image img {
  transform: scale(1.1);
}

.feature-content {
  padding: 30px;
}

.feature-content h3 {
  font-size: 1.3rem;
  color: var(--primary-color);
  margin-bottom: 15px;
}

.feature-content p {
  font-size: 1.05rem;
  line-height: 1.8;
  color: var(--text-dark);
}

/* Gallery */
.gallery-subtitle {
  text-align: center;
  font-size: 1.15rem;
  color: var(--text-dark);
  max-width: 700px;
  margin: -30px auto 50px;
  line-height: 1.8;
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 25px;
}

.gallery-item {
  position: relative;
  aspect-ratio: 4/3;
  border-radius: 15px;
  overflow: hidden;
  cursor: pointer;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.gallery-item:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.15);
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.gallery-item:hover img {
  transform: scale(1.1);
}

.gallery-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.8), transparent);
  padding: 20px;
  transform: translateY(100%);
  transition: transform 0.3s ease;
}

.gallery-item:hover .gallery-overlay {
  transform: translateY(0);
}

.gallery-overlay h4 {
  color: white;
  font-size: 1.1rem;
  font-weight: 600;
}

/* Methodology */
.methodology-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 35px;
}

.methodology-card {
  background: white;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  text-align: center;
  transition: all 0.3s ease;
}

.methodology-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.12);
}

.methodology-icon {
  width: 100px;
  height: 100px;
  margin: 0 auto 25px;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
}

.methodology-card h3 {
  font-size: 1.3rem;
  color: var(--dark-blue);
  margin-bottom: 15px;
}

.methodology-card p {
  font-size: 1.05rem;
  line-height: 1.8;
  color: var(--text-dark);
}

/* Locations */
.locations-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  gap: 40px;
  max-width: 900px;
  margin: 0 auto;
}

.location-card {
  background: white;
  padding: 50px;
  border-radius: 25px;
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.1);
  text-align: center;
  transition: all 0.3s ease;
}

.location-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.15);
}

.location-icon {
  width: 80px;
  height: 80px;
  margin: 0 auto 25px;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
}

.location-card h3 {
  font-size: 1.8rem;
  color: var(--dark-blue);
  margin-bottom: 15px;
}

.location-card p {
  font-size: 1.1rem;
  color: var(--text-dark);
  margin-bottom: 10px;
}

.location-zone {
  color: var(--primary-color);
  font-weight: 600;
  font-size: 1rem !important;
}

@media (max-width: 768px) {
  .page-header {
    padding: 170px 0 90px;
  }

  .header-icon-group {
    gap: 12px;
  }

  .icon-item {
    width: 70px;
    height: 70px;
  }

  .icon-item svg {
    width: 28px;
    height: 28px;
  }

  .icon-item:nth-child(2) {
    transform: translateY(-5px);
  }

  .page-header h1 {
    font-size: 2.8rem;
    letter-spacing: 3px;
  }

  .line-bar {
    width: 60px;
    height: 3px;
  }

  .line-dot {
    width: 8px;
    height: 8px;
  }

  .page-header p {
    font-size: 1.2rem;
  }

  .circle-shape {
    display: none;
  }

  .features-grid,
  .locations-grid {
    grid-template-columns: 1fr;
  }

  .gallery-grid {
    grid-template-columns: 1fr;
  }
}
</style>
