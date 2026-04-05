<template>
  <div class="pomodoro-timer" :class="{ 'running': isRunning, 'paused': isPaused }">
    <div class="timer-display" :style="timerStyle">
      <div class="timer-circle">
        <div class="timer-time">{{ formattedTime }}</div>
        <div class="timer-mode">{{ currentMode }}</div>
      </div>
    </div>
    
    <div class="timer-controls">
      <button @click="toggleTimer" class="control-btn">
        {{ isRunning ? '暂停' : '开始' }}
      </button>
      <button @click="resetTimer" class="control-btn">重置</button>
    </div>
    
    <div class="timer-settings">
      <div class="setting-item">
        <label>工作时间 (分钟):</label>
        <input 
          type="number" 
          v-model.number="workDuration" 
          min="1" 
          max="60"
          @change="updateSettings"
        />
      </div>
      <div class="setting-item">
        <label>短休息 (分钟):</label>
        <input 
          type="number" 
          v-model.number="shortBreakDuration" 
          min="1" 
          max="30"
          @change="updateSettings"
        />
      </div>
      <div class="setting-item">
        <label>长休息 (分钟):</label>
        <input 
          type="number" 
          v-model.number="longBreakDuration" 
          min="1" 
          max="60"
          @change="updateSettings"
        />
      </div>
      <div class="setting-item">
        <label>长休息间隔:</label>
        <input 
          type="number" 
          v-model.number="longBreakInterval" 
          min="1" 
          max="10"
          @change="updateSettings"
        />
      </div>
    </div>
    
    <div class="session-info">
      <div class="session-count">
        今日完成: {{ completedSessions }} 个番茄
      </div>
      <div class="mode-indicators">
        <div 
          v-for="(mode, index) in modes" 
          :key="index"
          class="mode-indicator"
          :class="{ active: activeMode === mode.type }"
          @click="switchMode(mode.type)"
        >
          {{ mode.label }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

// 类型定义
type TimerMode = 'work' | 'shortBreak' | 'longBreak'

interface ModeConfig {
  type: TimerMode
  label: string
  duration: number
  color: string
}

// 状态管理
const isRunning = ref(false)
const isPaused = ref(false)
const timeLeft = ref(25 * 60) // 默认25分钟，单位秒
const activeMode = ref<TimerMode>('work')
const completedSessions = ref(0)
const sessionCount = ref(0)

// 配置参数
const workDuration = ref(25) // 工作时间，单位分钟
const shortBreakDuration = ref(5) // 短休息时间，单位分钟
const longBreakDuration = ref(15) // 长休息时间，单位分钟
const longBreakInterval = ref(4) // 长休息间隔

// 计时器引用
let timerInterval: number | null = null

// 音频对象
const startSound = new Audio('/audio/time-start.mp3')
const endSound = new Audio('/audio/time-end.mp3')

// 模式配置
const modes: ModeConfig[] = [
  { type: 'work', label: '工作', duration: workDuration.value * 60, color: '#e74c3c' },
  { type: 'shortBreak', label: '短休息', duration: shortBreakDuration.value * 60, color: '#f1c40f' },
  { type: 'longBreak', label: '长休息', duration: longBreakDuration.value * 60, color: '#27ae60' }
]

// 计算属性
const currentMode = computed(() => {
  return modes.find(mode => mode.type === activeMode.value)?.label || '工作'
})

const formattedTime = computed(() => {
  const minutes = Math.floor(timeLeft.value / 60)
  const seconds = timeLeft.value % 60
  return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
})

const timerStyle = computed(() => {
  const currentModeConfig = modes.find(mode => mode.type === activeMode.value)
  const totalTime = currentModeConfig?.duration || 25 * 60
  const progress = 100 - (timeLeft.value / totalTime) * 100
  
  return {
    '--timer-color': currentModeConfig?.color || '#e74c3c',
    '--progress': `${progress}%`
  }
})

// 方法
const playStartSound = () => {
  try {
    startSound.currentTime = 0
    startSound.play().catch(error => {
      console.error('播放开始声音失败:', error)
    })
  } catch (error) {
    console.error('播放开始声音失败:', error)
  }
}

const playEndSound = () => {
  try {
    endSound.currentTime = 0
    endSound.play().catch(error => {
      console.error('播放结束声音失败:', error)
    })
  } catch (error) {
    console.error('播放结束声音失败:', error)
  }
}

const startTimer = () => {
  if (timerInterval) return
  
  isRunning.value = true
  isPaused.value = false
  
  // 播放开始声音
  playStartSound()
  
  timerInterval = window.setInterval(() => {
    if (timeLeft.value > 0) {
      timeLeft.value--
    } else {
      completeSession()
    }
  }, 1000)
}

const pauseTimer = () => {
  if (!timerInterval) return
  
  clearInterval(timerInterval)
  timerInterval = null
  isRunning.value = false
  isPaused.value = true
}

const resetTimer = () => {
  pauseTimer()
  const currentModeConfig = modes.find(mode => mode.type === activeMode.value)
  timeLeft.value = currentModeConfig?.duration || 25 * 60
  isPaused.value = false
}

const toggleTimer = () => {
  if (isRunning.value) {
    pauseTimer()
  } else {
    startTimer()
  }
}

const completeSession = () => {
  pauseTimer()
  
  // 播放结束声音
  playEndSound()
  
  if (activeMode.value === 'work') {
    completedSessions.value++
    sessionCount.value++
    
    // 检查是否需要长休息
    if (sessionCount.value % longBreakInterval.value === 0) {
      switchMode('longBreak')
    } else {
      switchMode('shortBreak')
    }
  } else {
    // 休息结束后回到工作模式
    switchMode('work')
  }
  
  // 保存到本地存储
  saveToLocalStorage()
}

const switchMode = (mode: TimerMode) => {
  activeMode.value = mode
  const modeConfig = modes.find(m => m.type === mode)
  if (modeConfig) {
    timeLeft.value = modeConfig.duration
  }
  
  // 如果正在运行，重新开始计时
  if (isRunning.value) {
    pauseTimer()
    startTimer()
  }
}

const updateSettings = () => {
  // 更新模式配置
  modes[0].duration = workDuration.value * 60
  modes[1].duration = shortBreakDuration.value * 60
  modes[2].duration = longBreakDuration.value * 60
  
  // 重置当前计时器
  resetTimer()
  
  // 保存到本地存储
  saveToLocalStorage()
}

const saveToLocalStorage = () => {
  try {
    const data = {
      workDuration: workDuration.value,
      shortBreakDuration: shortBreakDuration.value,
      longBreakDuration: longBreakDuration.value,
      longBreakInterval: longBreakInterval.value,
      completedSessions: completedSessions.value
    }
    localStorage.setItem('pomodoro-settings', JSON.stringify(data))
  } catch (error) {
    console.error('保存到本地存储失败:', error)
  }
}

const loadFromLocalStorage = () => {
  try {
    const data = localStorage.getItem('pomodoro-settings')
    if (data) {
      const parsed = JSON.parse(data)
      workDuration.value = parsed.workDuration || 25
      shortBreakDuration.value = parsed.shortBreakDuration || 5
      longBreakDuration.value = parsed.longBreakDuration || 15
      longBreakInterval.value = parsed.longBreakInterval || 4
      completedSessions.value = parsed.completedSessions || 0
      
      // 更新模式配置
      modes[0].duration = workDuration.value * 60
      modes[1].duration = shortBreakDuration.value * 60
      modes[2].duration = longBreakDuration.value * 60
      
      // 重置计时器
      resetTimer()
    }
  } catch (error) {
    console.error('从本地存储加载失败:', error)
  }
}

// 生命周期
onMounted(() => {
  loadFromLocalStorage()
})

onUnmounted(() => {
  if (timerInterval) {
    clearInterval(timerInterval)
  }
  saveToLocalStorage()
})
</script>

<style scoped>
.pomodoro-timer {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  width: 100%;
}

.timer-display {
  position: relative;
  width: 250px;
  height: 250px;
  margin: 0 auto;
  border-radius: 50%;
  background: conic-gradient(
    var(--timer-color, #e74c3c) var(--progress, 0%),
    rgba(255, 255, 255, 0.1) var(--progress, 0%)
  );
  display: flex;
  justify-content: center;
  align-items: center;
  transition: all 0.3s ease;
}

.timer-circle {
  width: 230px;
  height: 230px;
  border-radius: 50%;
  background: #242424;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.5);
}

.timer-time {
  font-size: 3rem;
  font-weight: bold;
  margin-bottom: 0.5rem;
}

.timer-mode {
  font-size: 1.2rem;
  opacity: 0.8;
}

.timer-controls {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-top: 1rem;
}

.control-btn {
  padding: 0.8rem 1.5rem;
  font-size: 1.1rem;
  font-weight: 600;
  border-radius: 25px;
  transition: all 0.3s ease;
}

.control-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.timer-settings {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1rem;
  margin-top: 1rem;
  padding: 1.5rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
}

.setting-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.setting-item label {
  font-size: 0.9rem;
  opacity: 0.8;
}

.setting-item input {
  width: 80px;
  padding: 0.5rem;
  border-radius: 6px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  background: rgba(255, 255, 255, 0.05);
  color: rgba(255, 255, 255, 0.87);
  text-align: center;
  font-size: 1rem;
}

.setting-item input:focus {
  outline: none;
  border-color: #646cff;
  box-shadow: 0 0 0 2px rgba(100, 108, 255, 0.2);
}

.session-info {
  margin-top: 1rem;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
}

.session-count {
  font-size: 1.1rem;
  margin-bottom: 1rem;
  font-weight: 500;
}

.mode-indicators {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.mode-indicator {
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.3s ease;
  background: rgba(255, 255, 255, 0.05);
}

.mode-indicator:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-2px);
}

.mode-indicator.active {
  background: var(--timer-color, #e74c3c);
  color: white;
  font-weight: 600;
}

/* 响应式设计 */
@media (max-width: 480px) {
  .timer-display {
    width: 200px;
    height: 200px;
  }
  
  .timer-circle {
    width: 180px;
    height: 180px;
  }
  
  .timer-time {
    font-size: 2.5rem;
  }
  
  .timer-controls {
    flex-direction: column;
    align-items: center;
  }
  
  .control-btn {
    width: 200px;
  }
  
  .timer-settings {
    grid-template-columns: 1fr;
  }
}

/* 动画效果 */
.pomodoro-timer.running {
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.02);
  }
  100% {
    transform: scale(1);
  }
}

/* 深色模式适配 */
@media (prefers-color-scheme: light) {
  .timer-circle {
    background: #ffffff;
  }
  
  .setting-item input {
    background: #f9f9f9;
    color: #213547;
    border-color: #e0e0e0;
  }
  
  .session-info,
  .timer-settings {
    background: #f5f5f5;
  }
  
  .mode-indicator {
    background: #f0f0f0;
    color: #213547;
  }
  
  .mode-indicator:hover {
    background: #e0e0e0;
  }
}
</style>