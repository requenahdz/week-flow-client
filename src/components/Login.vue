<script setup lang="ts">
import { ref } from 'vue'

const isRegister = ref(false)
const email = ref('')
const password = ref('')
const name = ref('')
const confirmPassword = ref('')

const handleSubmit = () => {
  console.log('Form submitted', { email: email.value, name: name.value })
}
</script>

<template>
  <div class="auth-container">
    <div class="auth-card">
      <h2>{{ isRegister ? 'Registrarse' : 'Iniciar Sesión' }}</h2>
      
      <form @submit.prevent="handleSubmit">
        <div v-if="isRegister" class="form-group">
          <label for="name">Nombre</label>
          <input 
            id="name" 
            v-model="name" 
            type="text" 
            placeholder="Ingresa tu nombre"
            required 
          />
        </div>

        <div class="form-group">
          <label for="email">Email</label>
          <input 
            id="email" 
            v-model="email" 
            type="email" 
            placeholder="correo@ejemplo.com"
            required 
          />
        </div>

        <div class="form-group">
          <label for="password">Contraseña</label>
          <input 
            id="password" 
            v-model="password" 
            type="password" 
            placeholder="••••••••"
            required 
          />
        </div>

        <div v-if="isRegister" class="form-group">
          <label for="confirmPassword">Confirmar Contraseña</label>
          <input 
            id="confirmPassword" 
            v-model="confirmPassword" 
            type="password" 
            placeholder="••••••••"
            required 
          />
        </div>

        <button type="submit" class="submit-btn">
          {{ isRegister ? 'Registrarse' : 'Iniciar Sesión' }}
        </button>
      </form>

      <p class="toggle-text">
        {{ isRegister ? '¿Ya tienes cuenta?' : '¿No tienes cuenta?' }}
        <button @click="isRegister = !isRegister" class="toggle-btn">
          {{ isRegister ? 'Iniciar Sesión' : 'Registrarse' }}
        </button>
      </p>
    </div>
  </div>
</template>

<style scoped>
.auth-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f5f5f5;
}

.auth-card {
  background: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 400px;
}

h2 {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #333;
}

.form-group {
  margin-bottom: 1rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  color: #555;
  font-weight: 500;
}

input {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}

input:focus {
  outline: none;
  border-color: #42b883;
}

.submit-btn {
  width: 100%;
  padding: 0.75rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  cursor: pointer;
  margin-top: 1rem;
}

.submit-btn:hover {
  background: #359268;
}

.toggle-text {
  text-align: center;
  margin-top: 1rem;
  color: #666;
}

.toggle-btn {
  background: none;
  border: none;
  color: #42b883;
  cursor: pointer;
  font-size: 1rem;
}
</style>