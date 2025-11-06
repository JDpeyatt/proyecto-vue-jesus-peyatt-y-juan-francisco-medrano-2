
<template>
  <div class="registro">
    <h2>Registro de Estudiantes</h2>
    <p>Administra el proceso de inscripción de nuevos estudiantes</p>

    <div class="action-cards">
      <div class="action-card primary" @click="nuevoRegistro">
        <div class="icon">Add</div>
        <h3>Nuevo Registro</h3>
        <p>Iniciar formulario de inscripción</p>
      </div>
      <div class="action-card secondary" @click="verPendientes">
        <div class="icon">Pending</div>
        <h3>Pendientes</h3>
        <p>12 registros en revisión</p>
      </div>
    </div>

    <div class="recent-table">
      <h3>Últimos Registros</h3>
      <table>
        <thead>
          <tr>
            <th>Estudiante</th>
            <th>Grado</th>
            <th>Fecha</th>
            <th>Estado</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="reg in registros" :key="reg.id">
            <td>{{ reg.nombre }}</td>
            <td>{{ reg.grado }}</td>
            <td>{{ reg.fecha }}</td>
            <td><span class="status" :class="reg.estado">{{ reg.estado }}</span></td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const registros = ref([
  { id: 1, nombre: 'Ana López', grado: '10°A', fecha: '05 Nov', estado: 'completado' },
  { id: 2, nombre: 'Carlos Ruiz', grado: '11°B', fecha: '04 Nov', estado: 'pendiente' },
  { id: 3, nombre: 'María Gómez', grado: '9°A', fecha: '03 Nov', estado: 'completado' },
  { id: 4, nombre: 'José Pérez', grado: '10°B', fecha: '02 Nov', estado: 'rechazado' }
])

const nuevoRegistro = () => alert('Abriendo formulario de registro...')
const verPendientes = () => alert('Mostrando 12 registros pendientes')
</script>

<style scoped>
.registro {
  font-family: 'Segoe UI', sans-serif;
  padding: 10px;
}

.registro h2 {
  color: #1a3a6e;
  margin-bottom: 8px;
  font-size: 1.8rem;
  display: flex;
  align-items: center;
  gap: 10px;
}

.registro p {
  color: #5a7ba1;
  margin-bottom: 28px;
}

.action-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
  margin-bottom: 32px;
}

.action-card {
  background: white;
  padding: 24px;
  border-radius: 16px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(26, 58, 110, 0.1);
  border: 1px solid #e1e8f0;
}

.action-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 25px rgba(26, 58, 110, 0.18);
}

.action-card.primary {
  border-left: 5px solid #4a90e2;
}

.action-card.secondary {
  border-left: 5px solid #ff9f43;
}

.action-card .icon {
  font-size: 2.5em;
  margin-bottom: 12px;
}

.action-card h3 {
  color: #1a3a6e;
  margin: 0 0 8px;
  font-size: 1.3rem;
}

.action-card p {
  margin: 0;
  color: #7a9cc0;
  font-size: 0.95rem;
}

.recent-table {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(26, 58, 110, 0.1);
}

.recent-table h3 {
  padding: 20px;
  margin: 0;
  background: #f8fbff;
  color: #1a3a6e;
  font-weight: 600;
  border-bottom: 1px solid #e1e8f0;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th {
  text-align: left;
  padding: 14px 20px;
  background: #f1f5f9;
  color: #5a7ba1;
  font-weight: 600;
  font-size: 0.9rem;
}

td {
  padding: 16px 20px;
  border-bottom: 1px solid #f0f4f8;
}

tr:hover {
  background: #f8fbff;
}

.status {
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: 600;
}

.status.completado {
  background: rgba(40, 167, 69, 0.15);
  color: #28a745;
}

.status.pendiente {
  background: rgba(255, 159, 67, 0.15);
  color: #ff9f43;
}

.status.rechazado {
  background: rgba(220, 53, 69, 0.15);
  color: #dc3545;
}
</style>
