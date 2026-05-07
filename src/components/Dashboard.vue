<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

const currentTime = ref(new Date())
let timer: number | undefined

onMounted(() => {
  timer = setInterval(() => {
    currentTime.value = new Date()
  }, 1000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})

interface Task {
  id: number
  activity: string
  startTime: string
  endTime: string
  duration: string
}

interface Day {
  name: string
  tag: string
  tasks: Task[]
}

const weekSchedule = ref<Day[]>([
  { name: 'Lunes', tag: 'Oficina', tasks: [
    { id: 1, activity: 'Desayuno', startTime: '06:30', endTime: '07:00', duration: '30 min' },
    { id: 2, activity: 'Arreglarse', startTime: '07:00', endTime: '07:30', duration: '30 min' },
    { id: 3, activity: 'Traslado', startTime: '07:30', endTime: '08:30', duration: '1h' },
    { id: 4, activity: 'Trabajo', startTime: '08:30', endTime: '13:30', duration: '5h' },
    { id: 5, activity: 'Comida', startTime: '13:30', endTime: '14:30', duration: '1h' },
    { id: 6, activity: 'Trabajo', startTime: '14:30', endTime: '18:00', duration: '3h 30m' },
    { id: 7, activity: 'Traslado regreso', startTime: '18:00', endTime: '19:00', duration: '1h' },
    { id: 8, activity: 'Gym', startTime: '19:00', endTime: '20:30', duration: '1h 30m' },
    { id: 9, activity: 'Cena', startTime: '20:30', endTime: '21:30', duration: '1h' },
    { id: 10, activity: 'Planear', startTime: '21:30', endTime: '22:00', duration: '30min' },
    { id: 11, activity: 'Bañarme', startTime: '22:00', endTime: '22:30', duration: '30min' },
  ]},
  { name: 'Martes', tag: 'Home Office', tasks: [
    { id: 1, activity: 'Desayuno', startTime: '06:30', endTime: '07:00', duration: '30 min' },
    { id: 2, activity: 'Negocio', startTime: '07:00', endTime: '08:30', duration: '1h 30m' },
    { id: 3, activity: 'Trabajo', startTime: '08:30', endTime: '13:00', duration: '4h 30m' },
    { id: 4, activity: 'Hacer comida + comer', startTime: '13:00', endTime: '14:00', duration: '1h' },
    { id: 5, activity: 'Trabajo', startTime: '14:00', endTime: '18:00', duration: '4h' },
    { id: 6, activity: 'Gym', startTime: '18:30', endTime: '19:30', duration: '1h' },
    { id: 7, activity: 'Cena', startTime: '20:00', endTime: '20:40', duration: '40 min' },
    { id: 8, activity: 'Estudio / inglés', startTime: '20:40', endTime: '21:40', duration: '1h' },
  ]},
  { name: 'Miércoles', tag: 'Oficina', tasks: [
    { id: 1, activity: 'Desayuno', startTime: '06:45', endTime: '07:15', duration: '30 min' },
    { id: 2, activity: 'Prepararte / salida', startTime: '07:15', endTime: '07:30', duration: '15 min' },
    { id: 3, activity: 'Traslado + inglés', startTime: '07:30', endTime: '08:30', duration: '1h' },
    { id: 4, activity: 'Trabajo', startTime: '08:30', endTime: '13:30', duration: '5h' },
    { id: 5, activity: 'Comida', startTime: '13:30', endTime: '14:30', duration: '1h' },
    { id: 6, activity: 'Trabajo', startTime: '14:30', endTime: '18:00', duration: '3h 30m' },
    { id: 7, activity: 'Traslado regreso', startTime: '18:00', endTime: '19:00', duration: '1h' },
    { id: 8, activity: 'Cena', startTime: '19:30', endTime: '20:15', duration: '45 min' },
    { id: 9, activity: 'Gym', startTime: '20:15', endTime: '21:15', duration: '1h' },
    { id: 10, activity: 'Descanso', startTime: '21:30', endTime: '22:30', duration: '1h' },
  ]},
  { name: 'Jueves', tag: 'Oficina + Programación', tasks: [
    { id: 1, activity: 'Desayuno', startTime: '06:45', endTime: '07:15', duration: '30 min' },
    { id: 2, activity: 'Prepararte / salida', startTime: '07:15', endTime: '07:30', duration: '15 min' },
    { id: 3, activity: 'Traslado + inglés', startTime: '07:30', endTime: '08:30', duration: '1h' },
    { id: 4, activity: 'Trabajo', startTime: '08:30', endTime: '13:30', duration: '5h' },
    { id: 5, activity: 'Comida', startTime: '13:30', endTime: '14:30', duration: '1h' },
    { id: 6, activity: 'Trabajo', startTime: '14:30', endTime: '18:00', duration: '3h 30m' },
    { id: 7, activity: 'Traslado regreso', startTime: '18:00', endTime: '19:00', duration: '1h' },
    { id: 8, activity: 'Cena', startTime: '19:30', endTime: '20:10', duration: '40 min' },
    { id: 9, activity: 'Programación', startTime: '20:10', endTime: '21:10', duration: '1h' },
    { id: 10, activity: 'Descanso', startTime: '21:10', endTime: '22:30', duration: '1h 20m' },
  ]},
  { name: 'Viernes', tag: 'Home Office + Social', tasks: [
    { id: 1, activity: 'Desayuno', startTime: '06:45', endTime: '07:15', duration: '30 min' },
    { id: 2, activity: 'Programación', startTime: '07:15', endTime: '08:15', duration: '1h' },
    { id: 3, activity: 'Trabajo', startTime: '08:30', endTime: '13:00', duration: '4h 30m' },
    { id: 4, activity: 'Hacer comida + comer', startTime: '13:00', endTime: '14:00', duration: '1h' },
    { id: 5, activity: 'Trabajo', startTime: '14:00', endTime: '18:00', duration: '4h' },
    { id: 6, activity: 'Cena', startTime: '18:30', endTime: '19:15', duration: '45 min' },
    { id: 7, activity: 'Social', startTime: '20:00', endTime: '23:00', duration: '3h' },
  ]},
  { name: 'Sábado', tag: 'Maestría + Súper', tasks: [
    { id: 1, activity: 'Desayuno', startTime: '07:00', endTime: '07:40', duration: '40 min' },
    { id: 2, activity: 'Maestría', startTime: '08:00', endTime: '15:00', duration: '7h' },
    { id: 3, activity: 'Comida', startTime: '15:00', endTime: '16:00', duration: '1h' },
    { id: 4, activity: 'Súper / mandado', startTime: '16:30', endTime: '18:00', duration: '1h 30m' },
    { id: 5, activity: 'Descanso', startTime: '18:30', endTime: '19:30', duration: '1h' },
    { id: 6, activity: 'Social', startTime: '20:00', endTime: '23:00', duration: '3h' },
  ]},
  { name: 'Domingo', tag: 'Reset semanal', tasks: [
    { id: 1, activity: 'Desayuno', startTime: '08:30', endTime: '09:15', duration: '45 min' },
    { id: 2, activity: 'Limpieza', startTime: '09:30', endTime: '11:00', duration: '1h 30m' },
    { id: 3, activity: 'Súper (opcional)', startTime: '11:00', endTime: '12:00', duration: '1h' },
    { id: 4, activity: 'Comida', startTime: '13:30', endTime: '14:30', duration: '1h' },
    { id: 5, activity: 'Estudio', startTime: '16:00', endTime: '17:30', duration: '1h 30m' },
    { id: 6, activity: 'Planeación', startTime: '18:00', endTime: '19:00', duration: '1h' },
    { id: 7, activity: 'Cena', startTime: '20:00', endTime: '20:40', duration: '40 min' },
  ]}
])

const dayNames = ['Domingo', 'Lunes', 'Martes', 'Miércoles', 'Jueves', 'Viernes', 'Sábado']
const currentDayName = dayNames[currentTime.value.getDay()]

const selectedDayIndex = ref(weekSchedule.value.findIndex(d => d.name === currentDayName))
const selectedDay = computed(() => weekSchedule.value[selectedDayIndex.value])

const formatTime = (date: Date) => date.toLocaleTimeString('es-ES', { hour: '2-digit', minute: '2-digit' })

const getCurrentTimeInMinutes = () => currentTime.value.getHours() * 60 + currentTime.value.getMinutes()

const findTaskInSelectedDay = computed(() => {
  if (!selectedDay.value) return null
  const currentMinutes = getCurrentTimeInMinutes()
  for (const task of selectedDay.value.tasks) {
    const [startH, startM] = task.startTime.split(':').map(Number)
    const [endH, endM] = task.endTime.split(':').map(Number)
    const startMinutes = startH * 60 + startM
    const endMinutes = endH * 60 + endM
    if (currentMinutes >= startMinutes && currentMinutes < endMinutes) return task
  }
  return null
})

const currentTaskProgress = computed(() => {
  const task = findTaskInSelectedDay.value
  if (!task) return 0
  const currentMinutes = getCurrentTimeInMinutes()
  const [startH, startM] = task.startTime.split(':').map(Number)
  const [endH, endM] = task.endTime.split(':').map(Number)
  const startMinutes = startH * 60 + startM
  const endMinutes = endH * 60 + endM
  const totalDuration = endMinutes - startMinutes
  const elapsed = currentMinutes - startMinutes
  return Math.min(100, Math.max(0, (elapsed / totalDuration) * 100))
})

const remainingTime = computed(() => {
  const task = findTaskInSelectedDay.value
  if (!task) return ''
  const currentMinutes = getCurrentTimeInMinutes()
  const [endH, endM] = task.endTime.split(':').map(Number)
  const endMinutes = endH * 60 + endM
  const remaining = endMinutes - currentMinutes
  
  if (remaining <= 0) return 'Finalizado'
  
  const hours = Math.floor(remaining / 60)
  const mins = remaining % 60
  
  if (hours > 0) {
    return `${hours}h ${mins}min`
  }
  return `${mins}min`
})

const prevDay = () => {
  selectedDayIndex.value = selectedDayIndex.value > 0 ? selectedDayIndex.value - 1 : weekSchedule.value.length - 1
}

const nextDay = () => {
  selectedDayIndex.value = selectedDayIndex.value < weekSchedule.value.length - 1 ? selectedDayIndex.value + 1 : 0
}

const goToToday = () => {
  selectedDayIndex.value = weekSchedule.value.findIndex(d => d.name === currentDayName)
}

const getDayColor = (index: number) => {
  const colors = [
    { primary: '#6366f1', light: '#e0e7ff', gradient: 'linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%)' },
    { primary: '#ec4899', light: '#fce7f3', gradient: 'linear-gradient(135deg, #ec4899 0%, #f472b6 100%)' },
    { primary: '#f59e0b', light: '#fef3c7', gradient: 'linear-gradient(135deg, #f59e0b 0%, #fbbf24 100%)' },
    { primary: '#10b981', light: '#d1fae5', gradient: 'linear-gradient(135deg, #10b981 0%, #34d399 100%)' },
    { primary: '#3b82f6', light: '#dbeafe', gradient: 'linear-gradient(135deg, #3b82f6 0%, #60a5fa 100%)' },
    { primary: '#8b5cf6', light: '#ede9fe', gradient: 'linear-gradient(135deg, #8b5cf6 0%, #a78bfa 100%)' },
    { primary: '#ef4444', light: '#fee2e2', gradient: 'linear-gradient(135deg, #ef4444 0%, #f87171 100%)' },
  ]
  return colors[index % colors.length]
}
</script>

<template>
  <div class="app">
    <div class="container">
      <header class="header">
        <div class="header-content">
          <div class="brand">
            <div class="logo">
              <svg width="32" height="32" viewBox="0 0 32 32" fill="none">
                <rect width="32" height="32" rx="10" fill="url(#logoGrad)"/>
                <path d="M10 16L14 20L22 12" stroke="white" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
                <defs>
                  <linearGradient id="logoGrad" x1="0" y1="0" x2="32" y2="32">
                    <stop stop-color="#6366f1"/>
                    <stop offset="1" stop-color="#ec4899"/>
                  </linearGradient>
                </defs>
              </svg>
            </div>
            <div class="brand-text">
              <h1>Agenda</h1>
              <span class="today-label">{{ currentDayName }}</span>
            </div>
          </div>
          <div class="clock-display">
            <span class="time">{{ formatTime(currentTime) }}</span>
          </div>
        </div>
      </header>

      <nav class="week-bar">
        <button 
          v-for="(day, index) in weekSchedule" 
          :key="day.name"
          class="day-chip"
          :class="{ active: index === selectedDayIndex, today: day.name === currentDayName }"
          :style="{ '--primary': getDayColor(index).primary, '--light': getDayColor(index).light }"
          @click="selectedDayIndex = index"
        >
          <span class="chip-dot" :style="{ background: getDayColor(index).primary }"></span>
          <span class="chip-label">{{ day.name }}</span>
        </button>
      </nav>

      <main class="content">
        <section class="schedule-panel">
          <div class="panel-header">
            <div class="day-title">
              <h2>{{ selectedDay?.name }}</h2>
              <span class="day-subtitle">{{ selectedDay?.tag }}</span>
            </div>
            <button v-if="selectedDay?.name !== currentDayName" class="today-btn" @click="goToToday">
              <span>Hoy</span>
            </button>
          </div>

          <div 
            class="active-card"
            v-if="findTaskInSelectedDay && selectedDay?.name === currentDayName"
            :style="{ '--card-grad': getDayColor(selectedDayIndex).gradient }"
          >
            <div class="active-inner">
              <div class="active-header">
                <span class="live-dot"></span>
                <span class="live-label">En progreso</span>
              </div>
              <h3>{{ findTaskInSelectedDay.activity }}</h3>
              <div class="active-footer">
                <span class="time-range">{{ findTaskInSelectedDay.startTime }} - {{ findTaskInSelectedDay.endTime }}</span>
                <span class="remaining-time">{{ remainingTime }} restante</span>
              </div>
              <div class="progress-bar">
                <div class="progress-fill" :style="{ width: currentTaskProgress + '%' }"></div>
              </div>
            </div>
          </div>

          <div class="tasks-list">
            <div 
              v-for="task in selectedDay?.tasks" 
              :key="task.id"
              class="task-item"
              :class="{ active: selectedDay?.name === currentDayName && findTaskInSelectedDay?.id === task.id }"
              :style="{ '--primary': getDayColor(selectedDayIndex).primary }"
            >
              <span class="item-time">{{ task.startTime }}</span>
              <span class="item-name">{{ task.activity }}</span>
              <span class="item-duration">{{ task.duration }}</span>
            </div>
          </div>
        </section>
      </main>

      <div class="floating-nav">
        <button class="nav-btn" @click="prevDay">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M15 18l-6-6 6-6"/>
          </svg>
        </button>
        <button class="nav-btn" @click="nextDay">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M9 18l6-6-6-6"/>
          </svg>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.app {
  min-height: 100vh;
  background: #0f0f12;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 80px;
}

.header {
  margin-bottom: 32px;
}

.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
}

.logo {
  display: flex;
}

.brand-text h1 {
  font-size: 28px;
  font-weight: 700;
  background: linear-gradient(135deg, #fff 0%, #a1a1aa 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.today-label {
  display: block;
  font-size: 13px;
  color: #71717a;
  margin-top: 2px;
}

.clock-display {
  padding: 14px 24px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 16px;
}

.clock-display .time {
  font-size: 24px;
  font-weight: 600;
  color: #fafafa;
}

.week-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 32px;
  overflow-x: auto;
  padding-bottom: 8px;
}

.day-chip {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 14px 20px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 14px;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  white-space: nowrap;
}

.day-chip:hover {
  background: rgba(255, 255, 255, 0.08);
  transform: translateY(-2px);
}

.day-chip.active {
  background: var(--primary);
  border-color: var(--primary);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
}

.day-chip.active .chip-label {
  color: white;
}

.day-chip.active .chip-dot {
  background: white !important;
}

.day-chip.today {
  border-color: var(--primary);
}

.chip-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}

.chip-label {
  font-size: 14px;
  font-weight: 500;
  color: #a1a1aa;
}

.content {
  flex: 1;
  display: flex;
}

.schedule-panel {
  flex: 1;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 28px;
  padding: 40px;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 28px;
}

.day-title h2 {
  font-size: 36px;
  font-weight: 700;
  color: #fafafa;
  margin-bottom: 6px;
}

.day-subtitle {
  font-size: 15px;
  color: #71717a;
}

.today-btn {
  padding: 12px 20px;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  border: none;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 600;
  color: white;
  cursor: pointer;
  box-shadow: 0 6px 20px rgba(99, 102, 241, 0.35);
  transition: all 0.2s;
}

.today-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 28px rgba(99, 102, 241, 0.45);
}

.active-card {
  background: var(--card-grad);
  border-radius: 20px;
  padding: 28px;
  margin-bottom: 24px;
  position: relative;
  overflow: hidden;
}

.active-card::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -20%;
  width: 140%;
  height: 200%;
  background: radial-gradient(circle, rgba(255,255,255,0.15) 0%, transparent 60%);
}

.active-inner {
  position: relative;
  z-index: 1;
}

.active-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 12px;
}

.live-dot {
  width: 10px;
  height: 10px;
  background: #22c55e;
  border-radius: 50%;
  animation: pulse 1.5s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.live-label {
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: rgba(255, 255, 255, 0.8);
}

.active-card h3 {
  font-size: 30px;
  font-weight: 600;
  color: white;
  margin-bottom: 14px;
}

.active-footer {
  display: flex;
  align-items: center;
  gap: 16px;
}

.time-range {
  font-size: 15px;
  color: rgba(255, 255, 255, 0.8);
}

.remaining-time {
  padding: 6px 14px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 20px;
  font-size: 13px;
  font-weight: 600;
  color: white;
}

.progress-bar {
  margin-top: 16px;
  height: 6px;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 6px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: white;
  border-radius: 6px;
  transition: width 1s linear;
}

.tasks-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.task-item {
  display: flex;
  align-items: center;
  padding: 18px 20px;
  background: rgba(255, 255, 255, 0.02);
  border-radius: 16px;
  transition: all 0.2s;
  border: 1px solid transparent;
}

.task-item:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(255, 255, 255, 0.08);
}

.task-item.active {
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.12), rgba(139, 92, 246, 0.08));
  border-color: rgba(99, 102, 241, 0.25);
}

.item-time {
  width: 60px;
  font-size: 15px;
  font-weight: 600;
  color: #6366f1;
}

.item-name {
  flex: 1;
  font-size: 16px;
  font-weight: 500;
  color: #e4e4e7;
}

.item-duration {
  font-size: 14px;
  color: #71717a;
}

.floating-nav {
  position: fixed;
  bottom: 32px;
  right: 32px;
  display: flex;
  gap: 12px;
}

.nav-btn {
  width: 56px;
  height: 56px;
  border-radius: 18px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  background: rgba(255, 255, 255, 0.05);
  color: #a1a1aa;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
}

.nav-btn:hover {
  background: #6366f1;
  color: white;
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(99, 102, 241, 0.35);
}

@media (max-width: 768px) {
  .container {
    padding: 20px;
  }
  
  .header-content {
    flex-direction: column;
    gap: 16px;
    align-items: flex-start;
  }
  
  .clock-display {
    align-self: flex-end;
  }
  
  .week-bar {
    padding-bottom: 12px;
  }
  
  .schedule-panel {
    padding: 20px;
  }
  
  .panel-header {
    flex-direction: column;
    gap: 16px;
  }
  
  .day-title h2 {
    font-size: 28px;
  }
  
  .floating-nav {
    bottom: 20px;
    right: 20px;
  }
}
</style>