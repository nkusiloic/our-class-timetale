<script setup>
import { ref } from 'vue'

const selectedDay = ref('Monday')

const timetable = {
  Monday: [
    { time: '09:00 - 10:00', activity: 'UI/UX', room: 'Computer Lab' },
    { time: '10:15 - 11:40', activity: 'DGV', room: 'Computer Lab' },
    { time: '11:30 - 12:20', activity: 'Math', room: 'Classroom' },
    { time: '13:30 - 15:10', activity: 'VC', room: 'Computer Lab' },
    { time: '15:30 - 16:10', activity: 'GD', room: 'computer Lab' },
    { time: '16:10 - 17:00', activity: 'Physics', room: 'computer Lab' }
  ],
  Tuesday: [
    { time: '09:00 - 10:00', activity : 'JAVA', room: 'Classroom' },
    { time: '10:15 - 11:15', activity: 'JAVA', room: 'Classroom' },
    { time: '11:30 - 12:30', activity: '___', room: 'Classroom' },
    { time: '13:30 - 14:30', activity: 'English', room: 'Classroom' },
    { time: '15:30 - 16:10', activity: 'DJF', room: 'computer Lab' },
    { time: '16:10 - 17:00', activity: 'English', room: 'computer Lab' }
  ],
  Wednesday: [
    { time: '09:00 - 10:00', activity: 'UI/UX', room: 'Computer Lab' },
    { time: '10:15 - 11:15', activity: '___', room: 'Computer Lab' },
    { time: '11:30 - 12:30', activity: 'French', room: 'Classroom' },
    { time: '13:30 - 14:30', activity: 'VC', room: 'Computer Lab' },
    { time: '15:30 - 16:10', activity: 'GD', room: 'computer Lab' },
    { time: '15:30 - 16:10', activity: '__', room: 'computer Lab' }
  ],
  Thursday: [
    { time: '09:00 - 10:00', activity: 'JAVA', room: 'Classroom' },
    { time: '10:15 - 11:15', activity: 'JAVA', room: 'Classroom' },
    { time: '11:30 - 12:30', activity: 'VC ', room: 'Computer Lab' },
    { time: '13:30 - 14:30', activity: 'Math', room: 'Classroom' },
    { time: '15:30 - 16:10', activity: 'GJF', room: 'computer Lab' },
    { time: '15:30 - 16:10', activity: '__', room: 'computer Lab' }
  ],
  Friday: [
    { time: '09:00 - 10:00', activity: 'Dgv', room: 'Computer Lab' },
    { time: '10:15 - 11:15', activity: 'french', room: 'Classroom' },
    { time: '11:30 - 5:00', activity: '___', room: 'Classroom' }
  ]
}

const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday']
</script>

<template>
  <div class="timetable-container">
    <h1>Class Timetable</h1>
    
    <div class="days-selector">
      <button
        v-for="day in days"
        :key="day"
        @click="selectedDay = day"
        :class="['day-btn', { active: selectedDay === day }]"
      >
        {{ day }}
      </button>
    </div>

    <div class="schedule-display">
      <h2>Activities for {{ selectedDay }}</h2>
      
      <div v-if="timetable[selectedDay]" class="activities-list">
        <ul>
          <li v-for="(activity, index) in timetable[selectedDay]" :key="index">
            {{ activity.time }} - {{ activity.activity }}
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<style scoped>
.timetable-container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 2.5rem;
}

h2 {
  color: #555;
  margin: 20px 0;
  font-size: 1.8rem;
  border-bottom: 3px solid #00e1ff;
  padding-bottom: 10px;
}

.days-selector {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  gap: 10px;
  margin-bottom: 30px;
}

.day-btn {
  padding: 12px 20px;
  border: 2px solid #ddd;
  background-color: #f8f9fa;
  color: #333;
  cursor: pointer;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  transition: all 0.3s ease;
}

.day-btn:hover {
  background-color: #e9ecef;
  border-color: #007bff;
  transform: translateY(-2px);
}

.day-btn.active {
  background-color: #007bff;
  color: white;
  border-color: #0056b3;
  box-shadow: 0 4px 8px rgba(0, 123, 255, 0.3);
}

.schedule-display {
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.activities-list ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.activities-list li {
  background-color: white;
  padding: 15px 20px;
  margin-bottom: 10px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  font-size: 1.1rem;
  font-weight: 600;
  color: #333;
}

@media (max-width: 600px) {
  .timetable-container {
    padding: 10px;
  }

  h1 {
    font-size: 1.8rem;
    margin-bottom: 20px;
  }

  .days-selector {
    grid-template-columns: repeat(auto-fit, minmax(90px, 1fr));
    gap: 8px;
  }

  .day-btn {
    padding: 10px 15px;
    font-size: 0.9rem;
  }

  .activity-card {
    flex-direction: column;
    gap: 10px;
    padding: 15px;
  }

  .time {
    min-width: auto;
  }
}
</style>