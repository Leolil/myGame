<template>
  <div class="contra-game">
    <div class="game-header">
      <div class="game-info">
        <span>分数: {{ gameState.score }}</span>
        <span>生命: {{ gameState.lives }}</span>
        <span>关卡: {{ gameState.level }}</span>
        <span>弹药: {{ gameState.ammo }}</span>
      </div>
    </div>
    
    <div class="game-container">
      <canvas 
        ref="gameCanvas" 
        width="1000" 
        height="600"
        @keydown="handleKeyDown"
        @keyup="handleKeyUp"
        tabindex="0"
      ></canvas>
      
      <!-- 游戏设置弹框 -->
      <div v-if="showSettings" class="game-settings">
        <div class="settings-modal">
          <h2>游戏设置</h2>
          
          <div class="setting-group">
            <label>游戏难度：</label>
            <select v-model="gameSettings.difficulty">
              <option value="easy">简单</option>
              <option value="normal">普通</option>
              <option value="hard">困难</option>
            </select>
          </div>
          
          <div class="setting-group">
            <label>主角生命值：</label>
            <select v-model="gameSettings.lives">
              <option value="50">50</option>
              <option value="100">100</option>
              <option value="200">200</option>
            </select>
          </div>
          
          <div class="setting-group">
            <label>弹药类型：</label>
            <select v-model="gameSettings.ammoType">
              <option value="infinite">无限弹药</option>
              <option value="limited">有限弹药</option>
            </select>
          </div>
          
          <div class="setting-group">
            <label>怪物数量：</label>
            <select v-model="gameSettings.enemyCount">
              <option value="low">少量</option>
              <option value="normal">正常</option>
              <option value="high">大量</option>
            </select>
          </div>
          
          <div class="settings-buttons">
            <button @click="startGameWithSettings" class="start-button">开始游戏</button>
          </div>
        </div>
      </div>
    </div>
    
    <div class="game-controls">
      <p>控制说明：</p>
      <p>方向键 - 左右移动/下键蹲下/上键调整射击方向</p>
      <p>C 键 - 射击</p>
      <p>X/空格 键 - 跳跃</p>
      <p>R - 重新开始游戏</p>
    </div>
    
    <div v-if="gameState.gameOver" class="game-over">
      <h2>游戏结束</h2>
      <p>最终分数: {{ gameState.score }}</p>
      <button @click="restartGame">重新开始</button>
    </div>
    
    <div v-if="gameState.paused" class="game-paused">
      <h2>游戏暂停</h2>
      <p>按P键继续游戏</p>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, onUnmounted } from 'vue'

// 响应式引用
const gameCanvas = ref(null)
const showSettings = ref(true) // 显示设置弹框

// 游戏设置
const gameSettings = reactive({
  difficulty: 'normal',
  lives: 100,
  ammoType: 'infinite',
  enemyCount: 'normal'
})

// 游戏状态
const gameState = reactive({
  canvas: null,
  ctx: null,
  gameRunning: false,
  gameOver: false,
  paused: false,
  score: 0,
  lives: 100,
  level: 1,
  ammo: Infinity,
  weaponType: 'normal', // normal, rapid, spread, laser
  weaponLevel: 1,
  laserEnergy: 100, // 激光能量
  // 无限地图状态
  distance: 0, // 玩家前进距离
  currentBoss: null, // 当前BOSS
  generatedChunks: new Set(), // 已生成的地图块
  enemyCount: 0, // 当前敌人数量
  lastBossSpawnAt: 0 // 上一次BOSS生成时间戳
})

// 游戏对象
const gameObjects = reactive({
  player: null,
  enemies: [],
  bullets: [],
  enemyBullets: [],
  platforms: [],
  particles: [],
  supplyBoxes: [], // 补给箱
  bosses: [], // BOSS
  bossBullets: [], // BOSS子弹
  laserBeam: null // 激光射线
})

// 输入状态
const keys = reactive({})

// 游戏循环
const gameLoop = ref(null)
const lastTime = ref(0)

// 游戏设置
const gameConfig = reactive({
  gameWidth: 1000,
  gameHeight: 600,
  gravity: 0.8,
  playerSpeed: 2.5,
  jumpPower: -15,
  bulletSpeed: 8,
  enemySpeed: 1.5,
  camera: { x: 0, y: 0 },
  supplyBoxSpawnRate: 0.001, // 补给箱生成率
  supplyBoxFallSpeed: 2,
  // 无限地图设置
  infiniteMap: true,
  chunkSize: 1000, // 每个地图块的大小
  maxEnemiesPerChunk: 3, // 每个地图块最大敌人数量
  enemySpawnRate: 0.003 // 敌人生成率
})

// 武器配置
const weaponConfig = reactive({
  normal: {
    name: '普通',
    color: '#ffff00',
    speed: 8,
    damage: 1,
    ammoCost: 1,
    cooldown: 0
  },
  rapid: {
    name: '连发',
    color: '#00ff00',
    speed: 10,
    damage: 1,
    ammoCost: 1,
    cooldown: 0
  },
  spread: {
    name: '散弹',
    color: '#ff8800',
    speed: 6,
    damage: 1,
    ammoCost: 3,
    cooldown: 0
  },
  laser: {
    name: '激光',
    color: '#ff00ff',
    damage: 3,
    energyCost: 1, // 每帧消耗的能量
    maxEnergy: 100, // 最大能量
    beamWidth: 8 // 射线宽度
  }
})

// BOSS配置
const bossConfig = reactive({
  types: {
    tank: {
      name: '坦克BOSS',
      width: 80,
      height: 60,
      health: 50,
      speed: 1,
      color: '#8B0000',
      shootRate: 0.02,
      bulletSpeed: 6,
      bulletColor: '#ff0000'
    },
    helicopter: {
      name: '直升机BOSS',
      width: 60,
      height: 40,
      health: 40,
      speed: 2,
      color: '#2F4F4F',
      shootRate: 0.03,
      bulletSpeed: 8,
      bulletColor: '#00ff00',
      canFly: true
    },
    mech: {
      name: '机甲BOSS',
      width: 100,
      height: 80,
      health: 80,
      speed: 0.5,
      color: '#4B0082',
      shootRate: 0.015,
      bulletSpeed: 10,
      bulletColor: '#ff00ff'
    }
  }
})

// 根据设置启动游戏
const startGameWithSettings = () => {
  showSettings.value = false
  initGame()
}

// 应用游戏设置
const applyGameSettings = () => {
  // 设置生命值
  gameState.lives = parseInt(gameSettings.lives)
  
  // 设置弹药类型
  if (gameSettings.ammoType === 'infinite') {
    gameState.ammo = Infinity
  } else {
    gameState.ammo = 100 // 有限弹药
  }
  
  // 设置难度相关参数
  switch (gameSettings.difficulty) {
    case 'easy':
      gameConfig.enemySpeed = 1.0
      gameConfig.enemySpawnRate = 0.001
      break
    case 'normal':
      gameConfig.enemySpeed = 1.5
      gameConfig.enemySpawnRate = 0.003
      break
    case 'hard':
      gameConfig.enemySpeed = 2.0
      gameConfig.enemySpawnRate = 0.005
      break
  }
  
  // 设置怪物数量
  switch (gameSettings.enemyCount) {
    case 'low':
      gameConfig.maxEnemiesPerChunk = 2
      break
    case 'normal':
      gameConfig.maxEnemiesPerChunk = 3
      break
    case 'high':
      gameConfig.maxEnemiesPerChunk = 5
      break
  }
}

// 初始化游戏
const initGame = () => {
  gameState.canvas = gameCanvas.value
  gameState.ctx = gameState.canvas.getContext('2d')
  
  // 根据设置初始化玩家
  gameObjects.player = {
    x: 100,
    y: 400,
    width: 32,
    height: 48,
    vx: 0,
    vy: 0,
    onGround: false,
    facing: 1, // 1: 右, -1: 左
    shooting: false,
    crouching: false,
    invulnerable: false,
    invulnerableTime: 0,
    color: '#00ff00',
    animationFrame: 0, // 动画帧
    isMoving: false // 是否在移动
  }
  
  // 应用游戏设置
  applyGameSettings()
  
  // 初始化平台
  initPlatforms()
  
  // 清空游戏对象
  gameObjects.enemies = []
  gameObjects.bullets = []
  gameObjects.enemyBullets = []
  gameObjects.particles = []
  gameObjects.supplyBoxes = []
  gameObjects.bosses = []
  gameObjects.bossBullets = []
  gameObjects.laserBeam = null
  
  // 重置游戏状态
  gameState.gameOver = false
  gameState.paused = false
  gameState.gameRunning = true
  gameState.distance = 0
  gameState.currentBoss = null
  gameState.generatedChunks.clear()
  gameState.enemyCount = 0
  gameState.lastBossSpawnAt = 0
  
  // 开始游戏循环
  startGame()
}

// 初始化平台
const initPlatforms = () => {
  gameObjects.platforms = [
    // 地面平台
    { x: 0, y: 550, width: 200, height: 50, type: 'ground' },
    { x: 250, y: 500, width: 150, height: 50, type: 'platform' },
    { x: 450, y: 450, width: 150, height: 50, type: 'platform' },
    { x: 650, y: 400, width: 150, height: 50, type: 'platform' },
    { x: 850, y: 350, width: 150, height: 50, type: 'platform' },
    { x: 1200, y: 550, width: 200, height: 50, type: 'ground' },
    { x: 1500, y: 500, width: 150, height: 50, type: 'platform' },
    { x: 1800, y: 450, width: 150, height: 50, type: 'platform' },
    { x: 2100, y: 400, width: 150, height: 50, type: 'platform' },
    { x: 2400, y: 550, width: 200, height: 50, type: 'ground' }
  ]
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
  if (!gameState.gameRunning || gameState.paused) {
    gameLoop.value = requestAnimationFrame(update)
    return
  }
  
  const deltaTime = currentTime - lastTime.value
  lastTime.value = currentTime
  
  updatePlayer()
  updateEnemies()
  updateBullets()
  updateEnemyBullets()
  updateBosses()
  updateBossBullets()
  updateBossLaser()
  updateParticles()
  updateSupplyBoxes()
  updateLaserBeam()
  checkCollisions()
  spawnEnemies()
  spawnSupplyBoxes()
  checkBossSpawnByTimer(currentTime)
  generateMapChunks()
  updateCamera()
  render()
  
  gameLoop.value = requestAnimationFrame(update)
}

// 更新玩家
const updatePlayer = () => {
  if (!gameObjects.player) return
  
  const player = gameObjects.player
  
  // 处理水平移动（方向键）
  if (keys['ArrowLeft']) {
    player.vx = -gameConfig.playerSpeed
    player.facing = -1
    player.isMoving = true
  } else if (keys['ArrowRight']) {
    player.vx = gameConfig.playerSpeed
    player.facing = 1
    player.isMoving = true
  } else {
    player.vx = 0
    player.isMoving = false
  }
  
  // 处理跳跃
  if (keys['x'] || keys['X'] || keys[' '] || keys['Space']) {
    if (player.onGround) {
      player.vy = gameConfig.jumpPower
      player.onGround = false
    }
  }
  
  // 处理蹲下（方向下键）
  player.crouching = !!keys['ArrowDown']
  
  // 应用重力
  if (!player.onGround) {
    player.vy += gameConfig.gravity
  }
  
  // 更新位置
  const oldX = player.x
  player.x += player.vx
  player.y += player.vy
  
  // 更新距离（只计算向右移动）
  if (player.x > oldX) {
    gameState.distance += player.x - oldX
  }
  
  // 边界检查 - 只限制左边界
  if (player.x < 0) player.x = 0
  
  // 检查平台碰撞
  checkPlatformCollision(player)
  
  // 更新无敌时间
  if (player.invulnerable) {
    player.invulnerableTime--
    if (player.invulnerableTime <= 0) {
      player.invulnerable = false
    }
  }
  
  // 更新动画帧
  if (player.isMoving && player.onGround) {
    player.animationFrame++
    if (player.animationFrame >= 8) { // 8帧循环
      player.animationFrame = 0
    }
  } else {
    player.animationFrame = 0
  }
}

// 检查平台碰撞
const checkPlatformCollision = (player) => {
  player.onGround = false
  
  gameObjects.platforms.forEach(platform => {
    if (player.x < platform.x + platform.width &&
        player.x + player.width > platform.x &&
        player.y < platform.y + platform.height &&
        player.y + player.height > platform.y) {
      
      // 从上方落下
      if (player.vy > 0 && player.y < platform.y) {
        player.y = platform.y - player.height
        player.vy = 0
        player.onGround = true
      }
      // 从下方碰撞
      else if (player.vy < 0 && player.y > platform.y) {
        player.y = platform.y + platform.height
        player.vy = 0
      }
      // 从左侧碰撞
      else if (player.vx > 0 && player.x < platform.x) {
        player.x = platform.x - player.width
      }
      // 从右侧碰撞
      else if (player.vx < 0 && player.x > platform.x) {
        player.x = platform.x + platform.width
      }
    }
  })
  
  // 检查地面
  if (player.y >= gameConfig.gameHeight - player.height) {
    player.y = gameConfig.gameHeight - player.height
    player.vy = 0
    player.onGround = true
  }
}

// 更新敌人
const updateEnemies = () => {
  gameObjects.enemies.forEach((enemy, index) => {
    // 简单AI：向玩家移动
    if (enemy.x < gameObjects.player.x) {
      enemy.vx = gameConfig.enemySpeed
      enemy.facing = 1
    } else {
      enemy.vx = -gameConfig.enemySpeed
      enemy.facing = -1
    }
    
    // 应用重力
    enemy.vy += gameConfig.gravity
    
    // 更新位置
    enemy.x += enemy.vx
    enemy.y += enemy.vy
    
    // 检查平台碰撞
    checkPlatformCollision(enemy)
    
    // 敌人射击
    if (Math.random() < 0.01) {
      enemyShoot(enemy)
    }
    
    // 移除超出屏幕的敌人
    if (enemy.x < gameConfig.camera.x - 100 || enemy.x > gameConfig.camera.x + gameConfig.gameWidth + 100) {
      gameObjects.enemies.splice(index, 1)
    }
  })
}

// 更新子弹
const updateBullets = () => {
  gameObjects.bullets = gameObjects.bullets.filter(bullet => {
    bullet.x += bullet.vx
    bullet.y += bullet.vy
    
    // 移除超出边界的子弹
    return bullet.x >= gameConfig.camera.x - 50 && 
           bullet.x <= gameConfig.camera.x + gameConfig.gameWidth + 50 &&
           bullet.y >= -50 && bullet.y <= gameConfig.gameHeight + 50
  })
}

// 更新敌人子弹
const updateEnemyBullets = () => {
  gameObjects.enemyBullets = gameObjects.enemyBullets.filter(bullet => {
    bullet.x += bullet.vx
    bullet.y += bullet.vy
    
    // 移除超出边界的子弹
    return bullet.x >= gameConfig.camera.x - 50 && 
           bullet.x <= gameConfig.camera.x + gameConfig.gameWidth + 50 &&
           bullet.y >= -50 && bullet.y <= gameConfig.gameHeight + 50
  })
}

// 更新粒子效果
const updateParticles = () => {
  gameObjects.particles = gameObjects.particles.filter(particle => {
    particle.x += particle.vx
    particle.y += particle.vy
    particle.life--
    particle.alpha = particle.life / particle.maxLife
    
    return particle.life > 0
  })
}

// 更新补给箱
const updateSupplyBoxes = () => {
  gameObjects.supplyBoxes = gameObjects.supplyBoxes.filter(box => {
    box.y += gameConfig.supplyBoxFallSpeed
    box.rotation += 0.1
    
    // 移除超出屏幕的补给箱
    return box.y < gameConfig.gameHeight + 50
  })
}

// 更新激光射线
const updateLaserBeam = () => {
  const weapon = weaponConfig.laser
  
  // 激光能量自动恢复（当没有使用激光时）
  if (!keys['c'] && !keys['C'] && gameState.weaponType === 'laser') {
    gameState.laserEnergy += weapon.energyCost * 2 // 恢复速度比消耗快
    gameState.laserEnergy = Math.min(weapon.maxEnergy, gameState.laserEnergy)
  }
  
  if (!gameObjects.laserBeam) return
  
  const beam = gameObjects.laserBeam
  
  // 如果激光能量耗尽或没有按住射击键，停止激光
  if (gameState.laserEnergy <= 0 || !keys['c'] && !keys['C']) {
    beam.active = false
    gameObjects.laserBeam = null
    return
  }
  
  // 计算激光射线的终点
  let endX = beam.startX
  let endY = beam.startY
  
  switch (beam.direction) {
    case 'right':
      endX = beam.startX + gameConfig.gameWidth * 2 // 延伸到屏幕外
      break
    case 'left':
      endX = beam.startX - gameConfig.gameWidth * 2
      break
    case 'up':
      endY = beam.startY - gameConfig.gameHeight * 2
      break
  }
  
  beam.endX = endX
  beam.endY = endY
  
  // 检查激光与敌人的碰撞
  checkLaserCollisions(beam)
  
  // 消耗能量
  gameState.laserEnergy -= weapon.energyCost
  gameState.laserEnergy = Math.max(0, gameState.laserEnergy)
}

// 生成补给箱
const spawnSupplyBoxes = () => {
  if (Math.random() < gameConfig.supplyBoxSpawnRate) {
    const boxTypes = ['ammo', 'weapon']
    const boxType = boxTypes[Math.floor(Math.random() * boxTypes.length)]
    
    const supplyBox = {
      x: Math.random() * (gameConfig.gameWidth - 30) + gameConfig.camera.x,
      y: -30,
      width: 30,
      height: 30,
      type: boxType,
      rotation: 0,
      color: boxType === 'ammo' ? '#00ff00' : '#ff8800'
    }
    
    gameObjects.supplyBoxes.push(supplyBox)
  }
}

// 创建收集特效
const createCollectionEffect = (x, y, text, color) => {
  gameObjects.particles.push({
    x: x,
    y: y,
    vx: 0,
    vy: -2,
    life: 60,
    maxLife: 60,
    alpha: 1,
    color: color,
    text: text,
    isText: true
  })
}

// 创建收集粒子
const createCollectionParticles = (x, y, color) => {
  for (let i = 0; i < 8; i++) {
    gameObjects.particles.push({
      x: x + 15,
      y: y + 15,
      vx: (Math.random() - 0.5) * 6,
      vy: (Math.random() - 0.5) * 6,
      life: 30,
      maxLife: 30,
      alpha: 1,
      color: color
    })
  }
}

// 收集补给箱
const collectSupplyBox = (box) => {
  if (box.type === 'ammo') {
    // 弹药无限时改为加分或提示
    if (gameState.ammo === Infinity) {
      gameState.score += 50
      createCollectionEffect(box.x, box.y, '+50 分', '#00ff00')
    } else {
      gameState.ammo = Math.min(gameState.ammo + 20, 100)
      createCollectionEffect(box.x, box.y, '+20 弹药', '#00ff00')
    }
  } else if (box.type === 'weapon') {
    const weaponTypes = ['rapid', 'spread', 'laser']
    const newWeapon = weaponTypes[Math.floor(Math.random() * weaponTypes.length)]
    gameState.weaponType = newWeapon
    gameState.weaponLevel = Math.min(gameState.weaponLevel + 1, 3)
    createCollectionEffect(box.x, box.y, `获得 ${weaponConfig[newWeapon].name}`, '#ff8800')
  }
  
  // 创建收集特效
  createCollectionParticles(box.x, box.y, box.color)
}

// 碰撞检测
const checkCollisions = () => {
  // 玩家子弹击中敌人
  gameObjects.bullets.forEach((bullet, bulletIndex) => {
    gameObjects.enemies.forEach((enemy, enemyIndex) => {
      if (isColliding(bullet, enemy)) {
        gameObjects.bullets.splice(bulletIndex, 1)
        gameObjects.enemies.splice(enemyIndex, 1)
        gameState.score += 100
        createExplosion(enemy.x, enemy.y)
      }
    })
  })
  
  // 敌人子弹击中玩家
  gameObjects.enemyBullets.forEach((bullet, bulletIndex) => {
    if (gameObjects.player && !gameObjects.player.invulnerable && isColliding(bullet, gameObjects.player)) {
      gameObjects.enemyBullets.splice(bulletIndex, 1)
      gameObjects.player.invulnerable = true
      gameObjects.player.invulnerableTime = 60
      gameState.lives--
      if (gameState.lives <= 0) {
        endGame()
      }
    }
  })
  
  // 敌人撞击玩家
  gameObjects.enemies.forEach((enemy, enemyIndex) => {
    if (gameObjects.player && !gameObjects.player.invulnerable && isColliding(enemy, gameObjects.player)) {
      gameObjects.enemies.splice(enemyIndex, 1)
      gameObjects.player.invulnerable = true
      gameObjects.player.invulnerableTime = 60
      gameState.lives--
      if (gameState.lives <= 0) {
        endGame()
      }
    }
  })
  
  // 玩家收集补给箱
  gameObjects.supplyBoxes.forEach((box, boxIndex) => {
    if (gameObjects.player && isColliding(box, gameObjects.player)) {
      gameObjects.supplyBoxes.splice(boxIndex, 1)
      collectSupplyBox(box)
    }
  })
  
  // 玩家子弹击中BOSS
  gameObjects.bullets.forEach((bullet, bulletIndex) => {
    gameObjects.bosses.forEach((boss, bossIndex) => {
      if (isColliding(bullet, boss)) {
        gameObjects.bullets.splice(bulletIndex, 1)
        boss.health -= bullet.damage || 1
        
        // 创建击中特效
        createHitEffect(bullet.x, bullet.y)
        
        if (boss.health <= 0) {
          // BOSS被击败
          gameObjects.bosses.splice(bossIndex, 1)
          gameState.score += 1000
          gameState.currentBoss = null
          
          // 创建BOSS死亡特效
          createBossDeathEffect(boss.x, boss.y)
        }
      }
    })
  })
  
  // BOSS子弹击中玩家
  gameObjects.bossBullets.forEach((bullet, bulletIndex) => {
    if (gameObjects.player && !gameObjects.player.invulnerable && isColliding(bullet, gameObjects.player)) {
      gameObjects.bossBullets.splice(bulletIndex, 1)
      gameObjects.player.invulnerable = true
      gameObjects.player.invulnerableTime = 60
      gameState.lives--
      if (gameState.lives <= 0) {
        endGame()
      }
    }
  })
  
  // BOSS撞击玩家
  gameObjects.bosses.forEach((boss, bossIndex) => {
    if (gameObjects.player && !gameObjects.player.invulnerable && isColliding(boss, gameObjects.player)) {
      gameObjects.player.invulnerable = true
      gameObjects.player.invulnerableTime = 60
      gameState.lives--
      if (gameState.lives <= 0) {
        endGame()
      }
    }
  })
}

// 生成敌人
const spawnEnemies = () => {
  // 根据距离计算敌人生成率（距离越远，敌人越多）
  const difficultyMultiplier = 1 + Math.floor(gameState.distance / 1000) * 0.5
  const spawnRate = gameConfig.enemySpawnRate * difficultyMultiplier
  
  if (Math.random() < spawnRate && gameObjects.enemies.length < gameConfig.maxEnemiesPerChunk * 2) {
    const spawnX = gameConfig.camera.x + gameConfig.gameWidth + 50
    
    const enemy = {
      x: spawnX,
      y: 400,
      width: 24,
      height: 36,
      vx: 0,
      vy: 0,
      onGround: false,
      facing: -1,
      color: '#ff0000',
      health: 1 + Math.floor(gameState.distance / 2000) // 敌人血量随距离增加
    }
    gameObjects.enemies.push(enemy)
    gameState.enemyCount++
  }
}

// BOSS生成：只有当前boss死亡后才生成新boss
const checkBossSpawnByTimer = (currentTime) => {
  // 如果已经有boss存在，不生成新boss
  if (gameObjects.bosses.length > 0) return
  
  // 初始化时间戳
  if (gameState.lastBossSpawnAt === 0) {
    gameState.lastBossSpawnAt = currentTime
    return
  }
  
  const elapsed = currentTime - gameState.lastBossSpawnAt
  if (elapsed < 2000) return
  
  spawnBoss()
  gameState.lastBossSpawnAt = currentTime
}

const spawnBoss = () => {
  const bossTypes = Object.keys(bossConfig.types)
  const bossType = bossTypes[Math.floor(Math.random() * bossTypes.length)]
  const bossTemplate = bossConfig.types[bossType]
  
  // 动物形象、按玩家5倍大小（20倍太大了）
  const playerW = gameObjects.player ? gameObjects.player.width : 32
  const playerH = gameObjects.player ? gameObjects.player.height : 48
  const scale = 5
  const bossWidth = playerW * scale
  const bossHeight = playerH * scale
  
  const boss = {
    x: gameConfig.camera.x + gameConfig.gameWidth - bossWidth - 50,
    y: 550 - bossHeight, // 让boss站在地面上（地面Y=550，boss底部贴地）
    width: bossWidth,
    height: bossHeight,
    vx: 0,
    vy: 0,
    onGround: false,
    facing: -1,
    color: bossTemplate.color,
    health: (bossTemplate.health + Math.floor(gameState.distance / 5000) * 10) * 5,
    maxHealth: (bossTemplate.health + Math.floor(gameState.distance / 5000) * 10) * 5,
    type: bossType,
    shootRate: bossTemplate.shootRate,
    bulletSpeed: bossTemplate.bulletSpeed,
    bulletColor: bossTemplate.bulletColor,
    canFly: false, // boss只能在地面移动
    lastShot: 0,
    // 新增boss状态
    form: 'mech', // 'mech' 或 'human'
    actionCooldown: 0, // 动作冷却时间
    isPouncing: false, // 是否正在扑向玩家
    pounceTarget: null, // 扑击目标位置
    laserCooldown: 0, // 激光冷却时间
    transformCooldown: 0, // 变身冷却时间
    transformDuration: 0, // 变身持续时间
    transformMessage: '', // 变身提示消息
    messageTimer: 0 // 消息显示时间
  }
  
  gameObjects.bosses.push(boss)
  createBossSpawnEffect(boss.x, boss.y)
}

// 生成地图块
const generateMapChunks = () => {
  if (!gameConfig.infiniteMap) return
  
  const currentChunk = Math.floor(gameState.distance / gameConfig.chunkSize)
  
  // 生成当前块和前后各一块
  for (let i = currentChunk - 1; i <= currentChunk + 1; i++) {
    if (!gameState.generatedChunks.has(i)) {
      generateChunk(i)
      gameState.generatedChunks.add(i)
    }
  }
}

// 生成单个地图块
const generateChunk = (chunkIndex) => {
  const chunkStartX = chunkIndex * gameConfig.chunkSize
  const chunkEndX = (chunkIndex + 1) * gameConfig.chunkSize
  
  // 生成平台
  for (let x = chunkStartX; x < chunkEndX; x += 200) {
    if (Math.random() < 0.3) {
      const platform = {
        x: x + Math.random() * 100,
        y: 450 + Math.random() * 100,
        width: 150,
        height: 50,
        type: 'platform'
      }
      gameObjects.platforms.push(platform)
    }
  }
  
  // 确保有地面
  if (chunkIndex >= 0) {
    const ground = {
      x: chunkStartX,
      y: 550,
      width: gameConfig.chunkSize,
      height: 50,
      type: 'ground'
    }
    gameObjects.platforms.push(ground)
  }
}

// 更新BOSS
const updateBosses = () => {
  gameObjects.bosses.forEach((boss, index) => {
    // 更新冷却时间
    if (boss.actionCooldown > 0) boss.actionCooldown--
    if (boss.laserCooldown > 0) boss.laserCooldown--
    if (boss.transformCooldown > 0) boss.transformCooldown--
    if (boss.transformDuration > 0) boss.transformDuration--
    if (boss.messageTimer > 0) boss.messageTimer--
    
    // BOSS AI - 智能行为
    if (gameObjects.player) {
      const distanceToPlayer = Math.abs(boss.x - gameObjects.player.x)
      const heightDifference = Math.abs(boss.y - gameObjects.player.y)
      
      // 扑击逻辑
      if (boss.isPouncing) {
        updateBossPounce(boss)
      } else {
        // 普通移动逻辑
        if (distanceToPlayer > 150) {
          if (boss.x > gameObjects.player.x) {
            boss.vx = -1
            boss.facing = -1
          } else {
            boss.vx = 1
            boss.facing = 1
          }
        } else {
          boss.vx = 0
        }
        
        // 检查变身持续时间，自动变回
        if (boss.transformDuration <= 0 && boss.form === 'human') {
          boss.form = 'mech'
          boss.transformMessage = '我取消变身了！'
          boss.messageTimer = 120 // 2秒显示时间
          createBossTransformEffect(boss.x + boss.width / 2, boss.y + boss.height / 2)
        }
        
        // 智能动作选择
        if (boss.actionCooldown <= 0) {
          const action = chooseBossAction(boss, distanceToPlayer, heightDifference)
          executeBossAction(boss, action)
        }
      }
    }
    
    // 应用重力
    if (!boss.isPouncing) {
      boss.vy += gameConfig.gravity
    }
    
    // 更新位置
    boss.x += boss.vx
    boss.y += boss.vy
    
    // 检查平台碰撞
    if (!boss.isPouncing) {
      checkPlatformCollision(boss)
    }
    
    // 普通射击
    boss.lastShot++
    if (boss.lastShot > 60 / boss.shootRate && gameObjects.player && !boss.isPouncing) {
      const distanceToPlayer = Math.abs(boss.x - gameObjects.player.x)
      if (distanceToPlayer < 300 && distanceToPlayer > 50) {
        bossShoot(boss)
        boss.lastShot = 0
      }
    }
    
    // 移除超出屏幕的BOSS
    if (boss.x < gameConfig.camera.x - 200) {
      gameObjects.bosses.splice(index, 1)
      if (gameState.currentBoss === boss) {
        gameState.currentBoss = null
      }
    }
  })
}

// 选择boss动作
const chooseBossAction = (boss, distanceToPlayer, heightDifference) => {
  const actions = []
  
  // 扑击动作（距离适中时）
  if (distanceToPlayer < 200 && distanceToPlayer > 80 && heightDifference < 100) {
    actions.push('pounce')
  }
  
  // 激光攻击（距离较远时）
  if (distanceToPlayer > 150 && boss.laserCooldown <= 0) {
    actions.push('laser')
  }
  
  // 变身（血量低于50%时）
  if (boss.health / boss.maxHealth < 0.5 && boss.transformCooldown <= 0) {
    actions.push('transform')
  }
  
  // 随机选择动作
  if (actions.length > 0) {
    return actions[Math.floor(Math.random() * actions.length)]
  }
  
  return 'none'
}

// 执行boss动作
const executeBossAction = (boss, action) => {
  switch (action) {
    case 'pounce':
      bossPounce(boss)
      break
    case 'laser':
      bossLaserAttack(boss)
      break
    case 'transform':
      bossTransform(boss)
      break
  }
  boss.actionCooldown = 120 // 2秒冷却
}

// boss扑击
const bossPounce = (boss) => {
  if (!gameObjects.player) return
  
  boss.isPouncing = true
  boss.pounceTarget = {
    x: gameObjects.player.x,
    y: gameObjects.player.y
  }
  
  // 计算扑击方向
  const dx = boss.pounceTarget.x - boss.x
  const dy = boss.pounceTarget.y - boss.y
  const distance = Math.sqrt(dx * dx + dy * dy)
  
  // 设置扑击速度
  boss.vx = (dx / distance) * 8
  boss.vy = (dy / distance) * 8 - 5 // 向上跳跃
  
  createBossPounceEffect(boss.x, boss.y)
}

// 更新boss扑击
const updateBossPounce = (boss) => {
  if (!boss.pounceTarget) {
    boss.isPouncing = false
    return
  }
  
  // 检查是否到达目标位置
  const distanceToTarget = Math.sqrt(
    Math.pow(boss.x - boss.pounceTarget.x, 2) + 
    Math.pow(boss.y - boss.pounceTarget.y, 2)
  )
  
  if (distanceToTarget < 30 || boss.onGround) {
    boss.isPouncing = false
    boss.pounceTarget = null
    boss.vx = 0
    boss.vy = 0
    createBossLandEffect(boss.x, boss.y)
  }
}

// boss激光攻击
const bossLaserAttack = (boss) => {
  if (!gameObjects.player) return
  
  boss.laserCooldown = 300 // 5秒冷却
  
  // 创建激光
  const laser = {
    x: boss.x + boss.width / 2,
    y: boss.y + boss.height / 2,
    targetX: gameObjects.player.x + gameObjects.player.width / 2,
    targetY: gameObjects.player.y + gameObjects.player.height / 2,
    width: 10,
    damage: 5,
    life: 60, // 1秒持续时间
    maxLife: 60,
    color: '#ff0000'
  }
  
  gameObjects.bossLaser = laser
  createBossLaserEffect(boss.x, boss.y)
}

// boss变身
const bossTransform = (boss) => {
  if (boss.transformCooldown > 0) return
  
  // 显示变身提示
  boss.transformMessage = '我要变身了！'
  boss.messageTimer = 120 // 2秒显示时间
  
  // 延迟变身（2秒后）
  setTimeout(() => {
    if (boss && gameObjects.bosses.includes(boss)) {
      // 切换形态
      boss.form = boss.form === 'mech' ? 'human' : 'mech'
      
      // 变身时恢复一些血量
      boss.health = Math.min(boss.maxHealth, boss.health + boss.maxHealth * 0.2)
      
      // 设置变身持续时间（10秒）
      boss.transformDuration = 600 // 10秒变身时间
      
      // 创建变身特效
      createBossTransformEffect(boss.x + boss.width / 2, boss.y + boss.height / 2)
    }
  }, 2000)
  
  // 设置冷却时间
  boss.transformCooldown = 1200 // 20秒冷却（变身提示2秒 + 变身10秒 + 冷却8秒）
}

// 更新BOSS激光
const updateBossLaser = () => {
  if (!gameObjects.bossLaser) return
  
  const laser = gameObjects.bossLaser
  laser.life--
  
  if (laser.life <= 0) {
    gameObjects.bossLaser = null
    return
  }
  
  // 检查激光与玩家的碰撞
  if (gameObjects.player) {
    const dx = laser.targetX - laser.x
    const dy = laser.targetY - laser.y
    const distance = Math.sqrt(dx * dx + dy * dy)
    
    // 检查玩家是否在激光路径上
    const playerCenterX = gameObjects.player.x + gameObjects.player.width / 2
    const playerCenterY = gameObjects.player.y + gameObjects.player.height / 2
    
    const distanceToLaser = Math.abs(
      (dy * playerCenterX - dx * playerCenterY + dx * laser.y - dy * laser.x) / distance
    )
    
    if (distanceToLaser < laser.width && !gameObjects.player.invulnerable) {
      gameObjects.player.invulnerable = true
      gameObjects.player.invulnerableTime = 60
      gameState.lives -= laser.damage
      if (gameState.lives <= 0) {
        endGame()
      }
    }
  }
}

// 更新BOSS子弹
const updateBossBullets = () => {
  gameObjects.bossBullets = gameObjects.bossBullets.filter(bullet => {
    bullet.x += bullet.vx
    bullet.y += bullet.vy
    
    // 移除超出边界的子弹
    return bullet.x >= gameConfig.camera.x - 50 && 
           bullet.x <= gameConfig.camera.x + gameConfig.gameWidth + 50 &&
           bullet.y >= -50 && bullet.y <= gameConfig.gameHeight + 50
  })
}

// BOSS射击
const bossShoot = (boss) => {
  if (!gameObjects.player) return
  
  // 计算瞄准玩家的方向
  const dx = gameObjects.player.x - boss.x
  const dy = gameObjects.player.y - boss.y
  const distance = Math.sqrt(dx * dx + dy * dy)
  
  // 标准化方向向量
  const vx = (dx / distance) * boss.bulletSpeed
  const vy = (dy / distance) * boss.bulletSpeed
  
  const bullet = {
    x: boss.x + boss.width / 2,
    y: boss.y + boss.height / 2,
    width: 8,
    height: 6,
    vx: vx,
    vy: vy,
    color: boss.bulletColor,
    damage: 2
  }
  
  gameObjects.bossBullets.push(bullet)
  
  // 创建射击特效
  createMuzzleFlash(bullet.x, bullet.y)
}

// 创建BOSS出现特效
const createBossSpawnEffect = (x, y) => {
  for (let i = 0; i < 20; i++) {
    gameObjects.particles.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 10,
      vy: (Math.random() - 0.5) * 10,
      life: 60,
      maxLife: 60,
      alpha: 1,
      color: '#ff0000'
    })
  }
}

// 创建击中特效
const createHitEffect = (x, y) => {
  for (let i = 0; i < 5; i++) {
    gameObjects.particles.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 4,
      vy: (Math.random() - 0.5) * 4,
      life: 20,
      maxLife: 20,
      alpha: 1,
      color: '#ffff00'
    })
  }
}

// 创建BOSS死亡特效
const createBossDeathEffect = (x, y) => {
  for (let i = 0; i < 30; i++) {
    gameObjects.particles.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 15,
      vy: (Math.random() - 0.5) * 15,
      life: 90,
      maxLife: 90,
      alpha: 1,
      color: '#ff4444'
    })
  }
  
  // 创建文字特效
  createCollectionEffect(x, y, 'BOSS 击败!', '#ff0000')
}

// 创建BOSS扑击特效
const createBossPounceEffect = (x, y) => {
  for (let i = 0; i < 15; i++) {
    gameObjects.particles.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 8,
      vy: (Math.random() - 0.5) * 8,
      life: 30,
      maxLife: 30,
      alpha: 1,
      color: '#ff8800'
    })
  }
}

// 创建BOSS着陆特效
const createBossLandEffect = (x, y) => {
  for (let i = 0; i < 20; i++) {
    gameObjects.particles.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 12,
      vy: (Math.random() - 0.5) * 12,
      life: 40,
      maxLife: 40,
      alpha: 1,
      color: '#ff0000'
    })
  }
}

// 创建BOSS激光特效
const createBossLaserEffect = (x, y) => {
  for (let i = 0; i < 10; i++) {
    gameObjects.particles.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 6,
      vy: (Math.random() - 0.5) * 6,
      life: 20,
      maxLife: 20,
      alpha: 1,
      color: '#ff0000'
    })
  }
}

// 创建BOSS变身特效
const createBossTransformEffect = (x, y) => {
  for (let i = 0; i < 25; i++) {
    gameObjects.particles.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 10,
      vy: (Math.random() - 0.5) * 10,
      life: 60,
      maxLife: 60,
      alpha: 1,
      color: '#00ffff'
    })
  }
}

// 玩家射击
const playerShoot = () => {
  if (!gameObjects.player) return
  
  const player = gameObjects.player
  const weapon = weaponConfig[gameState.weaponType]
  
  // 激光武器特殊处理
  if (gameState.weaponType === 'laser') {
    handleLaserShooting()
    return
  }
  
  // 弹药无限时不检查弹药
  if (gameState.ammo !== Infinity && gameState.ammo < weapon.ammoCost) return
  
  const muzzleX = player.x + (player.facing > 0 ? player.width : 0)
  const muzzleY = player.y + player.height / 2
  
  // 方向调整：按住上方向键则向上射击
  const aimUp = !!keys['ArrowUp']
  
  // 根据武器类型创建不同的子弹
  switch (gameState.weaponType) {
    case 'normal':
      createNormalBullet(muzzleX, muzzleY, player.facing, weapon, aimUp)
      break
    case 'rapid':
      createRapidBullet(muzzleX, muzzleY, player.facing, weapon, aimUp)
      break
    case 'spread':
      createSpreadBullet(muzzleX, muzzleY, player.facing, weapon, aimUp)
      break
  }
  
  if (gameState.ammo !== Infinity) {
    gameState.ammo -= weapon.ammoCost
  }
  
  // 创建射击粒子效果
  createMuzzleFlash(muzzleX, muzzleY)
}

// 处理激光射击
const handleLaserShooting = () => {
  if (!gameObjects.player || gameState.laserEnergy <= 0) return
  
  const player = gameObjects.player
  const weapon = weaponConfig.laser
  const muzzleX = player.x + (player.facing > 0 ? player.width : 0)
  const muzzleY = player.y + player.height / 2
  const aimUp = !!keys['ArrowUp']
  
  // 创建或更新激光射线
  if (!gameObjects.laserBeam) {
    gameObjects.laserBeam = {
      startX: muzzleX,
      startY: muzzleY,
      endX: muzzleX,
      endY: muzzleY,
      direction: aimUp ? 'up' : (player.facing > 0 ? 'right' : 'left'),
      width: weapon.beamWidth,
      color: weapon.color,
      damage: weapon.damage,
      active: true
    }
  } else {
    // 更新激光射线位置
    gameObjects.laserBeam.startX = muzzleX
    gameObjects.laserBeam.startY = muzzleY
    gameObjects.laserBeam.direction = aimUp ? 'up' : (player.facing > 0 ? 'right' : 'left')
    gameObjects.laserBeam.active = true
  }
}

// 创建普通子弹
const createNormalBullet = (x, y, facing, weapon, aimUp = false) => {
  const bullet = {
    x: x,
    y: y,
    width: 8,
    height: 4,
    vx: aimUp ? 0 : facing * weapon.speed,
    vy: aimUp ? -weapon.speed : 0,
    color: weapon.color,
    damage: weapon.damage
  }
  gameObjects.bullets.push(bullet)
}

// 创建连发子弹
const createRapidBullet = (x, y, facing, weapon, aimUp = false) => {
  const bullet = {
    x: x,
    y: y,
    width: 6,
    height: 3,
    vx: aimUp ? 0 : facing * weapon.speed,
    vy: aimUp ? -weapon.speed : 0,
    color: weapon.color,
    damage: weapon.damage
  }
  gameObjects.bullets.push(bullet)
}

// 创建散弹
const createSpreadBullet = (x, y, facing, weapon, aimUp = false) => {
  if (aimUp) {
    // 向上散射（垂直扇形）
    for (let i = -1; i <= 1; i++) {
      const bullet = {
        x: x + i * 4,
        y: y,
        width: 6,
        height: 3,
        vx: i * 1,
        vy: -weapon.speed,
        color: weapon.color,
        damage: weapon.damage
      }
      gameObjects.bullets.push(bullet)
    }
    return
  }
  for (let i = -1; i <= 1; i++) {
    const bullet = {
      x: x,
      y: y + i * 8,
      width: 6,
      height: 3,
      vx: facing * weapon.speed,
      vy: i * 1,
      color: weapon.color,
      damage: weapon.damage
    }
    gameObjects.bullets.push(bullet)
  }
}

// 敌人射击
const enemyShoot = (enemy) => {
  const bullet = {
    x: enemy.x + (enemy.facing > 0 ? enemy.width : 0),
    y: enemy.y + enemy.height / 2,
    width: 6,
    height: 3,
    vx: enemy.facing * gameConfig.bulletSpeed * 0.8,
    vy: 0,
    color: '#ff8800'
  }
  
  gameObjects.enemyBullets.push(bullet)
}

// 创建爆炸效果
const createExplosion = (x, y) => {
  for (let i = 0; i < 10; i++) {
    gameObjects.particles.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 8,
      vy: (Math.random() - 0.5) * 8,
      life: 30,
      maxLife: 30,
      alpha: 1,
      color: '#ff4444'
    })
  }
}

// 创建枪口闪光
const createMuzzleFlash = (x, y) => {
  for (let i = 0; i < 5; i++) {
    gameObjects.particles.push({
      x: x,
      y: y,
      vx: (Math.random() - 0.5) * 4,
      vy: (Math.random() - 0.5) * 4,
      life: 10,
      maxLife: 10,
      alpha: 1,
      color: '#ffff00'
    })
  }
}

// 碰撞检测函数
const isColliding = (obj1, obj2) => {
  return obj1.x < obj2.x + obj2.width &&
         obj1.x + obj1.width > obj2.x &&
         obj1.y < obj2.y + obj2.height &&
         obj1.y + obj1.height > obj2.y
}

// 激光碰撞检测
const checkLaserCollisions = (beam) => {
  if (!beam || !beam.active) return
  
  // 检查激光与敌人的碰撞
  gameObjects.enemies.forEach((enemy, index) => {
    if (isLaserHittingTarget(beam, enemy)) {
      // 对敌人造成持续伤害
      enemy.health = (enemy.health || 1) - beam.damage * 0.1 // 每帧造成少量伤害
      
      // 创建击中特效
      createHitEffect(enemy.x + enemy.width / 2, enemy.y + enemy.height / 2)
      
      // 如果敌人死亡
      if (enemy.health <= 0) {
        gameObjects.enemies.splice(index, 1)
        gameState.score += 100
        createExplosion(enemy.x, enemy.y)
      }
    }
  })
  
  // 检查激光与BOSS的碰撞
  gameObjects.bosses.forEach((boss, index) => {
    if (isLaserHittingTarget(beam, boss)) {
      // 对BOSS造成持续伤害
      boss.health -= beam.damage * 0.2 // BOSS每帧受到更多伤害
      
      // 创建击中特效
      createHitEffect(boss.x + boss.width / 2, boss.y + boss.height / 2)
      
      // 如果BOSS死亡
      if (boss.health <= 0) {
        gameObjects.bosses.splice(index, 1)
        gameState.score += 1000
        gameState.currentBoss = null
        createBossDeathEffect(boss.x, boss.y)
      }
    }
  })
}

// 检查激光是否击中目标
const isLaserHittingTarget = (beam, target) => {
  const beamLeft = Math.min(beam.startX, beam.endX)
  const beamRight = Math.max(beam.startX, beam.endX)
  const beamTop = Math.min(beam.startY, beam.endY)
  const beamBottom = Math.max(beam.startY, beam.endY)
  
  return beamLeft < target.x + target.width &&
         beamRight > target.x &&
         beamTop < target.y + target.height &&
         beamBottom > target.y
}

// 更新摄像机
const updateCamera = () => {
  if (gameObjects.player) {
    gameConfig.camera.x = gameObjects.player.x - gameConfig.gameWidth / 2
    // 仅限制左侧，允许无限向右
    gameConfig.camera.x = Math.max(0, gameConfig.camera.x)
  }
}

// 渲染函数
const render = () => {
  const ctx = gameState.ctx
  const camera = gameConfig.camera
  
  // 清空画布
  ctx.fillStyle = '#87CEEB'
  ctx.fillRect(0, 0, gameConfig.gameWidth, gameConfig.gameHeight)
  
  // 绘制背景
  drawBackground(camera)
  
  // 保存上下文
  ctx.save()
  
  // 应用摄像机变换
  ctx.translate(-camera.x, -camera.y)
  
  // 绘制平台
  gameObjects.platforms.forEach(platform => {
    drawPlatform(platform)
  })
  
  // 绘制玩家
  if (gameObjects.player) {
    drawPlayer(gameObjects.player)
  }
  
  // 绘制敌人
  gameObjects.enemies.forEach(enemy => {
    drawEnemy(enemy)
  })
  
  // 绘制子弹
  gameObjects.bullets.forEach(bullet => {
    drawBullet(bullet)
  })
  
  // 绘制敌人子弹
  gameObjects.enemyBullets.forEach(bullet => {
    drawBullet(bullet)
  })
  
  // 绘制BOSS子弹
  gameObjects.bossBullets.forEach(bullet => {
    drawBullet(bullet)
  })
  
  // 绘制BOSS
  gameObjects.bosses.forEach(boss => {
    drawBoss(boss)
  })
  
  // 绘制补给箱
  gameObjects.supplyBoxes.forEach(box => {
    drawSupplyBox(box)
  })
  
  // 绘制粒子效果
  gameObjects.particles.forEach(particle => {
    drawParticle(particle)
  })
  
  // 绘制激光射线
  if (gameObjects.laserBeam && gameObjects.laserBeam.active) {
    drawLaserBeam(gameObjects.laserBeam)
  }
  
  // 绘制BOSS激光
  if (gameObjects.bossLaser) {
    drawBossLaser(gameObjects.bossLaser)
  }
  
  // 恢复上下文
  ctx.restore()
  
  // 绘制UI（不受摄像机影响）
  drawUI()
}

// 绘制背景
const drawBackground = (camera) => {
  const ctx = gameState.ctx
  
  // 简单的渐变背景
  const gradient = ctx.createLinearGradient(0, 0, 0, gameConfig.gameHeight)
  gradient.addColorStop(0, '#87CEEB')
  gradient.addColorStop(1, '#98FB98')
  
  ctx.fillStyle = gradient
  ctx.fillRect(0, 0, gameConfig.gameWidth, gameConfig.gameHeight)
  
  // 绘制云朵
  ctx.fillStyle = 'rgba(255, 255, 255, 0.8)'
  for (let i = 0; i < 5; i++) {
    const x = (camera.x * 0.1 + i * 200) % (gameConfig.gameWidth + 100)
    const y = 50 + i * 30
    drawCloud(x, y)
  }
}

// 绘制云朵
const drawCloud = (x, y) => {
  const ctx = gameState.ctx
  ctx.beginPath()
  ctx.arc(x, y, 20, 0, Math.PI * 2)
  ctx.arc(x + 25, y, 25, 0, Math.PI * 2)
  ctx.arc(x + 50, y, 20, 0, Math.PI * 2)
  ctx.arc(x + 25, y - 15, 20, 0, Math.PI * 2)
  ctx.fill()
}

// 绘制平台
const drawPlatform = (platform) => {
  const ctx = gameState.ctx
  ctx.fillStyle = platform.type === 'ground' ? '#8B4513' : '#654321'
  ctx.fillRect(platform.x, platform.y, platform.width, platform.height)
  
  // 绘制平台边框
  ctx.strokeStyle = '#000'
  ctx.lineWidth = 2
  ctx.strokeRect(platform.x, platform.y, platform.width, platform.height)
}

// 绘制玩家（火柴人形态）
const drawPlayer = (player) => {
  const ctx = gameState.ctx
  
  // 无敌闪烁效果
  if (player.invulnerable && Math.floor(player.invulnerableTime / 5) % 2) {
    ctx.globalAlpha = 0.5
  }
  
  const cx = player.x + player.width / 2
  const cy = player.y + player.height / 2
  
  // 设置线条样式
  ctx.strokeStyle = '#000'
  ctx.lineWidth = 3
  ctx.lineCap = 'round'
  ctx.lineJoin = 'round'
  
  // 头部（圆形）
  const headX = cx
  const headY = player.y + player.height * 0.15
  const headSize = player.width * 0.15
  ctx.beginPath()
  ctx.arc(headX, headY, headSize, 0, Math.PI * 2)
  ctx.stroke()
  
  // 身体（直线）
  const bodyStartY = headY + headSize
  const bodyEndY = player.y + player.height * 0.6
  ctx.beginPath()
  ctx.moveTo(headX, bodyStartY)
  ctx.lineTo(headX, bodyEndY)
  ctx.stroke()
  
  // 手臂 - 根据动画帧调整位置
  const armSwing = player.isMoving ? Math.sin(player.animationFrame * 0.8) * 15 : 0
  const shoulderY = bodyStartY + (bodyEndY - bodyStartY) * 0.2
  
  // 左臂
  const leftArmEndX = headX - 15 + armSwing
  const leftArmEndY = shoulderY + 10
  ctx.beginPath()
  ctx.moveTo(headX, shoulderY)
  ctx.lineTo(leftArmEndX, leftArmEndY)
  ctx.stroke()
  
  // 右臂
  const rightArmEndX = headX + 15 - armSwing
  const rightArmEndY = shoulderY + 10
  ctx.beginPath()
  ctx.moveTo(headX, shoulderY)
  ctx.lineTo(rightArmEndX, rightArmEndY)
  ctx.stroke()
  
  // 腿部 - 根据动画帧调整位置（奔跑效果）
  let leftLegOffset = 0
  let rightLegOffset = 0
  
  if (player.isMoving && player.onGround) {
    const legSwing = Math.sin(player.animationFrame * 0.8) * 20 // 增大摆动幅度
    leftLegOffset = legSwing
    rightLegOffset = -legSwing
  }
  
  // 左腿
  const leftLegEndX = headX - 10 + leftLegOffset
  const leftLegEndY = player.y + player.height - 10
  ctx.beginPath()
  ctx.moveTo(headX, bodyEndY)
  ctx.lineTo(leftLegEndX, leftLegEndY)
  ctx.stroke()
  
  // 右腿
  const rightLegEndX = headX + 10 + rightLegOffset
  const rightLegEndY = player.y + player.height - 10
  ctx.beginPath()
  ctx.moveTo(headX, bodyEndY)
  ctx.lineTo(rightLegEndX, rightLegEndY)
  ctx.stroke()
  
  // 武器（简单的线条）
  ctx.lineWidth = 2
  const weaponStartX = rightArmEndX
  const weaponStartY = rightArmEndY
  const weaponEndX = weaponStartX + (player.facing > 0 ? 20 : -20)
  const weaponEndY = weaponStartY
  ctx.beginPath()
  ctx.moveTo(weaponStartX, weaponStartY)
  ctx.lineTo(weaponEndX, weaponEndY)
  ctx.stroke()
  
  // 眼睛（小点）
  ctx.fillStyle = '#000'
  ctx.beginPath()
  ctx.arc(headX - 3, headY - 2, 1, 0, Math.PI * 2)
  ctx.arc(headX + 3, headY - 2, 1, 0, Math.PI * 2)
  ctx.fill()
  
  ctx.globalAlpha = 1
}

// 绘制敌人
const drawEnemy = (enemy) => {
  const ctx = gameState.ctx
  
  // 绘制敌人身体
  ctx.fillStyle = enemy.color
  ctx.fillRect(enemy.x, enemy.y, enemy.width, enemy.height)
  
  // 绘制敌人头部
  ctx.fillStyle = '#FF6B6B'
  ctx.fillRect(enemy.x + 2, enemy.y - 6, enemy.width - 4, 10)
  
  // 绘制武器
  ctx.fillStyle = '#333'
  const weaponX = enemy.x + (enemy.facing > 0 ? enemy.width : -6)
  ctx.fillRect(weaponX, enemy.y + 6, 6, 3)
}

// 绘制BOSS（机甲形态）
const drawBoss = (boss) => {
  const ctx = gameState.ctx
  ctx.save()
  
  const cx = boss.x + boss.width / 2
  const cy = boss.y + boss.height / 2
  
  // 根据形态选择颜色
  let primaryColor, secondaryColor, accentColor
  
  if (boss.form === 'human') {
    // 人形态颜色
    primaryColor = '#8B4513' // 棕色皮肤
    secondaryColor = '#654321' // 深棕色
    accentColor = '#ff0000' // 红色眼睛
  } else {
    // 机甲形态颜色
    primaryColor = boss.color
    secondaryColor = '#666666'
    accentColor = '#ff0000'
  }
  
  if (boss.form === 'human') {
    // 人形态绘制
    // 身体
    ctx.fillStyle = primaryColor
    ctx.fillRect(boss.x + boss.width * 0.3, boss.y + boss.height * 0.3, boss.width * 0.4, boss.height * 0.5)
    
    // 头部
    const headX = cx
    const headY = boss.y + boss.height * 0.1
    const headSize = boss.width * 0.2
    
    ctx.fillStyle = primaryColor
    ctx.beginPath()
    ctx.arc(headX, headY, headSize, 0, Math.PI * 2)
    ctx.fill()
    
    // 眼睛
    ctx.fillStyle = accentColor
    ctx.beginPath()
    ctx.arc(headX - headSize * 0.3, headY - headSize * 0.2, headSize * 0.1, 0, Math.PI * 2)
    ctx.arc(headX + headSize * 0.3, headY - headSize * 0.2, headSize * 0.1, 0, Math.PI * 2)
    ctx.fill()
    
    // 手臂
    ctx.fillStyle = primaryColor
    ctx.fillRect(boss.x + boss.width * 0.1, boss.y + boss.height * 0.4, boss.width * 0.15, boss.height * 0.3)
    ctx.fillRect(boss.x + boss.width * 0.75, boss.y + boss.height * 0.4, boss.width * 0.15, boss.height * 0.3)
    
    // 腿部
    ctx.fillStyle = primaryColor
    ctx.fillRect(boss.x + boss.width * 0.35, boss.y + boss.height * 0.8, boss.width * 0.1, boss.height * 0.2)
    ctx.fillRect(boss.x + boss.width * 0.55, boss.y + boss.height * 0.8, boss.width * 0.1, boss.height * 0.2)
    
  } else {
    // 机甲形态绘制
    // 机甲躯干（主体）
    ctx.fillStyle = primaryColor
    ctx.fillRect(boss.x + boss.width * 0.2, boss.y + boss.height * 0.2, boss.width * 0.6, boss.height * 0.6)
    
    // 机甲头部
    const headX = cx
    const headY = boss.y + boss.height * 0.1
    const headWidth = boss.width * 0.4
    const headHeight = boss.height * 0.3
    
    ctx.fillStyle = primaryColor
    ctx.fillRect(headX - headWidth / 2, headY, headWidth, headHeight)
    
    // 机甲头部装甲
    ctx.fillStyle = secondaryColor
    ctx.fillRect(headX - headWidth / 2 + 5, headY + 5, headWidth - 10, headHeight - 10)
    
    // 机甲眼睛（发光）
    ctx.fillStyle = accentColor
    ctx.beginPath()
    ctx.arc(headX - headWidth * 0.2, headY + headHeight * 0.3, headWidth * 0.08, 0, Math.PI * 2)
    ctx.arc(headX + headWidth * 0.2, headY + headHeight * 0.3, headWidth * 0.08, 0, Math.PI * 2)
    ctx.fill()
    
    // 眼睛光晕效果
    ctx.fillStyle = '#ffaaaa'
    ctx.beginPath()
    ctx.arc(headX - headWidth * 0.2, headY + headHeight * 0.3, headWidth * 0.12, 0, Math.PI * 2)
    ctx.arc(headX + headWidth * 0.2, headY + headHeight * 0.3, headWidth * 0.12, 0, Math.PI * 2)
    ctx.fill()
  } else {
    // 机甲肩膀装甲
    ctx.fillStyle = secondaryColor
    ctx.fillRect(boss.x + boss.width * 0.1, boss.y + boss.height * 0.25, boss.width * 0.15, boss.height * 0.3)
    ctx.fillRect(boss.x + boss.width * 0.75, boss.y + boss.height * 0.25, boss.width * 0.15, boss.height * 0.3)
    
    // 机甲手臂
    ctx.fillStyle = primaryColor
    // 左臂
    ctx.fillRect(boss.x + boss.width * 0.05, boss.y + boss.height * 0.3, boss.width * 0.2, boss.height * 0.4)
    // 右臂
    ctx.fillRect(boss.x + boss.width * 0.75, boss.y + boss.height * 0.3, boss.width * 0.2, boss.height * 0.4)
    
    // 机甲腿部
    ctx.fillStyle = primaryColor
    // 左腿
    ctx.fillRect(boss.x + boss.width * 0.25, boss.y + boss.height * 0.8, boss.width * 0.15, boss.height * 0.2)
    // 右腿
    ctx.fillRect(boss.x + boss.width * 0.6, boss.y + boss.height * 0.8, boss.width * 0.15, boss.height * 0.2)
    
    // 机甲脚部
    ctx.fillStyle = secondaryColor
    ctx.fillRect(boss.x + boss.width * 0.2, boss.y + boss.height * 0.95, boss.width * 0.25, boss.height * 0.05)
    ctx.fillRect(boss.x + boss.width * 0.55, boss.y + boss.height * 0.95, boss.width * 0.25, boss.height * 0.05)
    
    // 机甲武器（激光炮）
    ctx.fillStyle = '#333333'
    const weaponX = boss.x + (boss.facing > 0 ? boss.width * 0.9 : boss.width * 0.1)
    const weaponY = boss.y + boss.height * 0.4
    ctx.fillRect(weaponX, weaponY, boss.width * 0.15, boss.height * 0.1)
    
    // 武器发光效果
    ctx.fillStyle = accentColor
    ctx.fillRect(weaponX + (boss.facing > 0 ? boss.width * 0.15 : -boss.width * 0.05), weaponY + boss.height * 0.02, boss.width * 0.05, boss.height * 0.06)
    
    // 机甲装甲线条
    ctx.strokeStyle = '#000000'
    ctx.lineWidth = 2
    ctx.strokeRect(boss.x + boss.width * 0.2, boss.y + boss.height * 0.2, boss.width * 0.6, boss.height * 0.6)
    ctx.strokeRect(headX - headWidth / 2, headY, headWidth, headHeight)
    
    // 机甲关节（圆形）
    ctx.fillStyle = secondaryColor
    ctx.beginPath()
    ctx.arc(cx, boss.y + boss.height * 0.5, boss.width * 0.05, 0, Math.PI * 2)
    ctx.arc(boss.x + boss.width * 0.15, boss.y + boss.height * 0.5, boss.width * 0.03, 0, Math.PI * 2)
    ctx.arc(boss.x + boss.width * 0.85, boss.y + boss.height * 0.5, boss.width * 0.03, 0, Math.PI * 2)
    ctx.fill()
    
    // 机甲能量核心（胸部发光）
    ctx.fillStyle = accentColor
    ctx.beginPath()
    ctx.arc(cx, boss.y + boss.height * 0.4, boss.width * 0.08, 0, Math.PI * 2)
    ctx.fill()
    
    // 能量核心光晕
    ctx.fillStyle = '#ffaaaa'
    ctx.beginPath()
    ctx.arc(cx, boss.y + boss.height * 0.4, boss.width * 0.12, 0, Math.PI * 2)
    ctx.fill()
    
    // 机甲推进器（背部）
    ctx.fillStyle = '#444444'
    ctx.fillRect(boss.x + boss.width * 0.1, boss.y + boss.height * 0.3, boss.width * 0.1, boss.height * 0.2)
    ctx.fillRect(boss.x + boss.width * 0.8, boss.y + boss.height * 0.3, boss.width * 0.1, boss.height * 0.2)
    
    // 推进器火焰效果
    ctx.fillStyle = '#ff8800'
    ctx.fillRect(boss.x + boss.width * 0.1, boss.y + boss.height * 0.5, boss.width * 0.1, boss.height * 0.1)
    ctx.fillRect(boss.x + boss.width * 0.8, boss.y + boss.height * 0.5, boss.width * 0.1, boss.height * 0.1)
  }
  
  // 血条
  const barWidth = Math.max(120, boss.width * 0.6)
  const barHeight = 10
  const barX = cx - barWidth / 2
  const barY = boss.y - 20
  ctx.fillStyle = '#550000'
  ctx.fillRect(barX, barY, barWidth, barHeight)
  const hp = Math.max(0, boss.health) / boss.maxHealth
  ctx.fillStyle = '#00ff55'
  ctx.fillRect(barX, barY, barWidth * hp, barHeight)
  ctx.strokeStyle = '#fff'
  ctx.lineWidth = 2
  ctx.strokeRect(barX, barY, barWidth, barHeight)
  
  // 显示变身消息
  if (boss.messageTimer > 0 && boss.transformMessage) {
    ctx.fillStyle = '#ffffff'
    ctx.font = 'bold 16px Arial'
    ctx.textAlign = 'center'
    ctx.strokeStyle = '#000000'
    ctx.lineWidth = 3
    ctx.strokeText(boss.transformMessage, cx, boss.y - 40)
    ctx.fillText(boss.transformMessage, cx, boss.y - 40)
  }
  
  ctx.restore()
}

// 绘制子弹
const drawBullet = (bullet) => {
  const ctx = gameState.ctx
  ctx.fillStyle = bullet.color
  ctx.fillRect(bullet.x, bullet.y, bullet.width, bullet.height)
}

// 绘制补给箱
const drawSupplyBox = (box) => {
  const ctx = gameState.ctx
  
  // 保存上下文
  ctx.save()
  
  // 移动到补给箱中心并旋转
  ctx.translate(box.x + box.width / 2, box.y + box.height / 2)
  ctx.rotate(box.rotation)
  
  // 绘制补给箱主体
  ctx.fillStyle = box.color
  ctx.fillRect(-box.width / 2, -box.height / 2, box.width, box.height)
  
  // 绘制边框
  ctx.strokeStyle = '#fff'
  ctx.lineWidth = 2
  ctx.strokeRect(-box.width / 2, -box.height / 2, box.width, box.height)
  
  // 绘制图标
  ctx.fillStyle = '#fff'
  ctx.font = 'bold 16px Arial'
  ctx.textAlign = 'center'
  ctx.textBaseline = 'middle'
  
  if (box.type === 'ammo') {
    ctx.fillText('A', 0, 0)
  } else if (box.type === 'weapon') {
    ctx.fillText('W', 0, 0)
  }
  
  // 恢复上下文
  ctx.restore()
}

// 绘制粒子
const drawParticle = (particle) => {
  const ctx = gameState.ctx
  ctx.globalAlpha = particle.alpha
  
  if (particle.isText) {
    // 绘制文本粒子
    ctx.fillStyle = particle.color
    ctx.font = 'bold 16px Arial'
    ctx.textAlign = 'center'
    ctx.fillText(particle.text, particle.x, particle.y)
  } else {
    // 绘制普通粒子
    ctx.fillStyle = particle.color
    ctx.fillRect(particle.x, particle.y, 3, 3)
  }
  
  ctx.globalAlpha = 1
}

// 绘制激光射线
const drawLaserBeam = (beam) => {
  const ctx = gameState.ctx
  ctx.save()
  
  // 创建激光渐变效果
  const gradient = ctx.createLinearGradient(beam.startX, beam.startY, beam.endX, beam.endY)
  gradient.addColorStop(0, beam.color)
  gradient.addColorStop(0.5, '#ffffff')
  gradient.addColorStop(1, beam.color)
  
  // 绘制激光核心
  ctx.strokeStyle = gradient
  ctx.lineWidth = beam.width
  ctx.lineCap = 'round'
  ctx.beginPath()
  ctx.moveTo(beam.startX, beam.startY)
  ctx.lineTo(beam.endX, beam.endY)
  ctx.stroke()
  
  // 绘制激光外圈（更亮的效果）
  ctx.strokeStyle = '#ffffff'
  ctx.lineWidth = beam.width * 0.3
  ctx.globalAlpha = 0.8
  ctx.beginPath()
  ctx.moveTo(beam.startX, beam.startY)
  ctx.lineTo(beam.endX, beam.endY)
  ctx.stroke()
  
  // 绘制激光光晕效果
  ctx.strokeStyle = beam.color
  ctx.lineWidth = beam.width * 2
  ctx.globalAlpha = 0.3
  ctx.beginPath()
  ctx.moveTo(beam.startX, beam.startY)
  ctx.lineTo(beam.endX, beam.endY)
  ctx.stroke()
  
  ctx.restore()
}

// 绘制BOSS激光
const drawBossLaser = (laser) => {
  const ctx = gameState.ctx
  ctx.save()
  
  // 创建激光渐变效果
  const gradient = ctx.createLinearGradient(laser.x, laser.y, laser.targetX, laser.targetY)
  gradient.addColorStop(0, laser.color)
  gradient.addColorStop(0.5, '#ffffff')
  gradient.addColorStop(1, laser.color)
  
  // 绘制激光核心
  ctx.strokeStyle = gradient
  ctx.lineWidth = laser.width
  ctx.lineCap = 'round'
  ctx.beginPath()
  ctx.moveTo(laser.x, laser.y)
  ctx.lineTo(laser.targetX, laser.targetY)
  ctx.stroke()
  
  // 绘制激光外圈
  ctx.strokeStyle = '#ffffff'
  ctx.lineWidth = laser.width * 0.4
  ctx.globalAlpha = 0.9
  ctx.beginPath()
  ctx.moveTo(laser.x, laser.y)
  ctx.lineTo(laser.targetX, laser.targetY)
  ctx.stroke()
  
  // 绘制激光光晕效果
  ctx.strokeStyle = laser.color
  ctx.lineWidth = laser.width * 3
  ctx.globalAlpha = 0.4
  ctx.beginPath()
  ctx.moveTo(laser.x, laser.y)
  ctx.lineTo(laser.targetX, laser.targetY)
  ctx.stroke()
  
  // 激光能量波动效果
  const waveOffset = Math.sin(Date.now() * 0.01) * 2
  ctx.strokeStyle = '#ffaaaa'
  ctx.lineWidth = laser.width * 0.2
  ctx.globalAlpha = 0.6
  ctx.beginPath()
  ctx.moveTo(laser.x + waveOffset, laser.y)
  ctx.lineTo(laser.targetX + waveOffset, laser.targetY)
  ctx.stroke()
  
  ctx.restore()
}

// 绘制UI
const drawUI = () => {
  const ctx = gameState.ctx
  
  // 绘制生命值条（基于100条命）
  ctx.fillStyle = '#ff0000'
  ctx.fillRect(20, 20, 200, 20)
  ctx.fillStyle = '#00ff00'
  ctx.fillRect(20, 20, Math.min(gameState.lives / 100, 1) * 200, 20)
  
  // 绘制弹药条（无限弹药显示满条）
  ctx.fillStyle = '#666'
  ctx.fillRect(20, 50, 200, 15)
  ctx.fillStyle = '#ffff00'
  const ammoPercent = gameState.ammo === Infinity ? 1 : Math.min(gameState.ammo / 100, 1)
  ctx.fillRect(20, 50, ammoPercent * 200, 15)
  
  // 绘制激光能量条（仅在激光武器时显示）
  if (gameState.weaponType === 'laser') {
    ctx.fillStyle = '#333'
    ctx.fillRect(20, 75, 200, 15)
    ctx.fillStyle = '#ff00ff'
    const energyPercent = Math.min(gameState.laserEnergy / weaponConfig.laser.maxEnergy, 1)
    ctx.fillRect(20, 75, energyPercent * 200, 15)
    
    // 绘制能量条边框
    ctx.strokeStyle = '#fff'
    ctx.lineWidth = 2
    ctx.strokeRect(20, 75, 200, 15)
  }
  
  // 绘制武器信息
  const weapon = weaponConfig[gameState.weaponType]
  ctx.fillStyle = weapon.color
  ctx.font = 'bold 16px Arial'
  ctx.fillText(`武器: ${weapon.name} Lv.${gameState.weaponLevel}`, 20, 85)
  
  // 绘制分数
  ctx.fillStyle = '#fff'
  ctx.font = '20px Arial'
  ctx.fillText(`分数: ${gameState.score}`, gameConfig.gameWidth - 150, 30)
  
  // 绘制弹药数量
  ctx.fillStyle = '#fff'
  ctx.font = '16px Arial'
  ctx.fillText(`弹药: ${gameState.ammo === Infinity ? '∞' : gameState.ammo}`, gameConfig.gameWidth - 150, 55)
  
  // 绘制距离
  ctx.fillStyle = '#fff'
  ctx.font = '16px Arial'
  ctx.fillText(`距离: ${Math.floor(gameState.distance)}m`, gameConfig.gameWidth - 150, 80)
  
  // 绘制BOSS信息
  if (gameState.currentBoss) {
    ctx.fillStyle = '#ff0000'
    ctx.font = 'bold 20px Arial'
    ctx.fillText('BOSS 出现!', gameConfig.gameWidth / 2 - 50, 50)
  }
}

// 键盘事件处理
const handleKeyDown = (event) => {
  keys[event.key] = true
  
  if (event.key === 'c' || event.key === 'C') {
    event.preventDefault()
    // 激光武器需要持续按住，其他武器单次射击
    if (gameState.weaponType !== 'laser') {
      playerShoot()
    }
  }
  
  if (event.key === 'x' || event.key === 'X' || event.key === 'ArrowUp' || event.key === ' ') {
    // 跳跃按键在按下时触发，由updatePlayer读取状态，这里阻止默认滚动
    event.preventDefault()
  }

  if (event.key === 'r' || event.key === 'R') {
    restartGame()
  }
  
  if (event.key === 'p' || event.key === 'P') {
    gameState.paused = !gameState.paused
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
  showSettings.value = true
  stopGame()
}

// 生命周期钩子
onMounted(() => {
  // 不自动初始化游戏，等待用户设置
})

onUnmounted(() => {
  stopGame()
})
</script>

<style scoped>
.contra-game {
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
  color: #ff6b6b;
}

.game-info {
  display: flex;
  gap: 30px;
  justify-content: center;
  font-size: 1.2em;
  font-weight: bold;
}

.game-container {
  position: relative;
  border: 3px solid #fff;
  border-radius: 10px;
  box-shadow: 0 0 20px rgba(255,255,255,0.3);
  margin-bottom: 20px;
  overflow: hidden;
}

.game-container canvas {
  display: block;
  background: #87CEEB;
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

.game-over, .game-paused {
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

.game-over h2, .game-paused h2 {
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

/* 游戏设置弹框样式 */
.game-settings {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.settings-modal {
  background: linear-gradient(135deg, #2c3e50, #34495e);
  padding: 30px;
  border-radius: 15px;
  border: 2px solid #fff;
  box-shadow: 0 0 30px rgba(255,255,255,0.3);
  min-width: 350px;
  max-width: 400px;
}

.settings-modal h2 {
  color: #ff6b6b;
  text-align: center;
  margin-bottom: 30px;
  font-size: 2em;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
}

.setting-group {
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.setting-group label {
  color: #fff;
  font-size: 1.2em;
  font-weight: bold;
  margin-right: 15px;
  min-width: 120px;
}

.setting-group select {
  background: #34495e;
  color: #fff;
  border: 2px solid #fff;
  border-radius: 8px;
  padding: 8px 12px;
  font-size: 1em;
  min-width: 150px;
  cursor: pointer;
}

.setting-group select:focus {
  outline: none;
  border-color: #ff6b6b;
  box-shadow: 0 0 10px rgba(255, 107, 107, 0.3);
}

.settings-buttons {
  text-align: center;
  margin-top: 30px;
}

.start-button {
  background: linear-gradient(135deg, #4CAF50, #45a049);
  color: white;
  border: none;
  padding: 15px 40px;
  font-size: 1.3em;
  font-weight: bold;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(76, 175, 80, 0.3);
}

.start-button:hover {
  background: linear-gradient(135deg, #45a049, #4CAF50);
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(76, 175, 80, 0.4);
}

.start-button:active {
  transform: translateY(0);
}
</style>
