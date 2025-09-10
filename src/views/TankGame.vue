<template>
  <div class="tank-game">
    <div class="game-header">
      <h1>坦克大战</h1>
      <div class="game-info">
        <span>分数: {{ gameState.score }}</span>
        <span>生命: {{ gameState.lives }}</span>
        <span>等级: {{ gameState.level }}</span>
      </div>
    </div>
    
    <div class="game-container">
      <canvas 
        ref="gameCanvas" 
        width="800" 
        height="600"
        @keydown="handleKeyDown"
        @keyup="handleKeyUp"
        tabindex="0"
      ></canvas>
    </div>
    
    <div class="game-controls">
      <p>控制说明：</p>
      <p>WASD - 移动坦克</p>
      <p>空格键 - 发射子弹</p>
      <p>R - 重新开始游戏</p>
    </div>
    
    <div v-if="gameState.gameOver" class="game-over">
      <h2>游戏结束</h2>
      <p>最终分数: {{ gameState.score }}</p>
      <button @click="restartGame">重新开始</button>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, onUnmounted } from 'vue'

// 响应式引用
const gameCanvas = ref(null)

// 游戏状态
const gameState = reactive({
  canvas: null,
  ctx: null,
  gameRunning: false,
  gameOver: false,
  score: 0,
  lives: 3,
  level: 1
})

// 游戏对象
const gameObjects = reactive({
  player: null,
  enemies: [],
  bullets: [],
  enemyBullets: []
})

// 输入状态
const keys = reactive({})

// 游戏循环
const gameLoop = ref(null)
const lastTime = ref(0)

// 游戏设置
const gameConfig = reactive({
  gameWidth: 800,
  gameHeight: 600,
  tankSize: 30,
  bulletSize: 4,
  enemySpawnRate: 0.02,
  enemySpeed: 1,
  playerSpeed: 2,
  bulletSpeed: 5
})

// 初始化游戏
const initGame = () => {
  gameState.canvas = gameCanvas.value
  gameState.ctx = gameState.canvas.getContext('2d')
  
  // 初始化玩家坦克
  gameObjects.player = {
    x: gameConfig.gameWidth / 2,
    y: gameConfig.gameHeight - 50,
    width: gameConfig.tankSize,
    height: gameConfig.tankSize,
    direction: 0, // 0: 上, 1: 右, 2: 下, 3: 左
    speed: gameConfig.playerSpeed,
    color: '#00ff00'
  }
  
  // 清空游戏对象
  gameObjects.enemies = []
  gameObjects.bullets = []
  gameObjects.enemyBullets = []
  
  // 重置游戏状态
  gameState.gameOver = false
  gameState.gameRunning = true
  
  // 开始游戏循环
  startGame()
}

// 开始游戏
const startGame = () => {
  gameLoop.value = requestAnimationFrame(update)
}

// 停止游戏
const stopGame = () => {
  if (gameLoop.value) {
    cancelAnimationFrame(gameLoop.value)
    gameLoop.value = null
  }
}

// 游戏更新循环
const update = (currentTime) => {
  if (!gameState.gameRunning) return
  
  const deltaTime = currentTime - lastTime.value
  lastTime.value = currentTime
  
  updatePlayer()
  updateEnemies()
  updateBullets()
  updateEnemyBullets()
  checkCollisions()
  spawnEnemies()
  render()
  
  gameLoop.value = requestAnimationFrame(update)
}

// 更新玩家
const updatePlayer = () => {
  if (!gameObjects.player) return
  
  // 处理移动
  if (keys['w'] || keys['W']) {
    gameObjects.player.y = Math.max(0, gameObjects.player.y - gameObjects.player.speed)
    gameObjects.player.direction = 0
  }
  if (keys['s'] || keys['S']) {
    gameObjects.player.y = Math.min(gameConfig.gameHeight - gameObjects.player.height, gameObjects.player.y + gameObjects.player.speed)
    gameObjects.player.direction = 2
  }
  if (keys['a'] || keys['A']) {
    gameObjects.player.x = Math.max(0, gameObjects.player.x - gameObjects.player.speed)
    gameObjects.player.direction = 3
  }
  if (keys['d'] || keys['D']) {
    gameObjects.player.x = Math.min(gameConfig.gameWidth - gameObjects.player.width, gameObjects.player.x + gameObjects.player.speed)
    gameObjects.player.direction = 1
  }
}

// 更新敌人
const updateEnemies = () => {
  gameObjects.enemies.forEach((enemy, index) => {
    // 简单的AI：随机移动
    if (Math.random() < 0.02) {
      enemy.direction = Math.floor(Math.random() * 4)
    }
    
    // 移动敌人
    switch (enemy.direction) {
      case 0: // 上
        enemy.y = Math.max(0, enemy.y - enemy.speed)
        break
      case 1: // 右
        enemy.x = Math.min(gameConfig.gameWidth - enemy.width, enemy.x + enemy.speed)
        break
      case 2: // 下
        enemy.y = Math.min(gameConfig.gameHeight - enemy.height, enemy.y + enemy.speed)
        break
      case 3: // 左
        enemy.x = Math.max(0, enemy.x - enemy.speed)
        break
    }
    
    // 敌人发射子弹
    if (Math.random() < 0.01) {
      enemyShoot(enemy)
    }
  })
}

// 更新子弹
const updateBullets = () => {
  gameObjects.bullets = gameObjects.bullets.filter(bullet => {
    bullet.x += bullet.vx
    bullet.y += bullet.vy
    
    // 移除超出边界的子弹
    return bullet.x >= 0 && bullet.x <= gameConfig.gameWidth && 
           bullet.y >= 0 && bullet.y <= gameConfig.gameHeight
  })
}

// 更新敌人子弹
const updateEnemyBullets = () => {
  gameObjects.enemyBullets = gameObjects.enemyBullets.filter(bullet => {
    bullet.x += bullet.vx
    bullet.y += bullet.vy
    
    // 移除超出边界的子弹
    return bullet.x >= 0 && bullet.x <= gameConfig.gameWidth && 
           bullet.y >= 0 && bullet.y <= gameConfig.gameHeight
  })
}

// 碰撞检测
const checkCollisions = () => {
  // 玩家子弹击中敌人
  gameObjects.bullets.forEach((bullet, bulletIndex) => {
    gameObjects.enemies.forEach((enemy, enemyIndex) => {
      if (isColliding(bullet, enemy)) {
        gameObjects.bullets.splice(bulletIndex, 1)
        gameObjects.enemies.splice(enemyIndex, 1)
        gameState.score += 10
      }
    })
  })
  
  // 敌人子弹击中玩家
  gameObjects.enemyBullets.forEach((bullet, bulletIndex) => {
    if (gameObjects.player && isColliding(bullet, gameObjects.player)) {
      gameObjects.enemyBullets.splice(bulletIndex, 1)
      gameState.lives--
      if (gameState.lives <= 0) {
        endGame()
      }
    }
  })
  
  // 敌人撞击玩家
  gameObjects.enemies.forEach((enemy, enemyIndex) => {
    if (gameObjects.player && isColliding(enemy, gameObjects.player)) {
      gameObjects.enemies.splice(enemyIndex, 1)
      gameState.lives--
      if (gameState.lives <= 0) {
        endGame()
      }
    }
  })
}

// 生成敌人
const spawnEnemies = () => {
  if (Math.random() < gameConfig.enemySpawnRate) {
    const enemy = {
      x: Math.random() * (gameConfig.gameWidth - gameConfig.tankSize),
      y: 0,
      width: gameConfig.tankSize,
      height: gameConfig.tankSize,
      direction: Math.floor(Math.random() * 4),
      speed: gameConfig.enemySpeed,
      color: '#ff0000'
    }
    gameObjects.enemies.push(enemy)
  }
}

// 玩家射击
const playerShoot = () => {
  if (!gameObjects.player) return
  
  const bullet = {
    x: gameObjects.player.x + gameObjects.player.width / 2,
    y: gameObjects.player.y + gameObjects.player.height / 2,
    width: gameConfig.bulletSize,
    height: gameConfig.bulletSize,
    vx: 0,
    vy: 0,
    color: '#ffff00'
  }
  
  // 根据坦克方向设置子弹速度
  switch (gameObjects.player.direction) {
    case 0: // 上
      bullet.vy = -gameConfig.bulletSpeed
      break
    case 1: // 右
      bullet.vx = gameConfig.bulletSpeed
      break
    case 2: // 下
      bullet.vy = gameConfig.bulletSpeed
      break
    case 3: // 左
      bullet.vx = -gameConfig.bulletSpeed
      break
  }
  
  gameObjects.bullets.push(bullet)
}

// 敌人射击
const enemyShoot = (enemy) => {
  const bullet = {
    x: enemy.x + enemy.width / 2,
    y: enemy.y + enemy.height / 2,
    width: gameConfig.bulletSize,
    height: gameConfig.bulletSize,
    vx: 0,
    vy: 0,
    color: '#ff8800'
  }
  
  // 根据敌人方向设置子弹速度
  switch (enemy.direction) {
    case 0: // 上
      bullet.vy = -gameConfig.bulletSpeed
      break
    case 1: // 右
      bullet.vx = gameConfig.bulletSpeed
      break
    case 2: // 下
      bullet.vy = gameConfig.bulletSpeed
      break
    case 3: // 左
      bullet.vx = -gameConfig.bulletSpeed
      break
  }
  
  gameObjects.enemyBullets.push(bullet)
}

// 碰撞检测函数
const isColliding = (obj1, obj2) => {
  return obj1.x < obj2.x + obj2.width &&
         obj1.x + obj1.width > obj2.x &&
         obj1.y < obj2.y + obj2.height &&
         obj1.y + obj1.height > obj2.y
}

// 渲染函数
const render = () => {
  // 清空画布
  gameState.ctx.fillStyle = '#000000'
  gameState.ctx.fillRect(0, 0, gameConfig.gameWidth, gameConfig.gameHeight)
  
  // 绘制玩家坦克
  if (gameObjects.player) {
    drawTank(gameObjects.player)
  }
  
  // 绘制敌人坦克
  gameObjects.enemies.forEach(enemy => {
    drawTank(enemy)
  })
  
  // 绘制子弹
  gameObjects.bullets.forEach(bullet => {
    drawBullet(bullet)
  })
  
  // 绘制敌人子弹
  gameObjects.enemyBullets.forEach(bullet => {
    drawBullet(bullet)
  })
}

// 绘制坦克
const drawTank = (tank) => {
  gameState.ctx.fillStyle = tank.color
  gameState.ctx.fillRect(tank.x, tank.y, tank.width, tank.height)
  
  // 绘制坦克炮管
  gameState.ctx.fillStyle = '#333333'
  const centerX = tank.x + tank.width / 2
  const centerY = tank.y + tank.height / 2
  
  switch (tank.direction) {
    case 0: // 上
      gameState.ctx.fillRect(centerX - 2, tank.y - 10, 4, 10)
      break
    case 1: // 右
      gameState.ctx.fillRect(tank.x + tank.width, centerY - 2, 10, 4)
      break
    case 2: // 下
      gameState.ctx.fillRect(centerX - 2, tank.y + tank.height, 4, 10)
      break
    case 3: // 左
      gameState.ctx.fillRect(tank.x - 10, centerY - 2, 10, 4)
      break
  }
}

// 绘制子弹
const drawBullet = (bullet) => {
  gameState.ctx.fillStyle = bullet.color
  gameState.ctx.fillRect(bullet.x, bullet.y, bullet.width, bullet.height)
}

// 键盘事件处理
const handleKeyDown = (event) => {
  keys[event.key] = true
  
  if (event.key === ' ') {
    event.preventDefault()
    playerShoot()
  }
  
  if (event.key === 'r' || event.key === 'R') {
    restartGame()
  }
}

const handleKeyUp = (event) => {
  keys[event.key] = false
}

// 结束游戏
const endGame = () => {
  gameState.gameRunning = false
  gameState.gameOver = true
  stopGame()
}

// 重新开始游戏
const restartGame = () => {
  gameState.score = 0
  gameState.lives = 3
  gameState.level = 1
  initGame()
}

// 生命周期钩子
onMounted(() => {
  initGame()
})

onUnmounted(() => {
  stopGame()
})
</script>

<style scoped>
.tank-game {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  background: linear-gradient(135deg, #1e3c72, #2a5298);
  min-height: 100vh;
  color: white;
}

.game-header {
  text-align: center;
  margin-bottom: 20px;
}

.game-header h1 {
  font-size: 2.5em;
  margin: 0 0 10px 0;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
}

.game-info {
  display: flex;
  gap: 30px;
  justify-content: center;
  font-size: 1.2em;
  font-weight: bold;
}

.game-container {
  border: 3px solid #fff;
  border-radius: 10px;
  box-shadow: 0 0 20px rgba(255,255,255,0.3);
  margin-bottom: 20px;
}

.game-container canvas {
  display: block;
  background: #000;
  border-radius: 7px;
}

.game-controls {
  text-align: center;
  margin-bottom: 20px;
}

.game-controls p {
  margin: 5px 0;
  font-size: 1.1em;
}

.game-over {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: rgba(0, 0, 0, 0.9);
  padding: 40px;
  border-radius: 15px;
  text-align: center;
  border: 2px solid #fff;
  box-shadow: 0 0 30px rgba(255,255,255,0.3);
}

.game-over h2 {
  color: #ff4444;
  margin-bottom: 20px;
  font-size: 2em;
}

.game-over button {
  background: #4CAF50;
  color: white;
  border: none;
  padding: 15px 30px;
  font-size: 1.2em;
  border-radius: 8px;
  cursor: pointer;
  margin-top: 20px;
  transition: background 0.3s;
}

.game-over button:hover {
  background: #45a049;
}

canvas:focus {
  outline: none;
}
</style>
