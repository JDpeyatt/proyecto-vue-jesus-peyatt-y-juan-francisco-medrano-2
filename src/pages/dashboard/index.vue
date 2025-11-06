

<template>
  <div class="overview">
    <h2>🎓 Dashboard Institucional</h2>
    <p>Bienvenido al panel de control de la institución educativa</p>
    
    <div class="stats-grid">
      <div 
        v-for="stat in stats" 
        :key="stat.label"
        class="stat-card"
      >
        <div class="stat-icon">{{ stat.icon }}</div>
        <div class="stat-label">{{ stat.label }}</div>
        <div class="stat-value">{{ stat.value }}</div>
        <div class="stat-trend" :class="stat.trend">{{ stat.change }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const stats = ref([
  { icon: '👨‍🎓', label: 'Estudiantes Matriculados', value: '1,234', trend: 'up', change: '+12%' },
  { icon: '📚', label: 'Asignaturas Activas', value: '89', trend: 'up', change: '+5' },
  { icon: '🎫', label: 'Matrículas Pendientes', value: '23', trend: 'down', change: '-8' },
  { icon: '📅', label: 'Eventos Próximos', value: '7', trend: 'neutral', change: '—' }
])
</script>

<style scoped>
.overview {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.overview h2 {
  color: #1a3a6e;
  margin-bottom: 8px;
  font-size: 1.8rem;
  display: flex;
  align-items: center;
  gap: 10px;
}

.overview p {
  color: #5a7ba1;
  margin-bottom: 32px;
  font-size: 1.05rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 22px;
}

.stat-card {
  background: linear-gradient(135deg, #ffffff, #f0f4f8);
  padding: 28px 20px;
  border-radius: 16px;
  text-align: center;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(26, 58, 110, 0.08);
  position: relative;
  overflow: hidden;
  border: 1px solid #e1e8f0;
}

.stat-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 4px;
  background: linear-gradient(90deg, #4a90e2, #667eea);
}

.stat-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 25px rgba(26, 58, 110, 0.15);
}

.stat-icon {
  font-size: 3.2em;
  margin-bottom: 12px;
  filter: drop-shadow(0 2px 4px rgba(0,0,0,0.1));
}

.stat-label {
  font-size: 0.95em;
  color: #5a7ba1;
  margin-bottom: 6px;
  font-weight: 500;
}

.stat-value {
  font-size: 2.1em;
  font-weight: 700;
  color: #1a3a6e;
  margin-bottom: 4px;
}

.stat-trend {
  font-size: 0.85em;
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 12px;
  display: inline-block;
}

.stat-trend.up {
  color: #28a745;
  background: rgba(40, 167, 69, 0.15);
}

.stat-trend.down {
  color: #dc3545;
  background: rgba(220, 53, 69, 0.15);
}

.stat-trend.neutral {
  color: #6c757d;
  background: rgba(108, 117, 125, 0.15);
}
</style>



