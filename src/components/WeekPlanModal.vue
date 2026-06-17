<script setup lang="ts">
import { ref, computed } from 'vue'
import { useGameStore } from '../stores/gameStore'
import gameConfig from '../config/gameConfig'
import type { TimeOfDay, AppointmentType, Appointment } from '../types/game'
import {
  getTimeLabel,
  getTimeIcon,
  getWeekDayLabel,
  getWeekNumber
} from '../utils/gameUtils'

const emit = defineEmits<{
  (e: 'close'): void
}>()

const gameStore = useGameStore()

const activeTab = ref<'week' | 'upcoming' | 'history'>('week')
const selectedDay = ref<number | null>(null)
const selectedTime = ref<TimeOfDay | null>(null)
const selectedType = ref<AppointmentType | null>(null)
const selectedCharacterId = ref<string | null>(null)
const showBookingForm = ref(false)

const currentWeekStart = computed(() => {
  return Math.floor((gameStore.day - 1) / gameConfig.daysPerWeek) * gameConfig.daysPerWeek + 1
})

const currentWeekEnd = computed(() => {
  return currentWeekStart.value + gameConfig.daysPerWeek - 1
})

const weekDays = computed(() => {
  const days = []
  for (let i = currentWeekStart.value; i <= currentWeekEnd.value; i++) {
    days.push(i)
  }
  return days
})

const currentWeekNumber = computed(() => getWeekNumber(gameStore.day, gameConfig.daysPerWeek))

const completedAppointments = computed(() => {
  return gameStore.appointments.filter(a => a.completed)
    .sort((a, b) => b.day - a.day || gameConfig.timeSlots.indexOf(b.time) - gameConfig.timeSlots.indexOf(a.time))
})

function getAppointmentForCell(dayNum: number, time: TimeOfDay): Appointment | undefined {
  return gameStore.getAppointmentForSlot(dayNum, time)
}

function isSlotInPast(dayNum: number, time: TimeOfDay): boolean {
  if (dayNum < gameStore.day) return true
  if (dayNum === gameStore.day) {
    return gameConfig.timeSlots.indexOf(time) < gameConfig.timeSlots.indexOf(gameStore.timeSlot)
  }
  return false
}

function isCurrentSlot(dayNum: number, time: TimeOfDay): boolean {
  return dayNum === gameStore.day && time === gameStore.timeSlot
}

function canExecuteAppointment(appointment: Appointment): boolean {
  return appointment.day === gameStore.day && appointment.time === gameStore.timeSlot && !appointment.completed
}

function openBookingForm(dayNum: number, time: TimeOfDay) {
  if (isSlotInPast(dayNum, time)) return
  if (getAppointmentForCell(dayNum, time)) return

  selectedDay.value = dayNum
  selectedTime.value = time
  selectedType.value = null
  selectedCharacterId.value = gameStore.selectedCharacterId
  showBookingForm.value = true
}

function closeBookingForm() {
  showBookingForm.value = false
  selectedDay.value = null
  selectedTime.value = null
  selectedType.value = null
}

function confirmBooking() {
  if (!selectedDay.value || !selectedTime.value || !selectedType.value || !selectedCharacterId.value) return

  const success = gameStore.scheduleAppointment(
    selectedDay.value,
    selectedTime.value,
    selectedType.value,
    selectedCharacterId.value
  )

  if (success) {
    closeBookingForm()
  }
}

function handleCancelAppointment(appointmentId: number) {
  gameStore.cancelAppointment(appointmentId)
}

function handleExecuteAppointment(appointment: Appointment) {
  gameStore.executeAppointment(appointment)
}

function getCharacterName(characterId: string): string {
  const char = gameConfig.characters.find(c => c.id === characterId)
  return char?.name || ''
}

function getCharacterAvatar(characterId: string): string {
  const char = gameConfig.characters.find(c => c.id === characterId)
  return char?.avatar || ''
}

function getAppointmentTypeName(type: AppointmentType): string {
  const config = gameConfig.appointments.find(a => a.id === type)
  return config?.name || ''
}

function getAppointmentTypeIcon(type: AppointmentType): string {
  const config = gameConfig.appointments.find(a => a.id === type)
  return config?.icon || ''
}

function isPreferredTime(type: AppointmentType, time: TimeOfDay): boolean {
  const config = gameConfig.appointments.find(a => a.id === type)
  return config?.preferredTimes.includes(time) || false
}
</script>

<template>
  <Teleport to="body">
    <div class="modal-overlay" @click.self="emit('close')">
      <div class="modal-content week-plan-modal">
        <div class="modal-header">
          <h2>📅 周计划</h2>
          <button class="close-btn" @click="emit('close')">✕</button>
        </div>

        <div class="tab-bar">
          <button
            class="tab-btn"
            :class="{ active: activeTab === 'week' }"
            @click="activeTab = 'week'"
          >
            📋 本周安排
          </button>
          <button
            class="tab-btn"
            :class="{ active: activeTab === 'upcoming' }"
            @click="activeTab = 'upcoming'"
          >
            🔜 即将到来
          </button>
          <button
            class="tab-btn"
            :class="{ active: activeTab === 'history' }"
            @click="activeTab = 'history'"
          >
            📜 回顾
          </button>
        </div>

        <div v-if="activeTab === 'week'" class="week-view">
          <div class="week-header">
            <span class="week-label">第 {{ currentWeekNumber }} 周</span>
            <span class="week-range">第 {{ currentWeekStart }} 天 ~ 第 {{ currentWeekEnd }} 天</span>
          </div>

          <div class="week-grid">
            <div class="grid-header-row">
              <div class="grid-corner"></div>
              <div
                v-for="dayNum in weekDays"
                :key="dayNum"
                class="grid-day-header"
                :class="{ today: dayNum === gameStore.day }"
              >
                <span class="day-label">{{ getWeekDayLabel(((dayNum - 1) % 7) + 1) }}</span>
                <span class="day-number">第{{ dayNum }}天</span>
              </div>
            </div>

            <div
              v-for="time in gameConfig.timeSlots"
              :key="time"
              class="grid-time-row"
            >
              <div class="grid-time-header">
                <span class="time-icon">{{ getTimeIcon(time) }}</span>
                <span class="time-label">{{ getTimeLabel(time) }}</span>
              </div>

              <div
                v-for="dayNum in weekDays"
                :key="`${dayNum}-${time}`"
                class="grid-cell"
                :class="{
                  'in-past': isSlotInPast(dayNum, time),
                  'current-slot': isCurrentSlot(dayNum, time),
                  'has-appointment': !!getAppointmentForCell(dayNum, time),
                  'can-book': !isSlotInPast(dayNum, time) && !getAppointmentForCell(dayNum, time)
                }"
                @click="openBookingForm(dayNum, time)"
              >
                <template v-if="getAppointmentForCell(dayNum, time)">
                  <div
                    class="cell-appointment"
                    :class="{ 'can-execute': canExecuteAppointment(getAppointmentForCell(dayNum, time)!) }"
                  >
                    <span class="appt-icon">{{ getAppointmentTypeIcon(getAppointmentForCell(dayNum, time)!.type) }}</span>
                    <span class="appt-name">{{ getAppointmentTypeName(getAppointmentForCell(dayNum, time)!.type) }}</span>
                    <span class="appt-char">{{ getCharacterAvatar(getAppointmentForCell(dayNum, time)!.characterId) }}</span>
                    <button
                      v-if="canExecuteAppointment(getAppointmentForCell(dayNum, time)!)"
                      class="execute-btn"
                      @click.stop="handleExecuteAppointment(getAppointmentForCell(dayNum, time)!)"
                    >
                      赴约
                    </button>
                    <button
                      v-if="!isSlotInPast(dayNum, time) && !getAppointmentForCell(dayNum, time)!.completed"
                      class="cancel-btn"
                      @click.stop="handleCancelAppointment(getAppointmentForCell(dayNum, time)!.id)"
                    >
                      ✕
                    </button>
                  </div>
                </template>
                <template v-else-if="!isSlotInPast(dayNum, time)">
                  <span class="cell-add">+</span>
                </template>
              </div>
            </div>
          </div>
        </div>

        <div v-if="activeTab === 'upcoming'" class="upcoming-view">
          <div v-if="gameStore.upcomingAppointments.length === 0" class="empty-state">
            <span class="empty-icon">📭</span>
            <p>暂无预约行程</p>
            <p class="empty-hint">在周计划中点击空格位来预约吧！</p>
          </div>

          <div
            v-for="appt in gameStore.upcomingAppointments"
            :key="appt.id"
            class="upcoming-item"
            :class="{ 'can-execute': canExecuteAppointment(appt) }"
          >
            <div class="upcoming-left">
              <span class="upcoming-icon">{{ getAppointmentTypeIcon(appt.type) }}</span>
              <div class="upcoming-info">
                <span class="upcoming-title">{{ getAppointmentTypeName(appt.type) }}</span>
                <span class="upcoming-meta">
                  {{ getCharacterAvatar(appt.characterId) }} {{ getCharacterName(appt.characterId) }}
                  · 第{{ appt.day }}天 {{ getTimeLabel(appt.time) }}
                </span>
              </div>
            </div>
            <div class="upcoming-actions">
              <button
                v-if="canExecuteAppointment(appt)"
                class="btn btn-primary execute-btn-inline"
                @click="handleExecuteAppointment(appt)"
              >
                赴约
              </button>
              <button
                class="btn btn-secondary cancel-btn-inline"
                @click="handleCancelAppointment(appt.id)"
              >
                取消
              </button>
            </div>
          </div>
        </div>

        <div v-if="activeTab === 'history'" class="history-view">
          <div v-if="completedAppointments.length === 0" class="empty-state">
            <span class="empty-icon">📖</span>
            <p>还没有已完成的约会</p>
            <p class="empty-hint">预约并赴约后，这里会留下美好的回忆</p>
          </div>

          <div
            v-for="appt in completedAppointments"
            :key="appt.id"
            class="history-item"
          >
            <span class="history-icon">{{ getAppointmentTypeIcon(appt.type) }}</span>
            <div class="history-info">
              <span class="history-title">
                {{ getAppointmentTypeName(appt.type) }}
                <span class="history-char">{{ getCharacterAvatar(appt.characterId) }} {{ getCharacterName(appt.characterId) }}</span>
              </span>
              <span class="history-meta">第{{ appt.day }}天 {{ getTimeLabel(appt.time) }}</span>
            </div>
          </div>
        </div>

        <div v-if="showBookingForm" class="booking-overlay" @click.self="closeBookingForm">
          <div class="booking-form animate-fade-in">
            <h3 class="booking-title">预约行程</h3>
            <p class="booking-slot">
              第{{ selectedDay }}天 · {{ getTimeLabel(selectedTime!) }}
              <span v-if="isPreferredTime(selectedType!, selectedTime!)" class="preferred-badge">最佳时段</span>
            </p>

            <div class="booking-section">
              <h4 class="section-label">选择角色</h4>
              <div class="char-options">
                <div
                  v-for="char in gameStore.unlockedCharacters"
                  :key="char.id"
                  class="char-option"
                  :class="{ selected: selectedCharacterId === char.id }"
                  @click="selectedCharacterId = char.id"
                >
                  <span class="char-avatar">{{ getCharacterAvatar(char.id) }}</span>
                  <span class="char-name">{{ getCharacterName(char.id) }}</span>
                </div>
              </div>
            </div>

            <div class="booking-section">
              <h4 class="section-label">选择行程</h4>
              <div class="type-options">
                <div
                  v-for="appt in gameConfig.appointments"
                  :key="appt.id"
                  class="type-option"
                  :class="{
                    selected: selectedType === appt.id,
                    preferred: isPreferredTime(appt.id, selectedTime!),
                    disabled: gameStore.resources < appt.cost
                  }"
                  @click="gameStore.resources >= appt.cost && (selectedType = appt.id)"
                >
                  <span class="type-icon">{{ appt.icon }}</span>
                  <div class="type-info">
                    <span class="type-name">{{ appt.name }}</span>
                    <span class="type-desc">{{ appt.description }}</span>
                  </div>
                  <div class="type-meta">
                    <span class="type-cost">💰{{ appt.cost }}</span>
                    <span v-if="isPreferredTime(appt.id, selectedTime!)" class="type-preferred">⭐</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="booking-footer">
              <button class="btn btn-secondary" @click="closeBookingForm">取消</button>
              <button
                class="btn btn-primary"
                :disabled="!selectedType || !selectedCharacterId"
                @click="confirmBooking"
              >
                确认预约
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<style scoped>
.week-plan-modal {
  padding: 24px;
  max-width: 900px;
  width: 95%;
  max-height: 90vh;
  overflow-y: auto;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.modal-header h2 {
  font-size: 20px;
  font-weight: 600;
}

.close-btn {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: var(--bg-tertiary);
  font-size: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.close-btn:hover {
  background: var(--accent-light);
}

.tab-bar {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
  background: var(--bg-tertiary);
  border-radius: var(--radius-md);
  padding: 4px;
}

.tab-btn {
  flex: 1;
  padding: 10px 16px;
  border-radius: var(--radius-sm);
  font-size: 14px;
  font-weight: 500;
  background: transparent;
  color: var(--text-secondary);
}

.tab-btn.active {
  background: var(--bg-secondary);
  color: var(--accent-primary);
  box-shadow: 0 2px 8px var(--shadow-color);
}

.week-view {
  animation: fadeIn 0.3s ease-out;
}

.week-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.week-label {
  font-size: 16px;
  font-weight: 600;
  color: var(--accent-primary);
}

.week-range {
  font-size: 13px;
  color: var(--text-muted);
}

.week-grid {
  overflow-x: auto;
}

.grid-header-row {
  display: grid;
  grid-template-columns: 80px repeat(7, 1fr);
  gap: 4px;
  margin-bottom: 4px;
}

.grid-corner {
  background: transparent;
}

.grid-day-header {
  text-align: center;
  padding: 8px 4px;
  border-radius: var(--radius-sm);
  background: var(--bg-tertiary);
}

.grid-day-header.today {
  background: var(--accent-light);
  border: 1px solid var(--accent-primary);
}

.day-label {
  display: block;
  font-size: 13px;
  font-weight: 600;
}

.day-number {
  display: block;
  font-size: 11px;
  color: var(--text-muted);
}

.grid-time-row {
  display: grid;
  grid-template-columns: 80px repeat(7, 1fr);
  gap: 4px;
  margin-bottom: 4px;
}

.grid-time-header {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  padding: 8px 4px;
  border-radius: var(--radius-sm);
  background: var(--bg-tertiary);
  font-size: 12px;
}

.time-icon {
  font-size: 16px;
}

.time-label {
  font-size: 12px;
  font-weight: 500;
}

.grid-cell {
  min-height: 64px;
  padding: 6px;
  border-radius: var(--radius-sm);
  background: var(--bg-tertiary);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  position: relative;
}

.grid-cell.in-past {
  opacity: 0.5;
}

.grid-cell.current-slot {
  border: 2px solid var(--accent-primary);
  background: var(--accent-light);
}

.grid-cell.can-book {
  cursor: pointer;
}

.grid-cell.can-book:hover {
  background: var(--accent-light);
  transform: scale(1.02);
}

.cell-add {
  font-size: 20px;
  color: var(--text-muted);
  opacity: 0;
  transition: opacity 0.2s;
}

.grid-cell.can-book:hover .cell-add {
  opacity: 1;
}

.cell-appointment {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  width: 100%;
  position: relative;
}

.cell-appointment.can-execute {
  background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
  border-radius: var(--radius-sm);
  padding: 6px;
  color: white;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { box-shadow: 0 0 0 0 var(--shadow-color); }
  50% { box-shadow: 0 0 0 6px transparent; }
}

.appt-icon {
  font-size: 18px;
}

.appt-name {
  font-size: 11px;
  font-weight: 600;
}

.appt-char {
  font-size: 14px;
}

.execute-btn {
  position: absolute;
  top: -4px;
  right: -4px;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: var(--success-color);
  color: white;
  font-size: 10px;
  font-weight: 600;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2;
}

.cancel-btn {
  position: absolute;
  top: -4px;
  right: -4px;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: var(--error-color);
  color: white;
  font-size: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2;
}

.upcoming-view,
.history-view {
  animation: fadeIn 0.3s ease-out;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: var(--text-muted);
}

.empty-icon {
  font-size: 48px;
  display: block;
  margin-bottom: 12px;
}

.empty-state p {
  font-size: 15px;
  margin-bottom: 4px;
}

.empty-hint {
  font-size: 13px;
  color: var(--text-muted);
}

.upcoming-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px;
  background: var(--bg-tertiary);
  border-radius: var(--radius-md);
  margin-bottom: 10px;
  transition: all 0.2s;
}

.upcoming-item.can-execute {
  border: 2px solid var(--accent-primary);
  background: var(--accent-light);
}

.upcoming-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.upcoming-icon {
  font-size: 28px;
}

.upcoming-title {
  font-weight: 600;
  font-size: 15px;
  display: block;
}

.upcoming-meta {
  font-size: 12px;
  color: var(--text-secondary);
}

.upcoming-actions {
  display: flex;
  gap: 8px;
}

.execute-btn-inline {
  font-size: 13px;
  padding: 6px 14px;
}

.cancel-btn-inline {
  font-size: 13px;
  padding: 6px 14px;
}

.history-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  background: var(--bg-tertiary);
  border-radius: var(--radius-md);
  margin-bottom: 8px;
}

.history-icon {
  font-size: 24px;
}

.history-title {
  font-weight: 500;
  font-size: 14px;
}

.history-char {
  font-size: 13px;
  color: var(--text-secondary);
  margin-left: 6px;
}

.history-meta {
  font-size: 12px;
  color: var(--text-muted);
}

.booking-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.3);
  border-radius: var(--radius-xl);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
}

.booking-form {
  background: var(--bg-secondary);
  border-radius: var(--radius-lg);
  padding: 24px;
  width: 90%;
  max-width: 460px;
  max-height: 80vh;
  overflow-y: auto;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
}

.booking-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 8px;
}

.booking-slot {
  font-size: 14px;
  color: var(--text-secondary);
  margin-bottom: 16px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.preferred-badge {
  font-size: 11px;
  padding: 2px 8px;
  border-radius: 4px;
  background: #fef3c7;
  color: #92400e;
  font-weight: 500;
}

[data-theme='dark'] .preferred-badge {
  background: #451a03;
  color: #fbbf24;
}

.booking-section {
  margin-bottom: 16px;
}

.section-label {
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 10px;
  color: var(--text-secondary);
}

.char-options {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.char-option {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 14px;
  background: var(--bg-tertiary);
  border-radius: var(--radius-md);
  cursor: pointer;
  border: 2px solid transparent;
  transition: all 0.2s;
}

.char-option:hover {
  background: var(--accent-light);
}

.char-option.selected {
  border-color: var(--accent-primary);
  background: var(--accent-light);
}

.char-avatar {
  font-size: 20px;
}

.char-name {
  font-size: 13px;
  font-weight: 500;
}

.type-options {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.type-option {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  background: var(--bg-tertiary);
  border-radius: var(--radius-md);
  cursor: pointer;
  border: 2px solid transparent;
  transition: all 0.2s;
}

.type-option:hover:not(.disabled) {
  background: var(--accent-light);
}

.type-option.selected {
  border-color: var(--accent-primary);
  background: var(--accent-light);
}

.type-option.disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.type-option.preferred {
  background: #fffbeb;
}

[data-theme='dark'] .type-option.preferred {
  background: #451a03;
}

.type-icon {
  font-size: 24px;
  width: 32px;
  text-align: center;
}

.type-info {
  flex: 1;
}

.type-name {
  display: block;
  font-weight: 600;
  font-size: 14px;
}

.type-desc {
  display: block;
  font-size: 11px;
  color: var(--text-secondary);
}

.type-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 2px;
}

.type-cost {
  font-size: 13px;
  font-weight: 600;
  color: var(--accent-primary);
}

.type-preferred {
  font-size: 14px;
}

.booking-footer {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid var(--border-light);
}

@media (max-width: 600px) {
  .week-plan-modal {
    padding: 16px;
  }

  .grid-header-row,
  .grid-time-row {
    grid-template-columns: 60px repeat(7, minmax(60px, 1fr));
  }

  .grid-cell {
    min-height: 50px;
    padding: 4px;
  }

  .appt-name {
    font-size: 9px;
  }

  .upcoming-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
  }
}
</style>
