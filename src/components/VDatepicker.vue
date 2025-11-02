<script setup lang="ts">
import { ref, computed, reactive, defineModel } from 'vue';

const locales = {
  Русский: 'ru-RU',
  English: 'en-US',
  Français: 'fr-FR',
} as const;

const locale = ref<(typeof locales)[keyof typeof locales]>('ru-RU');
const selectedDate = defineModel<Date>({ default: new Date() });
const currentMonthCalendar = reactive({
  year: selectedDate.value.getFullYear(),
  month: selectedDate.value.getMonth(),
  day: selectedDate.value.getDate(),
});

const localizedMonthAndYear = computed(() =>
  new Intl.DateTimeFormat(locale.value, {
    month: 'long',
    year: 'numeric',
  }).format(
    new Date(
      currentMonthCalendar.year,
      currentMonthCalendar.month,
      currentMonthCalendar.day
    )
  )
);

function nextMonth() {
  if (currentMonthCalendar.month === 11) {
    currentMonthCalendar.month = 0;
    currentMonthCalendar.year++;
  } else currentMonthCalendar.month++;
}

function prevMonth() {
  if (currentMonthCalendar.month === 0) {
    currentMonthCalendar.month = 11;
    currentMonthCalendar.year--;
  } else currentMonthCalendar.month--;
}

function setDate(day: number) {
  selectedDate.value = new Date(
    currentMonthCalendar.year,
    currentMonthCalendar.month,
    day
  );
}

const weekDays = computed(() => {
  const formatter = new Intl.DateTimeFormat(locale.value, { weekday: 'short' });
  return [...Array(7).keys()].map((dayIndex) => {
    const date = new Date(2024, 0, 1 + dayIndex);
    return formatter.format(date);
  });
});

const dayStart = computed(() =>
  new Date(currentMonthCalendar.year, currentMonthCalendar.month, 1).getDay()
);
const daysCount = computed(() =>
  new Date(
    currentMonthCalendar.year,
    currentMonthCalendar.month + 1,
    0
  ).getDate()
);
</script>

<template>
  <h2>Календарь</h2>

  <select v-model="locale">
    <option v-for="(value, key) in locales" :key :value>{{ key }}</option>
  </select>

  <div class="calendar">
    <div class="calendar-nav">
      <button @click="prevMonth">Пред месяц</button>
      <span class="nav-date">{{ localizedMonthAndYear }}</span>
      <button @click="nextMonth">След месяц</button>
    </div>

    <div class="list">
      <ul class="weekdays">
        <li v-for="(weekDay, i) in weekDays" :key="i">
          {{ weekDay.toUpperCase() }}
        </li>
      </ul>

      <ul class="days">
        <li
          v-for="day in daysCount"
          :key="day"
          class="day"
          :style="day === 1 && { gridColumnStart: dayStart }"
          role="button"
          @click="setDate(day)"
        >
          {{ day }}
        </li>
      </ul>
    </div>

    <p>
      <b>Выбранная дата:</b>
      {{
        selectedDate.toLocaleDateString(locale, {
          day: 'numeric',
          month: 'long',
          year: 'numeric',
        })
      }}
    </p>
  </div>
</template>

<style scoped>
.calendar {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.calendar-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
}
.nav-date {
  text-transform: capitalize;
}

.list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  justify-content: center;
  align-items: center;
  gap: 12px;
}

.days {
  display: grid;
  gap: 12px;
  grid-template-columns: repeat(7, 1fr);
  justify-content: center;
  align-items: center;
}

.day {
  cursor: pointer;
}

.day:hover {
  color: green;
  background: lightgreen;
}
</style>
