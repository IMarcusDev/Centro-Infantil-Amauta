<template>
  <div class="home">
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-background">
        <img src="/images/hero-bg.jpg" alt="Centro Infantil Amauta" />
        <div class="hero-overlay"></div>
      </div>
      <div class="container">
        <div class="hero-content">
          <h1 class="hero-title fade-in-up">¡ÚNETE a nosotros!</h1>
          <p class="hero-subtitle fade-in-up">Pregunta por nuestros beneficios</p>
          <router-link to="/contacto" class="btn btn-primary btn-large fade-in-up">
            ¡Admisiones abiertas!
          </router-link>
        </div>
      </div>
      <div class="hero-decorations">
        <img src="/images/decoration-left.png" alt="" class="decoration decoration-left" />
        <img src="/images/decoration-right.png" alt="" class="decoration decoration-right" />
      </div>
    </section>

    <!-- Propuesta de Valor Única - APP -->
    <section class="value-proposition">
      <div class="container">
        <div class="value-grid">
          <div class="value-image">
            <div class="phone-mockup">
              <img src="/images/app-mockup.png" alt="App de seguimiento" />
              <div class="phone-frame"></div>
            </div>
          </div>
          <div class="value-content">
            <span class="value-badge">TECNOLOGÍA INNOVADORA</span>
            <h2 class="value-title">
              Mantente Conectado con el Día de tu Hijo/a
            </h2>
            <p class="value-description">
              Somos el único centro infantil en la zona que cuenta con una <strong>aplicación móvil exclusiva</strong>
              donde los padres reciben información detallada y en tiempo real sobre las actividades diarias de sus hijos.
            </p>

            <div class="value-features">
              <div class="feature-item">
                <div class="feature-icon">
                  <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
                    <polyline points="14 2 14 8 20 8"/>
                    <line x1="16" y1="13" x2="8" y2="13"/>
                    <line x1="16" y1="17" x2="8" y2="17"/>
                    <polyline points="10 9 9 9 8 9"/>
                  </svg>
                </div>
                <div class="feature-text">
                  <h4>Registro de Actividades</h4>
                  <p>Conoce todas las actividades realizadas durante el día</p>
                </div>
              </div>

              <div class="feature-item">
                <div class="feature-icon">
                  <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/>
                    <polyline points="22 4 12 14.01 9 11.01"/>
                  </svg>
                </div>
                <div class="feature-text">
                  <h4>Evaluación del Desempeño</h4>
                  <p>Seguimiento personalizado del progreso y desarrollo</p>
                </div>
              </div>

              <div class="feature-item">
                <div class="feature-icon">
                  <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
                  </svg>
                </div>
                <div class="feature-text">
                  <h4>Observaciones Diarias</h4>
                  <p>Comentarios y notas personalizadas de las educadoras</p>
                </div>
              </div>

              <div class="feature-item">
                <div class="feature-icon">
                  <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <rect x="3" y="4" width="18" height="18" rx="2" ry="2"/>
                    <line x1="16" y1="2" x2="16" y2="6"/>
                    <line x1="8" y1="2" x2="8" y2="6"/>
                    <line x1="3" y1="10" x2="21" y2="10"/>
                  </svg>
                </div>
                <div class="feature-text">
                  <h4>Reporte Diario Automático</h4>
                  <p>Información enviada automáticamente al finalizar cada jornada</p>
                </div>
              </div>
            </div>

            <div class="value-cta">
              <p class="trust-message">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
                </svg>
                <strong>Transparencia y confianza total.</strong> Tendrás la tranquilidad de saber exactamente
                qué hace tu hijo/a y la atención especializada que recibe cada día.
              </p>
              <router-link to="/contacto" class="btn btn-secondary">
                Conoce más sobre nuestra app
              </router-link>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Filosofía -->
    <section class="philosophy section">
      <div class="wave-divider">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 120" preserveAspectRatio="none">
          <path d="M321.39,56.44c58-10.79,114.16-30.13,172-41.86,82.39-16.72,168.19-17.73,250.45-.39C823.78,31,906.67,72,985.66,92.83c70.05,18.48,146.53,26.09,214.34,3V0H0V27.35A600.21,600.21,0,0,0,321.39,56.44Z" fill="currentColor"></path>
        </svg>
      </div>
      <div class="container">
        <h2 class="section-title">Nuestra Filosofía</h2>
        <div class="philosophy-grid">
          <div class="philosophy-text">
            <p>
              La filosofía institucional se fundamenta en la concepción del niño y la niña como seres competentes, curiosos y protagonistas de su aprendizaje. Se promueve una educación basada en el respeto, la escucha activa, la investigación, el juego y la interacción con el entorno, fomentando el pensamiento crítico, la autonomía y la expresión a través de los cien lenguajes.
            </p>
            <p>
              Somos gestoras de una propuesta de educación activa en las primeras etapas de la infancia.
            </p>
          </div>
          <div class="philosophy-image">
            <img src="/images/philosophy.jpg" alt="Filosofía Reggio Emilia" />
          </div>
        </div>
      </div>
    </section>

    <!-- Principios -->
    <section class="principles section">
      <div class="container">
        <h2 class="section-title">Nuestros Principios y Cultura de Ludoteca</h2>
        <div class="principles-grid">
          <div class="principle-card">
            <div class="principle-image">
              <img src="/images/principle1.jpg" alt="Pedagogía colaborativa" />
            </div>
            <h3>Pedagogía colaborativa</h3>
            <p>Niños, niñas, educadores y padres participan en la educación</p>
          </div>

          <div class="principle-card">
            <div class="principle-image">
              <img src="/images/principle2.jpg" alt="Niños protagonistas" />
            </div>
            <h3>Niños y niñas como protagonistas del aprendizaje</h3>
          </div>

          <div class="principle-card">
            <div class="principle-image">
              <img src="/images/principle3.jpg" alt="Pedagogía de las relaciones" />
            </div>
            <h3>Pedagogía de las relaciones y del escucha</h3>
          </div>

          <div class="principle-card">
            <div class="principle-image">
              <img src="/images/principle4.jpg" alt="Autonomía" />
            </div>
            <h3>Autonomía eje central para el desarrollo de habilidades</h3>
          </div>

          <div class="principle-card">
            <div class="principle-image">
              <img src="/images/principle5.jpg" alt="Ambientes innovadores" />
            </div>
            <h3>Ambientes innovadores y conectados a la naturaleza</h3>
          </div>

          <div class="principle-card">
            <div class="principle-image">
              <img src="/images/principle6.jpg" alt="Documentación pedagógica" />
            </div>
            <h3>Documentación pedagógica como base de la reflexión</h3>
          </div>
        </div>
      </div>
    </section>

    <!-- Juego Libre
    <section class="free-play section" style="background: var(--light-blue);">
      <div class="container">
        <h2 class="section-title">Juego Libre y Pedagogía Activa</h2>
        <div class="play-grid">
          <div class="play-card">
            <div class="play-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="12" cy="12" r="10"/>
                <path d="M12 6v6l4 2"/>
              </svg>
            </div>
            <h3>El juego como elemento importante y necesario para generar AGENCIA</h3>
          </div>

          <div class="play-card">
            <div class="play-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/>
                <circle cx="9" cy="7" r="4"/>
                <path d="M23 21v-2a4 4 0 0 0-3-3.87"/>
                <path d="M16 3.13a4 4 0 0 1 0 7.75"/>
              </svg>
            </div>
            <h3>Actividades lúdicas que conectan la indagación, conceptos e intereses personales</h3>
          </div>

          <div class="play-card">
            <div class="play-icon">
              <svg xmlns="http://www.w3.org/2000/svg" width="60" height="60" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
                <line x1="9" y1="10" x2="15" y2="10"/>
                <line x1="12" y1="7" x2="12" y2="13"/>
              </svg>
            </div>
            <h3>Aprendizaje de la Lengua como herramienta de comunicación</h3>
          </div>
        </div>
      </div>
    </section> -->

    <!-- CTA Final -->
    <section class="cta-section">
      <div class="container">
        <div class="cta-content">
          <h2>¿Listo para unirte a nuestra familia?</h2>
          <p>Descubre cómo podemos acompañar el desarrollo integral de tu hijo/a</p>
          <router-link to="/contacto" class="btn btn-primary btn-large">
            Solicita información
          </router-link>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'HomeView'
}
</script>

<style scoped>
/* Hero Section */
.hero {
  position: relative;
  height: 100vh;
  min-height: 700px;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  margin-top: -90px;
  padding-top: 90px;
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.hero-background img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  animation: kenburns 20s ease-in-out infinite alternate;
}

@keyframes kenburns {
  0% {
    transform: scale(1);
  }
  100% {
    transform: scale(1.1);
  }
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(0, 201, 167, 0.85) 0%, rgba(74, 144, 226, 0.75) 50%, rgba(155, 89, 182, 0.70) 100%);
  animation: gradientShift 15s ease infinite;
}

@keyframes gradientShift {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.9;
  }
}

.hero-content {
  position: relative;
  z-index: 2;
  text-align: center;
  color: white;
  max-width: 900px;
}

.hero-title {
  font-size: 4.5rem;
  font-weight: 800;
  margin-bottom: 25px;
  text-shadow: 3px 3px 30px rgba(0, 0, 0, 0.4);
  animation: fadeInUp 1s ease-out 0.2s both;
  letter-spacing: -1px;
  line-height: 1.1;
}

.hero-subtitle {
  font-size: 2.2rem;
  margin-bottom: 50px;
  font-weight: 500;
  text-shadow: 2px 2px 15px rgba(0, 0, 0, 0.3);
  animation: fadeInUp 1s ease-out 0.4s both;
  letter-spacing: 0.5px;
}

.btn-large {
  font-size: 1.3rem;
  padding: 22px 55px;
  animation: fadeInUp 1s ease-out 0.6s both, pulse 2s ease-in-out 2s infinite;
  box-shadow: 0 15px 40px rgba(0, 201, 167, 0.4);
  text-transform: uppercase;
  letter-spacing: 1px;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}

.hero-decorations {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  pointer-events: none;
  z-index: 1;
}

.decoration {
  position: absolute;
  width: 200px;
  opacity: 0.3;
}

.decoration-left {
  left: 50px;
  top: 50%;
  transform: translateY(-50%);
}

.decoration-right {
  right: 50px;
  top: 30%;
}

/* Value Proposition */
.value-proposition {
  padding: 120px 0;
  background: linear-gradient(180deg, #ffffff 0%, #f8f9fa 50%, #ffffff 100%);
  position: relative;
  overflow: hidden;
}

.value-proposition::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -10%;
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, rgba(0, 201, 167, 0.08) 0%, transparent 70%);
  border-radius: 50%;
  animation: float 8s ease-in-out infinite;
}

.value-proposition::after {
  content: '';
  position: absolute;
  bottom: -30%;
  left: -5%;
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, rgba(74, 144, 226, 0.08) 0%, transparent 70%);
  border-radius: 50%;
  animation: float 10s ease-in-out infinite reverse;
}

.value-grid {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 60px;
  align-items: center;
}

.value-image {
  position: relative;
}

.phone-mockup {
  position: relative;
  max-width: 400px;
  margin: 0 auto;
}

.phone-mockup img {
  width: 100%;
  filter: drop-shadow(0 20px 40px rgba(0, 0, 0, 0.2));
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-20px);
  }
}

.value-badge {
  display: inline-block;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  color: white;
  padding: 8px 20px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 1px;
  margin-bottom: 20px;
}

.value-title {
  font-size: 2.8rem;
  color: var(--dark-blue);
  margin-bottom: 25px;
  line-height: 1.2;
}

.value-description {
  font-size: 1.15rem;
  color: var(--text-dark);
  margin-bottom: 40px;
  line-height: 1.8;
}

.value-features {
  display: grid;
  gap: 25px;
  margin-bottom: 40px;
}

.feature-item {
  display: flex;
  gap: 20px;
  align-items: start;
  background: white;
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.06);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  border: 2px solid transparent;
  position: relative;
  overflow: hidden;
}

.feature-item::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(0, 201, 167, 0.03), rgba(74, 144, 226, 0.03));
  opacity: 0;
  transition: opacity 0.4s ease;
}

.feature-item:hover {
  transform: translateX(10px) translateY(-5px);
  box-shadow: 0 15px 45px rgba(0, 201, 167, 0.15);
  border-color: rgba(0, 201, 167, 0.3);
}

.feature-item:hover::before {
  opacity: 1;
}

.feature-icon {
  flex-shrink: 0;
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
}

.feature-text h4 {
  font-size: 1.1rem;
  color: var(--dark-blue);
  margin-bottom: 8px;
}

.feature-text p {
  color: var(--text-light);
  font-size: 0.95rem;
}

.value-cta {
  background: var(--light-blue);
  padding: 30px;
  border-radius: 15px;
  border-left: 4px solid var(--primary-color);
}

.trust-message {
  display: flex;
  gap: 15px;
  align-items: start;
  margin-bottom: 25px;
  font-size: 1.05rem;
  line-height: 1.7;
  color: var(--text-dark);
}

.trust-message svg {
  flex-shrink: 0;
  color: var(--primary-color);
  margin-top: 3px;
}

/* Philosophy */
.philosophy {
  position: relative;
  background: var(--light-blue);
}

.philosophy .wave-divider {
  position: absolute;
  top: -79px;
  left: 0;
  width: 100%;
}

.philosophy .wave-divider svg {
  color: var(--light-blue);
}

.philosophy-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.philosophy-text p {
  font-size: 1.15rem;
  line-height: 1.9;
  margin-bottom: 25px;
  color: var(--text-dark);
}

.philosophy-image img {
  border-radius: 20px;
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
}

/* Principles */
.principles-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 35px;
}

.principle-card {
  background: white;
  border-radius: 25px;
  overflow: hidden;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
  transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  transform-style: preserve-3d;
}

.principle-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(0, 201, 167, 0.05), rgba(74, 144, 226, 0.05));
  opacity: 0;
  transition: opacity 0.5s ease;
  z-index: 0;
}

.principle-card:hover {
  transform: translateY(-15px) rotateX(2deg);
  box-shadow: 0 20px 60px rgba(0, 201, 167, 0.18);
}

.principle-card:hover::before {
  opacity: 1;
}

.principle-image {
  height: 240px;
  overflow: hidden;
  position: relative;
}

.principle-image::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(180deg, transparent 0%, rgba(0, 0, 0, 0.3) 100%);
  opacity: 0;
  transition: opacity 0.5s ease;
}

.principle-card:hover .principle-image::after {
  opacity: 1;
}

.principle-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.principle-card:hover .principle-image img {
  transform: scale(1.15);
}

.principle-card h3 {
  padding: 25px;
  font-size: 1.1rem;
  color: var(--dark-blue);
  line-height: 1.5;
  text-align: center;
}

.principle-card p {
  padding: 0 25px 25px;
  color: var(--text-light);
  text-align: center;
}

/* Free Play */
.play-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 35px;
}

.play-card {
  background: white;
  padding: 40px;
  border-radius: 20px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
}

.play-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.12);
}

.play-icon {
  width: 100px;
  height: 100px;
  margin: 0 auto 25px;
  background: linear-gradient(135deg, var(--warning), var(--accent-color));
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
}

.play-card h3 {
  font-size: 1.15rem;
  color: var(--dark-blue);
  line-height: 1.6;
}

/* CTA Section */
.cta-section {
  padding: 120px 0;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
  color: white;
  text-align: center;
  position: relative;
  overflow: hidden;
}

.cta-section::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.1) 1px, transparent 1px);
  background-size: 50px 50px;
  animation: moveBackground 20s linear infinite;
  opacity: 0.3;
}

@keyframes moveBackground {
  0% {
    transform: translate(0, 0);
  }
  100% {
    transform: translate(50px, 50px);
  }
}

.cta-content {
  position: relative;
  z-index: 1;
}

.cta-content h2 {
  font-size: 3rem;
  margin-bottom: 25px;
  font-weight: 700;
  text-shadow: 2px 2px 20px rgba(0, 0, 0, 0.2);
  animation: fadeInUp 0.8s ease-out;
}

.cta-content p {
  font-size: 1.35rem;
  margin-bottom: 40px;
  opacity: 0.95;
  text-shadow: 1px 1px 10px rgba(0, 0, 0, 0.2);
  animation: fadeInUp 0.8s ease-out 0.2s both;
}

.cta-content .btn {
  animation: fadeInUp 0.8s ease-out 0.4s both, floatBtn 3s ease-in-out 1s infinite;
  font-size: 1.2rem;
  padding: 20px 50px;
}

@keyframes floatBtn {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

/* Responsive */
@media (max-width: 1024px) {
  .value-grid,
  .philosophy-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  .value-image {
    order: -1;
  }
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 2.5rem;
  }

  .hero-subtitle {
    font-size: 1.3rem;
  }

  .value-title {
    font-size: 2rem;
  }

  .decoration {
    display: none;
  }

  .principles-grid,
  .play-grid {
    grid-template-columns: 1fr;
  }
}
</style>
