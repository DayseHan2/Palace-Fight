<template>
  <div id="app">
    <!-- 首页 -->
    <div v-if="currentPage === 'home'" class="home">
      <h1 class="title">🏯 宫廷生存挑战</h1>
      <p class="subtitle">代入角色，看看你能活到第几集？</p>
      <button @click="currentPage = 'character'" class="btn start-btn">开始游戏</button>
    </div>

    <!-- 角色选择页 -->
    <div v-else-if="currentPage === 'character'" class="character-select">
      <h2 class="section-title">选择角色</h2>
      <div class="character-grid">
        <div 
          v-for="(character, index) in characters" 
          :key="index"
          class="character-card"
          @click="selectCharacter(character)"
        >
          <div class="character-level">难度: {{ '⭐'.repeat(character.difficulty) }}</div>
          <h3 class="character-name">{{ character.name }}</h3>
          <p class="character-desc">{{ character.description }}</p>
          <div class="character-skills">
            <span class="skill">{{ character.skill }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- 游戏主页面 -->
    <div v-else-if="currentPage === 'game'" class="game">
      <!-- 顶部信息 -->
      <div class="game-header">
        <div class="status-item">
          <span class="label">存活集数</span>
          <span class="value">{{ gameState.episodes }}</span>
        </div>
        <div class="status-item">
          <span class="label">生命值</span>
          <div class="hp-bar">
            <div 
              class="hp-fill" 
              :style="{ width: gameState.hp + '%' }"
              :class="{ 'low': gameState.hp < 30 }"
            ></div>
          </div>
        </div>
      </div>

      <!-- 事件描述 -->
      <div class="event-container">
        <h3 class="event-title">第 {{ gameState.day }} 天</h3>
        <div class="event-content">
          <p class="event-text">{{ currentEvent.text }}</p>
        </div>
      </div>

      <!-- 选项按钮 -->
      <div class="options">
        <button 
          v-for="(option, index) in currentEvent.options" 
          :key="index"
          class="btn option-btn"
          @click="selectOption(option)"
        >
          {{ option.text }}
        </button>
      </div>

      <!-- 属性显示 -->
      <div class="stats">
        <div class="stat-item">
          <span class="stat-label">声望</span>
          <span class="stat-value">{{ gameState.reputation }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">恩宠</span>
          <span class="stat-value">{{ gameState.favor }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">腹黑</span>
          <span class="stat-value">{{ gameState.evil }}</span>
        </div>
        <div class="stat-item">
          <span class="stat-label">金币</span>
          <span class="stat-value">{{ gameState.gold }}</span>
        </div>
      </div>
    </div>

    <!-- 结局页 -->
    <div v-else-if="currentPage === 'end'" class="end">
      <h2 class="end-title">{{ endTitle }}</h2>
      <p class="end-episodes">你存活了 {{ gameState.episodes }} 集</p>
      <p class="end-desc">{{ endDesc }}</p>
      <div class="end-buttons">
        <button @click="restartGame" class="btn restart-btn">重新开始</button>
        <button @click="currentPage = 'home'" class="btn home-btn">返回首页</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// 页面状态
const currentPage = ref('home')

// 角色数据
const characters = [
  {
    name: '小宫女',
    description: '浣衣局最底层的杂役',
    skills: { 低调: 70, 机智: 50, 体力: 40 },
    skill: '女红天赋',
    difficulty: 1
  },
  {
    name: '掌事太监',
    description: '御前红人，掌握消息',
    skills: { 洞察: 65, 手腕: 65, 皇缘: 30 },
    skill: '消息灵通',
    difficulty: 2
  },
  {
    name: '嫔妃',
    description: '中等位份，众人瞩目',
    skills: { 容貌: 70, 心机: 60, 恩宠: 50 },
    skill: '魅惑术',
    difficulty: 3
  },
  {
    name: '御医',
    description: '太医院当差，看遍宫廷秘密',
    skills: { 洞察: 70, 医技: 60, 低调: 50 },
    skill: '望闻问切',
    difficulty: 2
  },
  {
    name: '嬷嬷',
    description: '年长宫女，后宫实际管理者',
    skills: { 手腕: 75, 威严: 70, 人脉: 60 },
    skill: '调教术',
    difficulty: 4
  },
  {
    name: '御前侍卫',
    description: '禁军统领，不能近身的守护',
    skills: { 武力: 80, 忠诚: 70, 莽撞: 50 },
    skill: '护驾术',
    difficulty: 3
  },
  {
    name: '皇子伴读',
    description: '陪伴太子读书的少年才俊',
    skills: { 学识: 70, 机智: 65, 皇缘: 50 },
    skill: '太子交情',
    difficulty: 3
  },
  {
    name: '和亲公主',
    description: '异国送来联姻的公主',
    skills: { 容貌: 75, 异术: 60, 恩宠: 60 },
    skill: '异域舞姿',
    difficulty: 4
  },
  {
    name: '教坊司舞姬',
    description: '因罪臣家属入宫，擅长歌舞',
    skills: { 舞技: 70, 容貌: 65, 身世: 40 },
    skill: '凌波微步',
    difficulty: 3
  },
  {
    name: '东厂密探',
    description: '潜伏后宫的暗线，表面身份多样',
    skills: { 伪装: 75, 毒术: 60, 情报: 70 },
    skill: '潜伏术',
    difficulty: 5
  }
]

// 事件数据
const events = [
  {
    text: '皇后怀疑你勾引皇上，派人搜查你的住所',
    options: [
      { text: '主动配合，表现无辜', effects: { hp: 0, reputation: 5, favor: -5 } },
      { text: '贿赂搜查太监', effects: { hp: 0, gold: -50, reputation: -5, favor: 0 } },
      { text: '反咬一口，诬陷他人', effects: { hp: -10, reputation: -10, evil: 15, favor: -10 } }
    ]
  },
  {
    text: '中秋宴上，你被点名献才艺',
    options: [
      { text: '表演歌舞', effects: { hp: 0, reputation: 10, favor: 10 } },
      { text: '推脱身体不适', effects: { hp: 0, reputation: -5, favor: -5 } },
      { text: '展示独特才艺', effects: { hp: -5, reputation: 15, favor: 15, gold: 20 } }
    ]
  },
  {
    text: '太监索贿，不给钱就告状',
    options: [
      { text: '破财消灾', effects: { hp: 0, gold: -30, reputation: 0, favor: 0 } },
      { text: '拒绝并威胁', effects: { hp: -15, reputation: -10, evil: 10, favor: -5 } },
      { text: '向更高层告发', effects: { hp: -5, reputation: 10, favor: 5, evil: 5 } }
    ]
  },
  {
    text: '你拾到一枚玉佩，可以栽赃也可以归还',
    options: [
      { text: '归还失主', effects: { hp: 0, reputation: 10, favor: 5 } },
      { text: '私藏起来', effects: { hp: 0, gold: 30, reputation: -5, evil: 5 } },
      { text: '栽赃给仇人', effects: { hp: -10, reputation: -15, evil: 20, favor: -5 } }
    ]
  },
  {
    text: '皇上路过看你一眼，你该如何回应？',
    options: [
      { text: '恭敬行礼', effects: { hp: 0, reputation: 5, favor: 5 } },
      { text: '含羞微笑', effects: { hp: 0, reputation: 0, favor: 10, evil: 5 } },
      { text: '假装没看见', effects: { hp: 0, reputation: -5, favor: -10 } }
    ]
  },
  {
    text: '其他嫔妃请你帮忙对付某人',
    options: [
      { text: '婉言拒绝', effects: { hp: 0, reputation: 0, favor: -5 } },
      { text: '答应帮忙', effects: { hp: -10, reputation: -10, evil: 15, favor: 10 } },
      { text: '表面答应，暗中告密', effects: { hp: -5, reputation: 10, evil: 10, favor: 15 } }
    ]
  },
  {
    text: '太后寿辰，你被安排表演节目',
    options: [
      { text: '精心准备', effects: { hp: -5, reputation: 15, favor: 10, gold: 50 } },
      { text: '敷衍了事', effects: { hp: 0, reputation: -10, favor: -15 } },
      { text: '借机讨好太后', effects: { hp: -10, reputation: 10, favor: 20, evil: 10 } }
    ]
  },
  {
    text: '宫女之间流传关于你的谣言',
    options: [
      { text: '置之不理', effects: { hp: -5, reputation: -10 } },
      { text: '调查谣言源头', effects: { hp: -5, reputation: 5, evil: 5 } },
      { text: '散布对方的谣言', effects: { hp: -10, reputation: -15, evil: 20 } }
    ]
  },
  {
    text: '御膳房给你送了份特别的点心',
    options: [
      { text: '欣然接受', effects: { hp: 5, reputation: 5, favor: 5 } },
      { text: '谨慎检查', effects: { hp: 0, reputation: -5, favor: -5 } },
      { text: '转赠他人', effects: { hp: 0, reputation: 5, gold: 10 } }
    ]
  },
  {
    text: '你发现太监和某妃嫔私通',
    options: [
      { text: '假装没看见', effects: { hp: 0, reputation: 0, evil: 5 } },
      { text: '暗中威胁勒索', effects: { hp: -5, gold: 100, reputation: -15, evil: 25 } },
      { text: '向皇帝告发', effects: { hp: -15, reputation: 20, favor: 15, evil: 10 } }
    ]
  }
]

// 游戏状态
const gameState = ref({
  hp: 100,
  episodes: 0,
  day: 1,
  reputation: 50,
  favor: 50,
  evil: 0,
  gold: 100,
  character: null
})

// 当前事件
const currentEvent = ref({})

// 结局相关
const endTitle = ref('')
const endDesc = ref('')

// 选择角色
const selectCharacter = (character) => {
  gameState.value.character = character
  gameState.value.hp = 100
  gameState.value.episodes = 0
  gameState.value.day = 1
  gameState.value.reputation = 50
  gameState.value.favor = 50
  gameState.value.evil = 0
  gameState.value.gold = 100
  currentPage.value = 'game'
  generateEvent()
}

// 生成随机事件
const generateEvent = () => {
  const randomIndex = Math.floor(Math.random() * events.length)
  currentEvent.value = events[randomIndex]
}

// 选择选项
const selectOption = (option) => {
  // 应用效果
  if (option.effects) {
    Object.keys(option.effects).forEach(key => {
      gameState.value[key] = Math.max(0, Math.min(100, gameState.value[key] + option.effects[key]))
    })
  }

  // 增加集数和天数
  gameState.value.day++
  gameState.value.episodes++

  // 检查死亡条件
  if (gameState.value.hp <= 0) {
    showEnding('🪦 死于非命', '你在宫廷的尔虞我诈中失去了生命...')
    return
  }

  if (gameState.value.reputation <= 0) {
    showEnding('📉 被赶出宫廷', '你的声望扫地，被永远赶出了紫禁城...')
    return
  }

  if (gameState.value.favor <= 0 && gameState.value.day > 3) {
    showEnding('❄️ 打入冷宫', '你失去了皇帝的宠爱，被打入冷宫孤独终老...')
    return
  }

  // 检查胜利条件
  if (gameState.value.episodes >= 100) {
    showEnding('🌟 传奇永流传', '你在宫廷中生存了100集以上，成为了真正的传奇！')
    return
  } else if (gameState.value.episodes >= 80) {
    showEnding('👑 太后/皇帝', '你最终掌控了整个后宫，成为了最有权势的人！')
    return
  } else if (gameState.value.episodes >= 50) {
    showEnding('🎖️ 风云人物', '你在宫廷中叱咤风云，成为了众人瞩目的焦点！')
    return
  } else if (gameState.value.episodes >= 30) {
    showEnding('🏅 宫廷幸存者', '你成功在宫廷中存活了下来，成为了一名合格的宫廷人！')
    return
  }

  // 继续游戏
  generateEvent()
}

// 显示结局
const showEnding = (title, desc) => {
  endTitle.value = title
  endDesc.value = desc
  currentPage.value = 'end'
}

// 重新开始
const restartGame = () => {
  currentPage.value = 'character'
}

// 初始化
onMounted(() => {
  // 可以在这里添加初始化逻辑
})
</script>

<style scoped>
/* 全局样式重置 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Arial', sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  min-height: 100vh;
}

#app {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  min-height: 100vh;
  background: white;
  box-shadow: 0 0 20px rgba(0,0,0,0.1);
}

/* 首页样式 */
.home {
  text-align: center;
  padding: 60px 20px;
}

.title {
  font-size: 2.5rem;
  color: #8B4513;
  margin-bottom: 20px;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
}

.subtitle {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 40px;
}

/* 按钮样式 */
.btn {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
  margin: 10px;
}

.start-btn {
  background: linear-gradient(45deg, #8B4513, #A0522D);
  color: white;
  padding: 16px 32px;
  font-size: 1.2rem;
}

.start-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(139, 69, 19, 0.3);
}

/* 角色选择页 */
.character-select {
  padding: 20px 0;
}

.section-title {
  font-size: 1.8rem;
  color: #8B4513;
  margin-bottom: 30px;
  text-align: center;
}

.character-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 20px;
}

.character-card {
  background: #f9f9f9;
  border: 2px solid #e0e0e0;
  border-radius: 12px;
  padding: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: center;
}

.character-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 16px rgba(0,0,0,0.1);
  border-color: #8B4513;
}

.character-level {
  background: #8B4513;
  color: white;
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 0.8rem;
  display: inline-block;
  margin-bottom: 10px;
}

.character-name {
  font-size: 1.1rem;
  font-weight: bold;
  margin-bottom: 8px;
  color: #333;
}

.character-desc {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 10px;
  line-height: 1.4;
}

.character-skills {
  margin-top: 10px;
}

.skill {
  background: #e8f4f8;
  color: #2c5aa0;
  padding: 4px 8px;
  border-radius: 8px;
  font-size: 0.8rem;
}

/* 游戏页面 */
.game {
  padding: 20px 0;
}

.game-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding: 15px;
  background: #f0f0f0;
  border-radius: 12px;
}

.status-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.label {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 5px;
}

.value {
  font-size: 1.5rem;
  font-weight: bold;
  color: #8B4513;
}

.hp-bar {
  width: 100px;
  height: 10px;
  background: #e0e0e0;
  border-radius: 5px;
  overflow: hidden;
  margin-top: 5px;
}

.hp-fill {
  height: 100%;
  background: linear-gradient(90deg, #4CAF50, #81C784);
  transition: width 0.5s ease;
}

.hp-fill.low {
  background: linear-gradient(90deg, #F44336, #FF7961);
}

.event-container {
  background: #f9f9f9;
  border: 2px solid #e0e0e0;
  border-radius: 12px;
  padding: 25px;
  margin-bottom: 30px;
  min-height: 150px;
}

.event-title {
  font-size: 1.2rem;
  color: #8B4513;
  margin-bottom: 15px;
}

.event-text {
  font-size: 1.1rem;
  line-height: 1.6;
  color: #333;
}

.options {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 30px;
}

.option-btn {
  background: #f0f0f0;
  color: #333;
  text-align: left;
  padding: 15px 20px;
  border: 2px solid #e0e0e0;
}

.option-btn:hover {
  background: #e8f4f8;
  border-color: #2c5aa0;
  transform: translateX(5px);
}

.stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 15px;
  background: #f0f0f0;
  padding: 15px;
  border-radius: 12px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-label {
  font-size: 0.8rem;
  color: #666;
  margin-bottom: 3px;
}

.stat-value {
  font-size: 1.1rem;
  font-weight: bold;
  color: #8B4513;
}

/* 结局页面 */
.end {
  text-align: center;
  padding: 60px 20px;
}

.end-title {
  font-size: 2rem;
  color: #8B4513;
  margin-bottom: 20px;
}

.end-episodes {
  font-size: 1.5rem;
  font-weight: bold;
  margin-bottom: 15px;
  color: #333;
}

.end-desc {
  font-size: 1.1rem;
  color: #666;
  margin-bottom: 40px;
  line-height: 1.6;
}

.end-buttons {
  display: flex;
  justify-content: center;
  gap: 20px;
}

.restart-btn {
  background: linear-gradient(45deg, #8B4513, #A0522D);
  color: white;
}

.home-btn {
  background: #f0f0f0;
  color: #333;
  border: 2px solid #e0e0e0;
}

.restart-btn:hover, .home-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

/* 响应式设计 */
@media (max-width: 768px) {
  .character-grid {
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  }
  
  .stats {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .game-header {
    flex-direction: column;
    gap: 15px;
  }
}

@media (max-width: 480px) {
  .title {
    font-size: 2rem;
  }
  
  .character-grid {
    grid-template-columns: 1fr;
  }
}
</style>