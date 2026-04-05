<template>
  <div class="task-manager">
    <h2>任务管理</h2>
    
    <div class="task-input">
      <input 
        type="text" 
        v-model="newTask" 
        placeholder="添加新任务..."
        @keyup.enter="addTask"
      />
      <button @click="addTask" class="add-btn">添加</button>
    </div>
    
    <div class="task-list">
      <div 
        v-for="task in tasks" 
        :key="task.id"
        class="task-item"
        :class="{ completed: task.completed }"
      >
        <div class="task-content">
          <input 
            type="checkbox" 
            v-model="task.completed"
            @change="saveTasks"
          />
          <span class="task-text">{{ task.text }}</span>
        </div>
        <div class="task-actions">
          <span class="task-pomodoros">
            {{ task.pomodoros }} 个番茄
          </span>
          <button @click="deleteTask(task.id)" class="delete-btn">删除</button>
        </div>
      </div>
    </div>
    
    <div v-if="tasks.length === 0" class="empty-state">
      暂无任务，添加一个新任务开始吧！
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

// 任务类型定义
interface Task {
  id: string
  text: string
  completed: boolean
  pomodoros: number
}

// 状态管理
const newTask = ref('')
const tasks = ref<Task[]>([])

// 方法
const addTask = () => {
  if (newTask.value.trim()) {
    const task: Task = {
      id: Date.now().toString(),
      text: newTask.value.trim(),
      completed: false,
      pomodoros: 0
    }
    tasks.value.push(task)
    newTask.value = ''
    saveTasks()
  }
}

const deleteTask = (id: string) => {
  tasks.value = tasks.value.filter(task => task.id !== id)
  saveTasks()
}

const saveTasks = () => {
  try {
    localStorage.setItem('pomodoro-tasks', JSON.stringify(tasks.value))
  } catch (error) {
    console.error('保存任务失败:', error)
  }
}

const loadTasks = () => {
  try {
    const data = localStorage.getItem('pomodoro-tasks')
    if (data) {
      tasks.value = JSON.parse(data)
    }
  } catch (error) {
    console.error('加载任务失败:', error)
  }
}

// 暴露方法给父组件
defineExpose({
  addPomodoroToTask: (taskId: string) => {
    const task = tasks.value.find(t => t.id === taskId)
    if (task) {
      task.pomodoros++
      saveTasks()
    }
  }
})

// 生命周期
onMounted(() => {
  loadTasks()
})
</script>

<style scoped>
.task-manager {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-top: 2rem;
  padding: 1.5rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
}

.task-manager h2 {
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}

.task-input {
  display: flex;
  gap: 0.5rem;
  width: 100%;
}

.task-input input {
  flex: 1;
  padding: 0.8rem;
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  background: rgba(255, 255, 255, 0.05);
  color: rgba(255, 255, 255, 0.87);
  font-size: 1rem;
}

.task-input input:focus {
  outline: none;
  border-color: #646cff;
  box-shadow: 0 0 0 2px rgba(100, 108, 255, 0.2);
}

.add-btn {
  padding: 0.8rem 1.5rem;
  border-radius: 8px;
  background: #646cff;
  color: white;
  font-weight: 600;
  transition: all 0.3s ease;
}

.add-btn:hover {
  background: #535bf2;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(100, 108, 255, 0.3);
}

.task-list {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 8px;
  transition: all 0.3s ease;
}

.task-item:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateY(-1px);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.task-item.completed {
  opacity: 0.6;
}

.task-item.completed .task-text {
  text-decoration: line-through;
}

.task-content {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  flex: 1;
}

.task-content input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.task-text {
  font-size: 1rem;
  flex: 1;
}

.task-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.task-pomodoros {
  font-size: 0.9rem;
  opacity: 0.8;
  background: rgba(255, 255, 255, 0.1);
  padding: 0.3rem 0.8rem;
  border-radius: 12px;
}

.delete-btn {
  padding: 0.4rem 0.8rem;
  border-radius: 6px;
  background: rgba(231, 76, 60, 0.2);
  color: #e74c3c;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.delete-btn:hover {
  background: rgba(231, 76, 60, 0.3);
  transform: translateY(-1px);
}

.empty-state {
  text-align: center;
  padding: 2rem;
  opacity: 0.6;
  font-style: italic;
}

/* 响应式设计 */
@media (max-width: 480px) {
  .task-input {
    flex-direction: column;
  }
  
  .task-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.8rem;
  }
  
  .task-actions {
    align-self: flex-end;
  }
}

/* 深色模式适配 */
@media (prefers-color-scheme: light) {
  .task-manager,
  .task-item,
  .task-input input {
    background: #f5f5f5;
    color: #213547;
  }
  
  .task-input input {
    border-color: #e0e0e0;
  }
  
  .task-pomodoros {
    background: #e0e0e0;
    color: #213547;
  }
  
  .delete-btn {
    background: rgba(231, 76, 60, 0.1);
    color: #c0392b;
  }
  
  .delete-btn:hover {
    background: rgba(231, 76, 60, 0.2);
  }
}
</style>