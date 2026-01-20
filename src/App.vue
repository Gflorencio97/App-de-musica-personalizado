<template>
  <div class="main-container">
    <div
      class="player-container"
      :class="{ playing: isPlaying }"
      @click="togglePlay"
    >
      <div class="cd-disc">
        <img :src="currentTrack.cover" alt="Album Cover" />
        <div class="center-hole"></div>
      </div>

      <div class="player-front">
        <div class="info">
          <h3>{{ currentTrack.title }}</h3>
          <p>{{ currentTrack.artist }}</p>

          <div class="controls">
            <button
              class="btn-control repeat-btn"
              :class="{ active: isRepeating }"
              @click.stop="toggleRepeat"
              title="Repetir Música"
            >
              <img src="/loop1.png" alt="Loop 1" class="icon-img" />
            </button>

            <button class="btn-control" @click.stop="prevTrack">⏮</button>
            <button class="btn-control" @click.stop="togglePlay">
              {{ isPlaying ? "⏸" : "▶" }}
            </button>
            <button class="btn-control" @click.stop="nextTrack">⏭</button>
          </div>

          <div class="progress-container" @click.stop="seek">
            <div
              class="progress-bar"
              :style="{ width: progressPercent + '%' }"
            ></div>
          </div>

          <!-- Mostrador de Tempo -->
          <div class="time-display">
            <span>{{ formatTime(currentTime) }}</span>
            <span>{{ formatTime(duration) }}</span>
          </div>

          <div class="volume-container" @click.stop>
            <span class="volume-icon">Vol</span>
            <input
              type="range"
              v-model="volume"
              @input="updateVolume"
              min="0"
              max="1"
              step="0.01"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from "vue";
import { tracks } from "./track.js";

// --- SUA PLAYLIST ---
const playlist = ref(tracks);
const currentIndex = ref(0);
const isPlaying = ref(false);
const isRepeating = ref(false); // Variável do Loop
const currentTime = ref(0);
const duration = ref(0);
const volume = ref(1);
let audio = new Audio();

// --- COMPUTADOS ---
const currentTrack = computed(() => playlist.value[currentIndex.value]);

const progressPercent = computed(() => {
  if (!duration.value) return 0;
  return (currentTime.value / duration.value) * 100;
});

// --- INICIALIZAÇÃO ---
onMounted(() => {
  loadTrack();
});

// --- FUNÇÕES PRINCIPAIS ---
const loadTrack = () => {
  audio.src = currentTrack.value.src;
  audio.load();

  // Atualiza tempo e duração
  audio.ontimeupdate = () => (currentTime.value = audio.currentTime);
  audio.onloadedmetadata = () => (duration.value = audio.duration);

  // LÓGICA DO FIM DA MÚSICA (CORRIGIDA)
  audio.onended = () => {
    if (isRepeating.value) {
      // Se o loop estiver ligado: Zera o tempo e toca de novo
      audio.currentTime = 0;
      audio.play();
    } else {
      // Se não: Vai para a próxima
      nextTrack();
    }
  };
};

const togglePlay = () => {
  if (isPlaying.value) {
    audio.pause();
  } else {
    audio.play();
  }
  isPlaying.value = !isPlaying.value;
};

// Função do botão de Repetir
const toggleRepeat = () => {
  isRepeating.value = !isRepeating.value;
};

const nextTrack = () => {
  currentIndex.value = (currentIndex.value + 1) % playlist.value.length;
  loadTrack();
  if (isPlaying.value) audio.play();
};

const prevTrack = () => {
  currentIndex.value =
    (currentIndex.value - 1 + playlist.value.length) % playlist.value.length;
  loadTrack();
  if (isPlaying.value) audio.play();
};

const seek = (e) => {
  const width = e.currentTarget.clientWidth;
  const clickX = e.offsetX;
  audio.currentTime = (clickX / width) * audio.duration;
};

const updateVolume = () => {
  audio.volume = volume.value;
};

// --- UTILITÁRIOS ---
const formatTime = (seconds) => {
  if (!seconds || isNaN(seconds)) return "00:00";
  const minutes = Math.floor(seconds / 60);
  const secs = Math.floor(seconds % 60);
  return `${minutes.toString().padStart(2, "0")}:${secs
    .toString()
    .padStart(2, "0")}`;
};

// --- ATALHOS DE TECLADO ---
const handleKeydown = (e) => {
  switch (e.code) {
    case "Space":
      e.preventDefault();
      togglePlay();
      break;
    case "ArrowRight":
      nextTrack();
      break;
    case "ArrowLeft":
      prevTrack();
      break;
    case "ArrowUp":
      e.preventDefault();
      volume.value = Math.min(1, parseFloat(volume.value) + 0.1);
      updateVolume();
      break;
    case "ArrowDown":
      e.preventDefault();
      volume.value = Math.max(0, parseFloat(volume.value) - 0.1);
      updateVolume();
      break;
  }
};

import { onUnmounted } from "vue";
onMounted(() => {
  loadTrack();
  window.addEventListener("keydown", handleKeydown);
});

onUnmounted(() => {
  window.removeEventListener("keydown", handleKeydown);
});
</script>

<style scoped>
/* COPIE SEU CSS AQUI OU MANTENHA O QUE JÁ TINHA */
.main-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background: #f8f9fa;
}

.player-container {
  position: relative;
  width: 300px;
  height: 380px;
  background: white;
  border-radius: 40px;
  box-shadow: 0 30px 60px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  cursor: pointer;
}

.cd-disc {
  position: absolute;
  top: 40px;
  left: 50px;
  width: 200px;
  height: 200px;
  border-radius: 50%;
  transition: transform 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  z-index: 1; /* Garante que o CD fique atrás da frente */
}

.playing .cd-disc {
  transform: translateY(-90px); /* O CD sobe quando toca */
  animation: spin 8s linear infinite; /* Começa a girar */
  animation-delay: 0.6s;
}

/* Animação de Giro */
@keyframes spin {
  from {
    transform: translateY(-90px) rotate(0deg);
  }
  to {
    transform: translateY(-90px) rotate(360deg);
  }
}

.cd-disc img {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
}

.center-hole {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 40px;
  height: 40px;
  background: white;
  border-radius: 50%;
}

.player-front {
  position: absolute;
  bottom: 0;
  width: 100%;
  height: 220px;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(20px);
  z-index: 10;
  border-top: 1px solid rgba(255, 255, 255, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.info h3 {
  margin: 0;
  font-size: 18px;
  color: #333;
}
.info p {
  margin: 5px 0 20px;
  font-size: 14px;
  color: #888;
}

.progress-container {
  width: 200px;
  height: 4px;
  background: #eee;
  border-radius: 2px;
  margin: 0 auto 20px;
  cursor: pointer;
}

.progress-bar {
  height: 100%;
  background: #007bff;
  border-radius: 2px;
}

.time-display {
  display: flex;
  justify-content: space-between;
  width: 200px;
  margin: -15px auto 15px; /* Ajuste para ficar logo abaixo da barra */
  font-size: 12px;
  color: #666;
}

.volume-container {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

/* --- BLOCO DE CONTROLES (Versão Imagem) --- */
.controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  margin-bottom: 15px;
  width: 100%;
}

.btn-control {
  background: transparent !important;
  border: none !important;
  cursor: pointer;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.2s ease;
  
  /* Cor dos botões de texto (setinhas e play) */
  color: #333; 
  font-size: 28px; 
}

/* Aumenta o Play para destaque */
.play-btn {
  font-size: 40px;
}

/* --- ESTILO DO BOTÃO DE REPETIR (IMAGEM) --- */

/* 1. Tamanho da imagem */
.icon-img {
  width: 22px; 
  height: 22px;
  object-fit: contain;
}

/* 2. Estado DESLIGADO (Meio transparente) */
.repeat-btn {
  opacity: 0.3; /* Fica bem clarinho quando não está usando */
  transform: scale(1);
}

/* 3. Estado LIGADO (Totalmente visível) */
/* Note: Não tem cor azul aqui, só tiramos a transparência */
.repeat-btn.active {
  opacity: 1; /* Fica 100% preto/visível */
  transform: scale(1.1); /* Aumenta um pouquinho */
}

/* Efeito ao passar o mouse */
.btn-control:hover {
  transform: scale(1.2);
}

#volume-slider,
input[type="range"] {
  width: 100px;
  cursor: pointer;
}
</style>
