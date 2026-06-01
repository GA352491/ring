<script setup>
import { onMounted, ref, onUnmounted } from 'vue';
import gsap from 'gsap';
import ScrollTrigger from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

// State
const entranceStage = ref(1); // 1 = Flowers, 2 = Ring Box, 3 = Envelope, 4 = Website
const isPlaying = ref(false);
const bgMusic = ref(null);

// Particles
const particles = ref([]);
const numParticles = 40;

// Countdown
const targetDate = new Date('2026-06-21T18:00:00').getTime();
const days = ref(0);
const hours = ref(0);
const minutes = ref(0);
const seconds = ref(0);
let timerInterval = null;

const updateCountdown = () => {
  const now = new Date().getTime();
  const distance = targetDate - now;

  if (distance < 0) {
    clearInterval(timerInterval);
    return;
  }

  days.value = Math.floor(distance / (1000 * 60 * 60 * 24));
  hours.value = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
  minutes.value = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
  seconds.value = Math.floor((distance % (1000 * 60)) / 1000);
};

// Actions
const startMusic = () => {
  if (bgMusic.value && !isPlaying.value) {
    bgMusic.value.play().then(() => {
      isPlaying.value = true;
    }).catch(e => console.log("Audio autoplay prevented"));
  }
};

const revealRingBox = () => {
  startMusic();
  gsap.to('.floral-leaf', { 
    y: (i) => i % 2 === 0 ? -300 : 300, 
    x: (i) => i % 3 === 0 ? -300 : 300, 
    opacity: 0, 
    duration: 2, 
    stagger: 0.1, 
    ease: 'power2.inOut' 
  });
  
  gsap.to('.floral-layer', { opacity: 0, delay: 1, duration: 1, onComplete: () => {
    entranceStage.value = 2;
    gsap.fromTo('.ring-box', { scale: 0.5, opacity: 0 }, { scale: 1, opacity: 1, duration: 1, ease: 'back.out(1.5)' });
  }});
};

const openRingBox = () => {
  gsap.to('.ring-box-top', { rotateX: 120, duration: 1, transformOrigin: 'top', ease: 'power2.inOut' });
  gsap.to('.ring-box-glow', { opacity: 1, scale: 8, duration: 1.5, ease: 'power2.inOut' });
  gsap.to('.the-ring', { y: -20, opacity: 1, scale: 1.2, duration: 1, delay: 0.5, ease: 'back.out(2)' });
  
  gsap.to('.entrance-overlay', { opacity: 0, duration: 1.5, delay: 2.2, onComplete: () => {
    entranceStage.value = 4;
    startExperience();
  }});
};

const toggleMusic = () => {
  if (isPlaying.value) {
    bgMusic.value.pause();
  } else {
    bgMusic.value.play();
  }
  isPlaying.value = !isPlaying.value;
};

const startExperience = () => {
  const tl = gsap.timeline();
  
  tl.fromTo('.hero-image', 
    { scale: 1.2, filter: "blur(10px)" },
    { scale: 1, filter: "blur(0px)", duration: 2, ease: "power2.out" }
  )
  .fromTo('.hero-content > *',
    { y: 50, opacity: 0 },
    { y: 0, opacity: 1, duration: 1, stagger: 0.2, ease: "power3.out" },
    "-=1.5"
  );

  setTimeout(initScrollAnimations, 1500);
};

const initScrollAnimations = () => {
  // Parallax Hero
  gsap.to('.hero-image', {
    yPercent: 30,
    ease: "none",
    scrollTrigger: {
      trigger: ".hero",
      start: "top top",
      end: "bottom top",
      scrub: true
    }
  });

  // Section Reveal Animations
  const sections = gsap.utils.toArray('.reveal-section');
  sections.forEach(section => {
    gsap.fromTo(section, 
      { y: 100, opacity: 0 },
      {
        y: 0,
        opacity: 1,
        duration: 1.5,
        ease: "power3.out",
        scrollTrigger: {
          trigger: section,
          start: "top 85%",
        }
      }
    );
  });
};

onMounted(() => {
  // Loop music perfectly at 17 seconds
  if (bgMusic.value) {
    bgMusic.value.addEventListener('timeupdate', () => {
      if (bgMusic.value.currentTime >= 13) {
        bgMusic.value.currentTime = 0;
        bgMusic.value.play();
      }
    });
  }

  for (let i = 0; i < numParticles; i++) {
    particles.value.push({
      id: i,
      left: Math.random() * 100 + 'vw',
      top: Math.random() * 100 + 'vh',
      scale: Math.random() * 1.5 + 0.5,
      opacity: Math.random() * 0.5 + 0.2
    });
  }

  updateCountdown();
  timerInterval = setInterval(updateCountdown, 1000);

  setTimeout(() => {
    gsap.utils.toArray('.particle').forEach(p => {
      gsap.to(p, {
        y: "-=100",
        x: () => Math.random() * 50 - 25,
        rotation: () => Math.random() * 360,
        duration: () => Math.random() * 10 + 10,
        repeat: -1,
        yoyo: true,
        ease: "sine.inOut"
      });
    });
  }, 100);
});

onUnmounted(() => {
  clearInterval(timerInterval);
});

const googleCalendarUrl = "https://calendar.google.com/calendar/render?action=TEMPLATE&text=Engagement+Ceremony:+Anulekha+&+Samarth&dates=20260621T123000Z/20260621T153000Z&details=Join+us+to+celebrate+the+engagement+of+Anulekha+and+Samarth!&location=The+Westin,+Hyderabad+Mindspace";
</script>

<template>
  <div class="app-wrapper">
    
    <!-- Audio Player Element -->
    <audio ref="bgMusic" src="/music.mp3" loop></audio>

    <!-- Music Toggle Button -->
    <button v-if="entranceStage === 4" class="music-toggle" @click="toggleMusic">
      <svg v-if="isPlaying" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="6" y="4" width="4" height="16"></rect><rect x="14" y="4" width="4" height="16"></rect></svg>
      <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="5 3 19 12 5 21 5 3"></polygon></svg>
    </button>

    <!-- THE GRAND JOURNEY ENTRANCE -->
    <div v-if="entranceStage < 4" class="entrance-overlay">
      
      <!-- Stage 1: Floral Reveal -->
      <div v-if="entranceStage === 1" class="floral-layer" @click="revealRingBox">
        <div class="floral-container">
          <div v-for="i in 12" :key="'f'+i" class="floral-leaf" :style="{ '--rot': (i * 30) + 'deg' }">
             🌸
          </div>
        </div>
        <p class="entrance-hint pulse">Tap the flowers to begin</p>
      </div>

      <!-- Stage 2: Ring Box -->
      <div v-if="entranceStage === 2" class="ring-box-layer">
        <div class="ring-box-glow"></div>
        <div class="ring-box" @click="openRingBox">
          <div class="ring-box-bottom">
            <div class="ring-cushion"></div>
            <div class="the-ring">💍</div>
          </div>
          <div class="ring-box-top">
            <div class="ring-box-inner"></div>
            <div class="box-engraving">
              <span>A</span>
              <div class="engraving-divider"></div>
              <span>S</span>
            </div>
          </div>
          <div class="ring-box-hinge"></div>
        </div>
        <p class="entrance-hint pulse mt">Open the box</p>
      </div>
    </div>

    <!-- Floating Particles -->
    <div class="particles">
      <div 
        v-for="p in particles" 
        :key="p.id" 
        class="particle"
        :style="{ left: p.left, top: p.top, transform: `scale(${p.scale})`, opacity: p.opacity }"
      ></div>
    </div>

    <!-- Main Invitation -->
    <div class="invitation-container" v-show="entranceStage === 4">
      
      <!-- Hero Section -->
      <section class="hero">
        <div class="hero-overlay"></div>
        <img src="/hero.png" alt="Engagement Setup" class="hero-image" />
        
        <div class="hero-content">
          <p class="pre-title tracking-widest">With hearts full of joy & gratitude</p>
          <h1 class="title gold-text">Anulekha <span class="ampersand">&</span> Samarth</h1>
          <p class="subtitle">Are getting engaged</p>
        </div>
      </section>

      <!-- Intro Section -->
      <section class="intro reveal-section relative-section">
        <div class="glass-card intro-card">
          <p class="intro-text">God has blessed our family with a beautiful moment.</p>
          <p class="intro-text mt-4">Our beloved daughter</p>
          <h3 class="intro-names gold-text">ANULEKHA</h3>
          <p class="intro-text">is getting engaged to</p>
          <h3 class="intro-names gold-text">SAMARTH</h3>
          
          <div class="decorative-line"></div>
          
          <p class="intro-message">
            A new journey begins with your blessings.<br/>
            We humbly request your gracious presence to shower the couple with love & best wishes as they exchange rings.
          </p>
          
          <div class="parents-section">
            <p class="with-love">With love,</p>
            <p class="parents-names">Banala Srinath & Vani</p>
          </div>
        </div>
      </section>

      <!-- Details Section with Countdown and Calendar -->
      <section class="details reveal-section relative-section">
        <div class="glass-card details-card">
          <h2 class="section-title gold-text">The Celebration</h2>
          
          <!-- Countdown Timer -->
          <div class="countdown-container">
            <div class="time-box">
              <span class="number">{{ days }}</span>
              <span class="label">Days</span>
            </div>
            <div class="time-box">
              <span class="number">{{ hours }}</span>
              <span class="label">Hours</span>
            </div>
            <div class="time-box">
              <span class="number">{{ minutes }}</span>
              <span class="label">Mins</span>
            </div>
            <div class="time-box">
              <span class="number">{{ seconds }}</span>
              <span class="label">Secs</span>
            </div>
          </div>

          <div class="info-grid" style="margin-top: 4rem;">
            <div class="info-item">
              <div class="icon-wrapper">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect><line x1="16" y1="2" x2="16" y2="6"></line><line x1="8" y1="2" x2="8" y2="6"></line><line x1="3" y1="10" x2="21" y2="10"></line></svg>
              </div>
              <h3>When</h3>
              <p class="primary-detail">Sunday, 21st June 2026</p>
              <p class="secondary-detail">Muhurtham: 6:00 PM</p>
              
              <div class="calendar-buttons">
                <a :href="googleCalendarUrl" target="_blank" class="calendar-btn">Add to Google Calendar</a>
              </div>
            </div>
            
            <div class="info-item">
              <div class="icon-wrapper">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>
              </div>
              <h3>Where</h3>
              <p class="primary-detail">The Westin</p>
              <p class="secondary-detail">Hyderabad Mindspace</p>
              <div class="calendar-buttons">
                <a href="https://maps.google.com/?q=The+Westin+Hyderabad+Mindspace" target="_blank" class="calendar-btn">View on Map</a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Enhanced RSVP Form 
      <section class="footer-section reveal-section relative-section">
         <div class="glass-card rsvp-card">
            <h2 class="section-title gold-text">RSVP</h2>
            <p class="footer-text">We look forward to celebrating this beautiful beginning with you.</p>
            
            <form class="rsvp-form" @submit.prevent>
              <div class="form-group">
                <input type="text" placeholder="Full Name" required />
              </div>
              <div class="form-group">
                <select required>
                  <option value="" disabled selected>Will you attend?</option>
                  <option value="yes">Joyfully Accept</option>
                  <option value="no">Regretfully Decline</option>
                </select>
              </div>
              <div class="form-group">
                <select required>
                  <option value="" disabled selected>Number of Guests</option>
                  <option value="1">1</option>
                  <option value="2">2</option>
                  <option value="3">3</option>
                  <option value="4">4+</option>
                </select>
              </div>
              <div class="form-group">
                <input type="text" placeholder="Dietary Restrictions (Optional)" />
              </div>
              <div class="form-group">
                <input type="text" placeholder="What song will get you on the dance floor?" />
              </div>
              
              <button type="submit" class="premium-btn" style="margin-top: 1.5rem;">Send RSVP</button>
            </form>
         </div>
      </section>-->

    </div>
  </div>
</template>

<style scoped>
.app-wrapper {
  background-image: radial-gradient(circle at 50% 0%, #ffffff 0%, #FAFAF8 100%);
}
.invitation-container { width: 100%; min-height: 100vh; }
.relative-section { position: relative; z-index: 10; padding: 6rem 2rem; display: flex; justify-content: center; }

/* =========================================
   THE GRAND JOURNEY ENTRANCE STYLES
========================================= */
.entrance-overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100vh;
  background-color: var(--bg-color); z-index: 10000;
  display: flex; flex-direction: column; align-items: center; justify-content: center; overflow: hidden;
}

.entrance-hint {
  position: absolute; bottom: 3rem; font-family: var(--font-sans); font-size: 0.9rem;
  color: var(--gold-dark); letter-spacing: 3px; text-transform: uppercase;
}
.pulse { animation: pulse 2s infinite; }
@keyframes pulse { 0% { opacity: 0.4; } 50% { opacity: 1; } 100% { opacity: 0.4; } }
.mt { margin-top: 10rem; position: relative; bottom: auto; }
.mt-huge { margin-top: 15rem; position: relative; bottom: auto; }

/* Stage 1: Floral Reveal */
.floral-layer {
  position: absolute; width: 100%; height: 100%;
  display: flex; align-items: center; justify-content: center;
  background: radial-gradient(circle at center, #FDFBF7, #EAE4D3);
  cursor: pointer;
}
.floral-container {
  position: relative; width: 300px; height: 300px;
}
.floral-leaf {
  position: absolute; top: 50%; left: 50%;
  font-size: 6rem;
  transform: translate(-50%, -50%) rotate(var(--rot)) translateY(-100px);
  filter: drop-shadow(0 10px 10px rgba(0,0,0,0.1));
}

/* Stage 2: Ring Box */
.ring-box-layer {
  position: absolute; width: 100%; height: 100%;
  display: flex; align-items: center; justify-content: center; flex-direction: column;
}
.ring-box {
  position: relative; width: 140px; height: 140px;
  perspective: 1200px; cursor: pointer; z-index: 2;
  filter: drop-shadow(0 20px 30px rgba(0,0,0,0.4));
}
.ring-box-bottom {
  position: absolute; bottom: 0; width: 100%; height: 50%;
  background: linear-gradient(135deg, #8B0000, #5C0000); /* Rich Burgundy velvet */
  border-radius: 10px 10px 20px 20px;
  box-shadow: inset 0 -10px 20px rgba(0,0,0,0.5), inset 0 2px 5px rgba(255,255,255,0.2);
  display: flex; align-items: center; justify-content: center;
}
.ring-cushion {
  width: 80%; height: 80%;
  background: linear-gradient(to bottom, #FFF8DC, #E8E2CD); /* Cream velvet cushion */
  border-radius: 10px;
  box-shadow: inset 0 5px 10px rgba(0,0,0,0.1), 0 5px 10px rgba(0,0,0,0.4);
  position: relative;
}
.ring-cushion::after {
  content: ''; position: absolute; top: 50%; left: 10%; width: 80%; height: 4px;
  background: rgba(0,0,0,0.1); transform: translateY(-50%); border-radius: 5px;
}
.the-ring {
  position: absolute; top: 15%; left: 50%; transform: translateX(-50%);
  font-size: 3.5rem; opacity: 0; z-index: 3;
  filter: drop-shadow(0 0 10px rgba(255, 215, 0, 0.8));
}
.ring-box-top {
  position: absolute; top: 0; width: 100%; height: 50%;
  background: linear-gradient(135deg, #990000, #660000);
  border-radius: 20px 20px 10px 10px;
  transform-origin: bottom;
  box-shadow: inset 0 10px 20px rgba(255,255,255,0.1), 0 -5px 15px rgba(0,0,0,0.2);
  overflow: hidden;
}
.ring-box-inner {
  position: absolute; bottom: 0; width: 100%; height: 100%;
  background: #FFF8DC; opacity: 0.8;
  box-shadow: inset 0 -10px 20px rgba(0,0,0,0.3);
}
.ring-box-hinge {
  position: absolute; top: 50%; left: 10%; width: 80%; height: 2px;
  background: linear-gradient(90deg, #D4AF37, #F3E5AB, #D4AF37);
  box-shadow: 0 1px 3px rgba(0,0,0,0.5);
}
.ring-box-glow {
  position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
  width: 80px; height: 80px;
  background: radial-gradient(circle, rgba(255,223,0,0.9) 0%, rgba(255,223,0,0) 70%);
  opacity: 0; z-index: 1; pointer-events: none;
  filter: blur(10px);
}
.box-engraving {
  position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
  display: flex; align-items: center; gap: 8px;
  z-index: 2;
}
.box-engraving span {
  font-family: var(--font-serif); font-size: 1.8rem; font-weight: 700;
  color: transparent;
  background: linear-gradient(135deg, #D4AF37, #F3E5AB, #AA8222);
  -webkit-background-clip: text; background-clip: text;
  text-shadow: 0 0 8px rgba(212, 175, 55, 0.3);
  letter-spacing: 2px;
}
.engraving-divider {
  width: 2px; height: 20px;
  background: linear-gradient(to bottom, transparent, #D4AF37, transparent);
}

/* =========================================
   REST OF INVITATION STYLES
========================================= */
.music-toggle { position: fixed; bottom: 2rem; right: 2rem; width: 50px; height: 50px; background-color: var(--gold-primary); color: white; border: none; border-radius: 50%; cursor: pointer; z-index: 9999; display: flex; align-items: center; justify-content: center; box-shadow: 0 4px 15px rgba(212, 175, 55, 0.4); transition: transform 0.3s ease; }
.music-toggle:hover { transform: scale(1.1); }
.music-toggle svg { width: 20px; height: 20px; }
.countdown-container { display: flex; justify-content: center; gap: 2rem; margin: 0 auto; }
.time-box { display: flex; flex-direction: column; align-items: center; background: rgba(212, 175, 55, 0.05); border: 1px solid rgba(212, 175, 55, 0.2); border-radius: 12px; padding: 1.5rem 1rem; min-width: 90px; }
.time-box .number { font-family: var(--font-serif); font-size: 2.5rem; color: var(--gold-dark); line-height: 1; margin-bottom: 0.5rem; }
.time-box .label { font-size: 0.8rem; text-transform: uppercase; letter-spacing: 2px; color: var(--text-light); }
.calendar-buttons { margin-top: 1.5rem; }
.calendar-btn { display: inline-block; padding: 0.5rem 1.5rem; border: 1px solid var(--gold-primary); color: var(--gold-primary); border-radius: 20px; font-size: 0.9rem; text-decoration: none; transition: all 0.3s ease; }
.calendar-btn:hover { background-color: var(--gold-primary); color: white; }
.rsvp-form { display: flex; flex-direction: column; gap: 1.5rem; margin-top: 3rem; text-align: left; }
.form-group input, .form-group select { width: 100%; padding: 1.2rem; background: rgba(255, 255, 255, 0.5); border: 1px solid rgba(212, 175, 55, 0.3); border-radius: 8px; font-family: var(--font-sans); font-size: 1rem; color: var(--text-dark); transition: all 0.3s ease; }
.form-group input:focus, .form-group select:focus { outline: none; border-color: var(--gold-primary); background: white; box-shadow: 0 0 10px rgba(212, 175, 55, 0.1); }
.hero { position: relative; height: 100vh; width: 100%; display: flex; align-items: center; justify-content: center; overflow: hidden; clip-path: inset(0); }
.hero-image { position: absolute; top: -20%; left: 0; width: 100%; height: 140%; object-fit: cover; z-index: -2; }
.hero-overlay { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: linear-gradient(to bottom, rgba(0,0,0,0.3) 0%, rgba(20, 25, 30, 0.7) 100%); z-index: -1; }
.hero-content { text-align: center; color: white; z-index: 1; padding: 2rem; margin-top: 55vh; }
.pre-title { font-family: var(--font-sans); font-size: 1rem; letter-spacing: 4px; text-transform: uppercase; margin-bottom: 2rem; font-weight: 300; }
.title { font-family: var(--font-serif); font-size: 6rem; font-weight: 500; margin-bottom: 1.5rem; line-height: 1.1; text-shadow: 0 10px 30px rgba(0,0,0,0.5); }
.ampersand { font-family: var(--font-serif); font-size: 5rem; font-style: italic; margin: 0 0.5rem; font-weight: 300; color: #fff; -webkit-text-fill-color: #fff; }
.subtitle { font-family: var(--font-serif); font-size: 2rem; font-style: italic; font-weight: 300; color: #E2E8F0; }
.intro-card, .details-card, .rsvp-card { max-width: 900px; width: 100%; padding: 5rem 3rem; text-align: center; position: relative; overflow: hidden; }
.intro-card::before, .details-card::before, .rsvp-card::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: url('data:image/svg+xml;utf8,<svg width="20" height="20" xmlns="http://www.w3.org/2000/svg"><circle cx="2" cy="2" r="1" fill="rgba(212,175,55,0.1)"/></svg>'); z-index: -1; opacity: 0.5; }
.intro-text { font-size: 1.2rem; color: var(--text-light); letter-spacing: 1px; }
.mt-4 { margin-top: 1.5rem; }
.intro-names { font-family: var(--font-serif); font-size: 3.5rem; margin: 1.5rem 0; letter-spacing: 2px; }
.decorative-line { width: 2px; height: 60px; background: linear-gradient(to bottom, transparent, var(--gold-primary), transparent); margin: 3rem auto; }
.intro-message { font-family: var(--font-serif); font-size: 1.5rem; font-style: italic; color: var(--text-dark); line-height: 1.8; max-width: 700px; margin: 0 auto; }
.parents-section { margin-top: 4rem; }
.with-love { font-family: var(--font-serif); font-style: italic; font-size: 1.4rem; color: var(--text-light); }
.parents-names { font-family: var(--font-sans); font-weight: 500; font-size: 1.2rem; letter-spacing: 2px; margin-top: 0.5rem; color: var(--text-dark); }
.section-title { font-family: var(--font-serif); font-size: 3.5rem; margin-bottom: 4rem; }
.info-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 4rem; }
.info-item { display: flex; flex-direction: column; align-items: center; }
.icon-wrapper { width: 60px; height: 60px; border-radius: 50%; background: rgba(212, 175, 55, 0.1); display: flex; align-items: center; justify-content: center; color: var(--gold-primary); margin-bottom: 1.5rem; transition: transform 0.3s ease; }
.info-item:hover .icon-wrapper { transform: translateY(-5px); background: var(--gold-primary); color: white; }
.info-item h3 { font-family: var(--font-serif); font-size: 2rem; color: var(--text-dark); margin-bottom: 1rem; }
.primary-detail { font-size: 1.2rem; font-weight: 500; color: var(--text-dark); margin-bottom: 0.5rem; }
.secondary-detail { color: var(--text-light); }
.footer-section { padding-bottom: 8rem; }
.footer-text { font-family: var(--font-serif); font-size: 1.6rem; font-style: italic; color: var(--text-light); margin-bottom: 3rem; text-align: center; }
.premium-btn { padding: 1.2rem 4rem; background: linear-gradient(135deg, var(--gold-primary), var(--gold-dark)); color: white; border: none; border-radius: 50px; font-family: var(--font-sans); font-size: 1rem; letter-spacing: 2px; text-transform: uppercase; cursor: pointer; transition: all 0.4s ease; position: relative; overflow: hidden; animation: pulse-glow 3s infinite; width: 100%; }
.premium-btn:hover { transform: translateY(-3px); box-shadow: 0 10px 25px rgba(212, 175, 55, 0.4); }

@media (max-width: 768px) {
  .title { font-size: 4rem; }
  .ampersand { font-size: 3rem; }
  .subtitle { font-size: 1.5rem; }
  .intro-card, .details-card, .rsvp-card { padding: 3rem 1.5rem; }
  .intro-names { font-size: 2.5rem; }
  .intro-message { font-size: 1.2rem; }
  .info-grid { grid-template-columns: 1fr; gap: 3rem; }
  .countdown-container { gap: 1rem; }
  .time-box { min-width: 60px; padding: 1rem 0.5rem; }
  .time-box .number { font-size: 1.8rem; }
}
</style>
