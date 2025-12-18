<template>
  <div class="macy-gray-landing">
    <!-- Hero Section -->
    <section class="hero-section">
      <div class="hero-image-container">
        <img src="/images/macy_gray_banner.jpg" alt="Macy Gray - Turnê 25 Anos On How Life Is Brasil 2026" class="hero-image" />
        <div class="hero-overlay">
          <div class="hero-content">
            <h1 class="hero-title"><span class="hero-title-m">m</span><span class="hero-title-acy">acy</span><span class="hero-title-gray">gray</span></h1>
            <p class="hero-subtitle"><span class="hero-subtitle-25">25<span class="hero-subtitle-th">th</span></span> <span class="hero-subtitle-ann">ANNIVERSARY</span> <span class="hero-subtitle-tour">TOUR</span></p>
            <p class="hero-dates">Brasil  •  Fevereiro e Março  •  2026</p>
            <a href="#shows" class="cta-primary">Comprar Ingressos</a>
          </div>
        </div>
      </div>
    </section>

    <!-- Introduction Section -->
    <section class="intro-section">
      <div class="container">
        <h2>Uma Celebração Histórica da Música Soul</h2>
        <p>
          Macy Gray retorna ao Brasil para celebrar 25 anos do icônico álbum
          <strong>On How Life Is</strong>, que transformou a música soul moderna e conquistou
          milhões de fãs pelo mundo com hits inesquecíveis como "I Try", "Still" e "Why Didn't You Call Me".
        </p>
        <p>
          Esta turnê especial marca um quarto de século desde o lançamento do disco que
          rendeu a Macy Gray um Grammy e a consolidou como uma das vozes mais distintas
          da música contemporânea.
        </p>
      </div>
    </section>

    <!-- Shows Section -->
    <section id="shows" class="shows-section">
      <div class="container">
        <h2>Datas da Turnê</h2>
        <p class="shows-intro">
          Macy Gray apresentará o álbum <strong>On How Life Is</strong> na íntegra,
          além dos maiores sucessos de sua carreira em oito cidades brasileiras.
        </p>

        <div class="shows-grid">
          <article class="show-card" v-for="show in shows" :key="show.id">
            <div class="show-info">
              <time class="show-date">{{ show.date }}</time>
              <h3 class="show-city">
                {{ show.city }}
                <div class="show-state">{{ show.state }}</div>
              </h3>
              <div class="show-venue">
                <img v-if="show.logo" :src="show.logo" :alt="show.venue" class="venue-logo" />
                <p v-else class="venue-name">{{ show.venue }}</p>
              </div>
            </div>
            <a :href="show.ticketLink" class="cta-secondary" target="_blank" rel="noopener noreferrer">
              Comprar Ingressos
            </a>
          </article>
        </div>
      </div>
    </section>

    <!-- About Album Section -->
    <section class="album-section">
      <div class="container">
        <h2 class="album-title"><span class="album-title-on">On</span> <span class="album-title-how">How</span> <span class="album-title-life">Life Is</span><span class="album-subtitle">25 Anos de História</span></h2>
        <p>
          Lançado em 1999, <strong>On How Life Is</strong> apresentou ao mundo a voz
          inconfundível de Macy Gray e uma abordagem única ao soul, R&B e jazz.
          O álbum vendeu mais de 7 milhões de cópias mundialmente e recebeu cinco
          indicações ao Grammy, vencendo na categoria Melhor Performance Vocal Pop Feminina.
        </p>
        <p>
          Agora, 25 anos depois, Macy Gray celebra este marco histórico trazendo ao
          Brasil um show especial que une nostalgia, emoção e a energia de uma das
          artistas mais autênticas da música internacional.
        </p>
      </div>
    </section>

    <!-- Why Attend Section -->
    <section class="why-attend-section">
      <div class="container">
        <h2>Por Que Este Show É Imperdível</h2>
        <div class="highlights-grid">
          <div class="highlight-item">
            <h3>Álbum Completo</h3>
            <p>
              Ouça <strong>On How Life Is</strong> do início ao fim,
              incluindo "I Try", "Still" e "Why Didn't You Call Me".
            </p>
          </div>
          <div class="highlight-item">
            <h3>Maiores Sucessos</h3>
            <p>
              Além do álbum completo, Macy Gray apresentará os grandes
              hits de toda sua carreira.
            </p>
          </div>
          <div class="highlight-item">
            <h3>Celebração de 25 Anos</h3>
            <p>
              Uma oportunidade única de celebrar um marco histórico
              da música soul moderna.
            </p>
          </div>
          <div class="highlight-item">
            <h3>Voz Inconfundível</h3>
            <p>
              Experimente ao vivo a voz rouca e emotiva que conquistou
              o mundo e se tornou icônica.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Final CTA Section -->
    <section class="final-cta-section">
      <div class="container">
        <h2>Garanta Seu Ingresso</h2>
        <p>
          Não perca a chance de vivenciar esta celebração histórica.
          Os ingressos para a turnê de 25 anos de <strong>On How Life Is</strong>
          estão à venda agora.
        </p>
        <a href="#shows" class="cta-primary cta-large">Ver Todas as Datas</a>
      </div>
    </section>

    <footer class="macy-footer">
      <div class="container">
        <div class="footer-content">
          <div class="footer-branding">
            <div class="footer-logo">
              <img src="/backstage-logo.webp" alt="Backstage Produtora" />
            </div>
            <p class="footer-description">entretenimento premium ao vivo</p>
          </div>
        </div>
        <div class="footer-bottom">
          <p>&copy; {{ currentYear }} Backstage Produtora de Eventos. Todos os direitos reservados.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const currentYear = computed(() => new Date().getFullYear())

const shows = ref([
  {
    id: 1,
    date: '25.02',
    city: 'São Paulo',
    state: 'São Paulo',
    venue: 'Cine Joia',
    logo: null,
    ticketLink: 'https://www.ticketmaster.com.br/event/macy-gray-sao-paulo'
  },
  {
    id: 2,
    date: '27.02',
    city: 'Fortaleza',
    state: 'Ceará',
    venue: 'Clube Ideal Fortaleza',
    logo: null,
    ticketLink: 'https://www.ticketmaster.com.br/event/macy-gray-fortaleza'
  },
  {
    id: 3,
    date: '28.02',
    city: 'Recife',
    state: 'Pernambuco',
    venue: 'Classic Hall',
    logo: null,
    ticketLink: 'https://www.ticketmaster.com.br/event/macy-gray-recife'
  },
  {
    id: 4,
    date: '01.03',
    city: 'Recife',
    state: 'Pernambuco',
    venue: 'Classic Hall',
    logo: null,
    ticketLink: 'https://www.ticketmaster.com.br/event/macy-gray-recife'
  },
  {
    id: 5,
    date: '03.03',
    city: 'Brasília',
    state: 'Distrito Federal',
    venue: 'Ulysses Centro de Convenções',
    logo: null,
    ticketLink: 'https://www.ticketmaster.com.br/event/macy-gray-brasilia'
  },
  {
    id: 6,
    date: '04.03',
    city: 'Porto Alegre',
    state: 'Rio Grande do Sul',
    venue: 'Teatro FIERGS',
    logo: '/images/Logo Teatro Fiergs.png',
    ticketLink: 'https://www.ticketmaster.com.br/event/macy-gray-porto-alegre'
  },
  {
    id: 7,
    date: '05.03',
    city: 'Rio de Janeiro',
    state: 'Rio de Janeiro',
    venue: 'Vivo Rio',
    logo: '/images/VIVO Rio.png',
    ticketLink: 'https://www.ticketmaster.com.br/event/macy-gray-rio-de-janeiro'
  },
  {
    id: 8,
    date: '07.03',
    city: 'Belo Horizonte',
    state: 'Minas Gerais',
    venue: 'BeFly Minas Centro',
    logo: null,
    ticketLink: 'https://www.ticketmaster.com.br/event/macy-gray-belo-horizonte'
  },
  {
    id: 9,
    date: '08.03',
    city: 'Curitiba',
    state: 'Paraná',
    venue: 'Ópera de Arame',
    logo: null,
    ticketLink: 'https://www.ticketmaster.com.br/event/macy-gray-curitiba'
  }
])

const handleTicketClick = (show) => {
  console.log('Ticket clicked for:', show.city)
  // Real ticket links will be added later
}
</script>

<style scoped>
@font-face {
  font-family: 'NHaasGroteskDSPro';
  src: url('/fonts/NHaasGroteskDSPro-95Blk.otf') format('opentype');
  font-weight: 900;
  font-style: normal;
}

@font-face {
  font-family: 'NHaasGroteskDSPro';
  src: url('/fonts/NHaasGroteskDSPro-65Md.otf') format('opentype');
  font-weight: 500;
  font-style: normal;
}

@font-face {
  font-family: 'NHaasGroteskDSPro';
  src: url('/fonts/NHaasGroteskDSPro-55Rg.otf') format('opentype');
  font-weight: 400;
  font-style: normal;
}

.macy-gray-landing {
  background-color: #0f283f;
  color: #fdfffe;
  font-family: 'NHaasGroteskDSPro', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

/* Hero Section */
.hero-section {
  position: relative;
  width: 100%;
  height: 80vh;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  padding: 0;
  margin: 0;
}

.hero-image-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

.hero-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: left;
  display: block;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(to bottom, rgba(15, 40, 63, 0.3) 0%, rgba(15, 40, 63, 0.8) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-content {
  text-align: center;
  padding: 2rem;
  max-width: 900px;
}

.hero-title {
  font-size: clamp(3rem, 10vw, 7rem);
  font-weight: 900;
  color: #f5f2c1;
  margin: 0 0 1rem 0;
  letter-spacing: -0.02em;
  line-height: 1;
  text-transform: lowercase;
}

.hero-title-m {
  color: #f5f2c1;
}

.hero-title-acy {
  color: #fdfffe;
}

.hero-title-gray {
  color: #61b3cb;
}

.hero-subtitle {
  font-size: clamp(1.5rem, 4vw, 2.5rem);
  font-weight: 900;
  color: #fdfffe;
  margin: 0 0 0.5rem 0;
  line-height: 1.2;
  text-transform: uppercase;
}

.hero-subtitle-25 {
  color: #f5f2c1;
}

.hero-subtitle-th {
  font-size: 0.6em;
  text-transform: lowercase;
  vertical-align: super;
}

.hero-subtitle-ann {
  color: #fdfffe;
}

.hero-subtitle-tour {
  color: #61b3cb;
}

.hero-dates {
  font-size: clamp(0.8rem, 2vw, 1.2rem);
  font-weight: 400;
  color: #61b3cb;
  margin: 0 0 3rem 0;
  text-transform: uppercase;
  font-kerning: 2;
}

/* Container */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

/* Sections */
section {
  padding: 5rem 0;
}

section h2 {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 900;
  color: #f5f2c1;
  margin: 0 0 2rem 0;
  line-height: 1.2;
}

section h3 {
  font-size: clamp(1.25rem, 3vw, 1.75rem);
  font-weight: 500;
  color: #fdfffe;
  margin: 0 0 1rem 0;
  line-height: 1.3;
}

section p {
  font-size: clamp(1rem, 2vw, 1.125rem);
  line-height: 1.7;
  color: #fdfffe;
  margin: 0 0 1.5rem 0;
}

section p:last-child {
  margin-bottom: 0;
}

/* Intro Section */
.intro-section {
  background-color: #0f283f;
  text-align: center;
}

.intro-section .container {
  max-width: 800px;
}

/* Shows Section */
.shows-section {
  background-color: #0a1f32;
  text-align: left;
}

.shows-intro {
  text-align: left;
  max-width: 700px;
  margin: 0 0 3rem 0;
}

.shows-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  margin-top: 3rem;
}

.show-card {
  background-color: rgba(97, 179, 203, 0.05);
  border: 1px solid rgba(97, 179, 203, 0.2);
  border-radius: 8px;
  padding: 2rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  transition: all 0.3s ease;
}

.show-card:hover {
  border-color: rgba(97, 179, 203, 0.5);
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(97, 179, 203, 0.15);
}

.show-info {
  margin-bottom: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.show-date {
  display: block;
  font-size: 2rem;
  font-weight: 900;
  color: #61b3cb;
  margin: 0;
}

.show-city {
  font-size: 1.5rem;
  font-weight: 900;
  color: #f5f2c1;
  margin: 0;
}

.show-state {
  color: #fdfffe;
  font-weight: 400;
  font-size: 0.9rem;
  margin-top: 0.25rem;
}

.show-venue {
  min-height: 60px;
  display: flex;
  align-items: center;
  margin: 0;
  color: #61b3cb;
}

.venue-logo {
  max-width: 150px;
  max-height: 50px;
  object-fit: contain;
  object-position: left center;
}

.venue-name {
  font-size: 1rem;
  color: #fdfffe;
  opacity: 0.8;
  margin: 0;
}

/* Album Section */
.album-section {
  background-color: #0f283f;
  text-align: center;
}

.album-section .container {
  max-width: 800px;
}

.album-title {
  font-size: clamp(1.5rem, 4vw, 2.5rem);
  font-weight: 900;
  margin: 0 0 2rem 0;
  line-height: 1.2;
  text-transform: uppercase;
}

.album-title-on {
  color: #f5f2c1;
}

.album-title-how {
  color: #fdfffe;
}

.album-title-life {
  color: #61b3cb;
}

.album-subtitle {
  font-size: 0.5em;
  color: #fdfffe;
  text-transform: uppercase;
  display: block;
  margin-top: 0.5rem;
  font-weight: 900;
}

/* Why Attend Section */
.why-attend-section {
  background-color: #0a1f32;
}

.why-attend-section h2 {
  text-align: center;
}

.highlights-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2.5rem;
  margin-top: 3rem;
}

.highlight-item {
  text-align: center;
  padding: 1.5rem;
}

.highlight-item h3 {
  color: #61b3cb;
  margin-bottom: 1rem;
}

.highlight-item p {
  font-size: 1rem;
  line-height: 1.6;
  margin: 0;
}

/* Final CTA Section */
.final-cta-section {
  background-color: #0f283f;
  text-align: center;
}

.final-cta-section .container {
  max-width: 700px;
}

/* CTAs */
.cta-primary,
.cta-secondary {
  display: inline-block;
  padding: 1rem 2.5rem;
  font-family: 'NHaasGroteskDSPro', sans-serif;
  font-size: 1rem;
  font-weight: 900;
  text-decoration: none;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  border-radius: 4px;
  transition: all 0.3s ease;
  cursor: pointer;
  border: none;
}

.cta-primary {
  background-color: #f5f2c1;
  color: #0f283f;
}

.cta-primary:hover {
  background-color: #fff;
  transform: translateY(-2px);
  box-shadow: 0 4px 16px rgba(245, 242, 193, 0.3);
}

.cta-secondary {
  background-color: transparent;
  color: #61b3cb;
  border: 2px solid #61b3cb;
  width: 100%;
  text-align: center;
}

.cta-secondary:hover {
  background-color: #61b3cb;
  color: #0f283f;
  transform: translateY(-2px);
}

.cta-large {
  padding: 1.25rem 3rem;
  font-size: 1.125rem;
}

/* Responsive */
@media (max-width: 768px) {
  section {
    padding: 3rem 0;
  }

  .hero-section {
    height: 65vh;
  }

  .shows-grid {
    grid-template-columns: 1fr;
  }  .highlights-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .hero-content {
    padding: 1rem;
  }
}

/* Smooth Scroll */
html {
  scroll-behavior: smooth;
}

/* Strong text emphasis */
strong {
  color: #f5f2c1;
  font-weight: 500;
}

/* Footer Section */
.macy-footer {
  background-color: #000000;
  color: #fdfffe;
  padding: 3rem 0 1rem;
  border-top: 2px solid #cb0000;
  margin-top: 5rem;
}

.footer-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.footer-branding {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.footer-logo {
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.footer-logo img {
  max-height: 60px;
  max-width: 200px;
  object-fit: contain;
}

.footer-tagline {
  font-size: 1.25rem;
  font-weight: 700;
  color: #cb0000;
  margin: 0;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}

.footer-description {
  font-size: 0.875rem;
  color: #fdfffe;
  opacity: 0.8;
  margin: 0;
  letter-spacing: 0.02em;
  text-transform: lowercase;
}

.footer-bottom {
  text-align: center;
  padding-top: 2rem;
  border-top: 1px solid rgba(253, 249, 237, 0.1);
}

.footer-bottom p {
  font-size: 0.875rem;
  color: #fdfffe;
  opacity: 0.6;
  margin: 0;
}

/* Footer Responsive */
@media (max-width: 768px) {
  .macy-footer {
    padding: 2rem 1rem 1rem;
    margin-top: 3rem;
  }

  .footer-content {
    padding: 0 1rem;
  }

  .footer-logo {
    height: 50px;
  }

  .footer-tagline {
    font-size: 1rem;
  }

  .footer-description {
    font-size: 0.75rem;
  }

  .footer-bottom {
    padding: 1.5rem 1rem 0;
  }

  .footer-bottom p {
    font-size: 0.75rem;
  }
}
</style>
