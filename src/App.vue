<script setup>
/*
Nombre: Erick Guadalupe Gómez Cortéz
Fecha: 28/05/2026
*/
// Importamos herramientas de Vue.
// ref nos ayuda a guardar datos que cambian en la pantalla.
// computed nos ayuda a acomodar la lista.
// onMounted sirve para cargar datos cuando abre la página.
import { ref, computed, onMounted } from 'vue'

// Aquí se guarda lo que escribe el usuario en el campo de texto.
const nuevaTarea = ref('')

// Aquí se guarda el texto cuando el usuario edita una tarea.
const textoEditado = ref('')

// Aquí se guarda el id de la tarea que se está editando.
// Si no hay ninguna tarea editándose, queda en null.
const tareaEditando = ref(null)

// Esta es la lista principal de tareas.
// Al inicio está vacía, pero después se llena con lo guardado en el navegador.
const tareas = ref([])

// Esta función guarda las tareas en el navegador.
// Así, aunque se cierre la página, las tareas no se pierden.
const guardarTareas = () => {
  localStorage.setItem('tareas', JSON.stringify(tareas.value))
}

// Esta función carga las tareas guardadas en el navegador.
const cargarTareas = () => {
  const tareasGuardadas = localStorage.getItem('tareas')

  // Si ya había tareas guardadas, las pasamos otra vez a la lista.
  if (tareasGuardadas) {
    tareas.value = JSON.parse(tareasGuardadas)
  }
}

// Esta función agrega una nueva tarea.
// Esto representa la parte de CREATE del CRUD.
const agregarTarea = () => {
  // Si el campo está vacío, no se agrega nada.
  if (nuevaTarea.value.trim() === '') {
    alert('Escribe una tarea primero')
    return
  }

  // Agregamos una nueva tarea a la lista.
  tareas.value.push({
    id: Date.now(),
    texto: nuevaTarea.value,
    completada: false,
  })

  // Limpiamos el campo de texto.
  nuevaTarea.value = ''

  // Guardamos el cambio.
  guardarTareas()
}

// Esta función marca una tarea como terminada o pendiente.
// Esto representa una parte de UPDATE del CRUD.
const cambiarEstado = (tarea) => {
  tarea.completada = !tarea.completada
  guardarTareas()
}

// Esta función prepara una tarea para editarla.
const iniciarEdicion = (tarea) => {
  tareaEditando.value = tarea.id
  textoEditado.value = tarea.texto
}

// Esta función guarda el nuevo texto de la tarea editada.
// Esto también forma parte de UPDATE del CRUD.
const guardarEdicion = (tarea) => {
  if (textoEditado.value.trim() === '') {
    alert('La tarea no puede quedar vacía')
    return
  }

  tarea.texto = textoEditado.value
  tareaEditando.value = null
  textoEditado.value = ''

  guardarTareas()
}

// Esta función cancela la edición.
const cancelarEdicion = () => {
  tareaEditando.value = null
  textoEditado.value = ''
}

// Esta función elimina una tarea.
// Esto representa la parte de DELETE del CRUD.
const eliminarTarea = (id) => {
  tareas.value = tareas.value.filter((tarea) => tarea.id !== id)
  guardarTareas()
}

// Esta lista acomoda las tareas.
// Primero muestra las pendientes y al final las terminadas.
const tareasOrdenadas = computed(() => {
  return [...tareas.value].sort((a, b) => {
    return a.completada - b.completada
  })
})

// Cuando se abre la página, se cargan las tareas guardadas.
onMounted(() => {
  cargarTareas()
})
</script>

<template>
  <main class="contenedor">
    <section class="tarjeta">
      <h1>Todo List con Vue</h1>

      <p class="descripcion">
        CRUD sencillo de tareas: agregar, ver, editar, marcar como terminada y eliminar.
      </p>

      <!-- Aquí el usuario escribe una nueva tarea -->
      <div class="formulario">
        <input v-model="nuevaTarea" type="text" placeholder="Escribe una tarea" @keyup.enter="agregarTarea" />

        <button @click="agregarTarea">
          Agregar
        </button>
      </div>

      <!-- Mensaje que aparece si no hay tareas -->
      <p v-if="tareas.length === 0" class="mensaje">
        Todavía no hay tareas agregadas.
      </p>

      <!-- Aquí se muestran las tareas -->
      <ul v-else class="lista">
        <li v-for="tarea in tareasOrdenadas" :key="tarea.id" class="tarea">
          <!-- Esta parte aparece cuando NO se está editando -->
          <div v-if="tareaEditando !== tarea.id" class="contenido-tarea">
            <label class="texto-tarea">
              <input type="checkbox" :checked="tarea.completada" @change="cambiarEstado(tarea)" />

              <span :class="{ terminada: tarea.completada }">
                {{ tarea.texto }}
              </span>
            </label>

            <div class="acciones">
              <button class="editar" @click="iniciarEdicion(tarea)">
                Editar
              </button>

              <button class="eliminar" @click="eliminarTarea(tarea.id)">
                Eliminar
              </button>
            </div>
          </div>

          <!-- Esta parte aparece cuando SÍ se está editando -->
          <div v-else class="editar-tarea">
            <input v-model="textoEditado" type="text" @keyup.enter="guardarEdicion(tarea)" />

            <button @click="guardarEdicion(tarea)">
              Guardar
            </button>

            <button class="cancelar" @click="cancelarEdicion">
              Cancelar
            </button>
          </div>
        </li>
      </ul>
    </section>
  </main>
</template>

<style scoped>
/* Estilo general de la página */
.contenedor {
  min-height: 100vh;
  background: #f0f2f5;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 40px 15px;
  font-family: Arial, sans-serif;
}

/* Caja principal */
.tarjeta {
  width: 100%;
  max-width: 650px;
  background: white;
  padding: 25px;
  border-radius: 14px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.12);
}

/* Título */
h1 {
  margin: 0;
  text-align: center;
  color: #2c3e50;
}

/* Texto pequeño debajo del título */
.descripcion {
  text-align: center;
  color: #666;
  margin-bottom: 25px;
}

/* Parte donde se escribe la tarea */
.formulario {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

/* Campos de texto */
input[type='text'] {
  flex: 1;
  padding: 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 15px;
}

/* Botones generales */
button {
  padding: 10px 14px;
  border: none;
  border-radius: 8px;
  background: #42b883;
  color: white;
  cursor: pointer;
  font-weight: bold;
}

/* Efecto al pasar el mouse */
button:hover {
  opacity: 0.9;
}

/* Mensaje cuando no hay tareas */
.mensaje {
  text-align: center;
  color: #777;
}

/* Lista de tareas */
.lista {
  list-style: none;
  padding: 0;
  margin: 0;
}

/* Cada tarea */
.tarea {
  background: #f9f9f9;
  margin-bottom: 12px;
  padding: 14px;
  border-radius: 10px;
  border: 1px solid #ddd;
}

/* Contenido de cada tarea */
.contenido-tarea {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}

/* Texto de la tarea */
.texto-tarea {
  display: flex;
  align-items: center;
  gap: 10px;
}

/* Cuando una tarea ya está terminada */
.terminada {
  text-decoration: line-through;
  color: #777;
}

/* Botones de editar y eliminar */
.acciones {
  display: flex;
  gap: 8px;
}

/* Botón editar */
.editar {
  background: #3498db;
}

/* Botón eliminar */
.eliminar {
  background: #e74c3c;
}

/* Parte de edición */
.editar-tarea {
  display: flex;
  gap: 8px;
}

/* Botón cancelar */
.cancelar {
  background: #777;
}

/* Adaptación para celular */
@media (max-width: 600px) {

  .formulario,
  .contenido-tarea,
  .editar-tarea {
    flex-direction: column;
    align-items: stretch;
  }
}
</style>
