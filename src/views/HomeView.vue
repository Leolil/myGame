<template>
  <div class="home">
    <div class="hero-section">
      <h1 class="hero-title">游戏中心</h1>
      <p class="hero-subtitle">选择您喜欢的游戏开始游玩</p>
    </div>
    
    <div class="games-grid">
      <div class="game-card" @click="goToGame('/tank-game')">
        <div class="game-icon tank-icon">🚗</div>
        <h3 class="game-title">坦克大战</h3>
        <p class="game-description">经典的坦克射击游戏，控制绿色坦克击败红色敌人</p>
        <div class="game-features">
          <span class="feature-tag">射击</span>
          <span class="feature-tag">策略</span>
          <span class="feature-tag">经典</span>
        </div>
        <button class="play-button">开始游戏</button>
      </div>
      
      <div class="game-card" @click="goToGame('/contra-game')">
        <div class="game-icon contra-icon">🎮</div>
        <h3 class="game-title">魂斗罗</h3>
        <p class="game-description">横版射击游戏，跳跃平台，击败敌人，体验经典动作射击</p>
        <div class="game-features">
          <span class="feature-tag">动作</span>
          <span class="feature-tag">跳跃</span>
          <span class="feature-tag">射击</span>
        </div>
        <button class="play-button">开始游戏</button>
      </div>
    </div>
    
    <div class="about-section">
      <h2>关于游戏</h2>
      <p>这些游戏使用Vue 3 Composition API开发，具有流畅的60FPS游戏体验和现代化的用户界面。</p>
    </div>
  </div>
</template>

<script>
import { useRouter } from 'vue-router'

export default {
  name: "HomeView",
  setup() {
    const router = useRouter()
    
    const goToGame = (path) => {
      router.push(path)
    }
    
    return {
      goToGame
    }
  }
};
</script>

<style scoped>
.home {
  min-height: 100vh;
  background: linear-gradient(135deg, #1e3c72, #2a5298);
  padding: 40px 20px;
  color: white;
}

.hero-section {
  text-align: center;
  margin-bottom: 60px;
}

.hero-title {
  font-size: 3.5em;
  margin-bottom: 20px;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
  background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: 1.3em;
  opacity: 0.9;
  max-width: 600px;
  margin: 0 auto;
}

.games-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
  max-width: 1200px;
  margin: 0 auto 60px;
}

.game-card {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 15px;
  padding: 30px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid transparent;
  backdrop-filter: blur(10px);
}

.game-card:hover {
  transform: translateY(-10px);
  border-color: rgba(255, 255, 255, 0.3);
  box-shadow: 0 20px 40px rgba(0,0,0,0.3);
}

.game-icon {
  font-size: 4em;
  margin-bottom: 20px;
  display: block;
}

.tank-icon {
  animation: bounce 2s infinite;
}

.contra-icon {
  animation: pulse 2s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  60% {
    transform: translateY(-5px);
  }
}

@keyframes pulse {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.1);
  }
  100% {
    transform: scale(1);
  }
}

.game-title {
  font-size: 1.8em;
  margin-bottom: 15px;
  color: #ff6b6b;
}

.game-description {
  font-size: 1.1em;
  line-height: 1.6;
  margin-bottom: 20px;
  opacity: 0.9;
}

.game-features {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 25px;
  flex-wrap: wrap;
}

.feature-tag {
  background: rgba(255, 107, 107, 0.2);
  padding: 5px 12px;
  border-radius: 20px;
  font-size: 0.9em;
  border: 1px solid rgba(255, 107, 107, 0.3);
}

.play-button {
  background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
  color: white;
  border: none;
  padding: 12px 30px;
  font-size: 1.1em;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: bold;
}

.play-button:hover {
  transform: scale(1.05);
  box-shadow: 0 10px 20px rgba(255, 107, 107, 0.3);
}

.about-section {
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.05);
  padding: 40px;
  border-radius: 15px;
  backdrop-filter: blur(10px);
}

.about-section h2 {
  font-size: 2em;
  margin-bottom: 20px;
  color: #4ecdc4;
}

.about-section p {
  font-size: 1.1em;
  line-height: 1.6;
  opacity: 0.9;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .hero-title {
    font-size: 2.5em;
  }
  
  .games-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .game-card {
    padding: 20px;
  }
  
  .game-icon {
    font-size: 3em;
  }
}
</style>
