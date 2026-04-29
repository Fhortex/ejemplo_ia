<template>
  <div class="dni-search">
    <h2>🔍 Buscar DNI</h2>
    <div class="search-box">
      <input 
        v-model="dni" 
        type="text" 
        placeholder="Ingrese DNI (8 dígitos)"
        maxlength="8"
        @keyup.enter="searchDni"
      />
      <button @click="searchDni" :disabled="loading || dni.length !== 8">
        {{ loading ? 'Buscando...' : 'Buscar' }}
      </button>
    </div>

    <div v-if="error" class="error">{{ error }}</div>

    <div v-if="result" class="result">
      <div class="result-card">
        <div class="avatar">{{ result.nombres?.charAt(0) || '?' }}</div>
        <div class="info">
          <h3>{{ result.nombres }} {{ result.apellidoPaterno }} {{ result.apellidoMaterno }}</h3>
          <p><strong>DNI:</strong> {{ result.dni }}</p>
          <p><strong>Estado:</strong> {{ result.codigoVerificacion }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const dni = ref('')
const loading = ref(false)
const error = ref('')
const result = ref(null)

const API_URL = 'https://my.apiconsulta.dev/api/dni'
const TOKEN = '06922f498f79982b3e5a6dcb20786a62652152aafd73faf5a7aacdffd92bbd00'

async function searchDni() {
  if (dni.value.length !== 8) {
    error.value = 'Ingrese 8 dígitos'
    return
  }

  loading.value = true
  error.value = ''
  result.value = null

  try {
    const response = await fetch(API_URL, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${TOKEN}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({ dni: dni.value })
    })

    const data = await response.json()

    if (data.success && data.data) {
      result.value = data.data
    } else {
      error.value = data.message || 'Error al buscar DNI'
    }
  } catch (e) {
    error.value = 'Error de conexión'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.dni-search {
  max-width: 500px;
  margin: 40px auto;
  padding: 24px;
}

h2 {
  text-align: center;
  color: #333;
  margin-bottom: 24px;
}

.search-box {
  display: flex;
  gap: 12px;
}

.search-box input {
  flex: 1;
  padding: 14px;
  font-size: 1.1rem;
  border: 2px solid #ddd;
  border-radius: 8px;
  outline: none;
}

.search-box input:focus {
  border-color: #2e7d32;
}

.search-box button {
  padding: 14px 24px;
  background: #2e7d32;
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
}

.search-box button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.error {
  margin-top: 16px;
  padding: 12px;
  background: #ffebee;
  color: #c62828;
  border-radius: 8px;
  text-align: center;
}

.result {
  margin-top: 24px;
}

.result-card {
  display: flex;
  gap: 20px;
  padding: 24px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.avatar {
  width: 60px;
  height: 60px;
  background: #2e7d32;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: bold;
}

.info h3 {
  margin: 0 0 12px;
  color: #333;
}

.info p {
  margin: 4px 0;
  color: #666;
}
</style>