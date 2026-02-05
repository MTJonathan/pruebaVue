<template>
  <div class="backdrop" @click.self="$emit('close')">
    <div class="modal">
      <h2>{{ user ? 'Editar usuario' : 'Agregar usuario' }}</h2>

      <form @submit.prevent="submit">
        <label>
          Nombre
          <input
            v-model="form.name"
            required
          />
        </label>

        <label>
          Usuario
          <input
            v-model="form.username"
            required
          />
        </label>

        <label>
          Email
          <input
            v-model="form.email"
            type="email"
            required
          />
        </label>

        <label>
          Teléfono
          <input
            v-model="form.phone"
            required
          />
        </label>

        <div class="actions">
          <button type="submit">
            Guardar
          </button>

          <button type="button" @click="$emit('close')">
            Cancelar
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
import { reactive, watch } from 'vue'

export default {
  name: 'UserFormModal',
  props: {
    user: {
      type: Object,
      default: null
    }
  },
  setup(props, { emit }) {
    const form = reactive({
      name: '',
      username: '',
      email: '',
      phone: ''
    })

    // Precargar datos cuando es edición
    watch(
      () => props.user,
      (value) => {
        if (value) {
          Object.assign(form, value)
        } else {
          form.name = ''
          form.username = ''
          form.email = ''
          form.phone = ''
        }
      },
      { immediate: true }
    )

    const submit = () => {
      emit('save', { ...form })
    }

    return {
      form,
      submit
    }
  }
}
</script>

<style scoped>
.backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal {
  background: #fff;
  color: #000;
  width: 320px;
  padding: 20px;
  border-radius: 8px;
}

.modal h2 {
  text-align: center;
  margin-bottom: 15px;
}

label {
  display: block;
  font-size: 14px;
  margin-bottom: 10px;
}

input {
  width: 100%;
  padding: 6px;
  margin-top: 4px;
}

.actions {
  display: flex;
  justify-content: space-between;
  margin-top: 15px;
}

button {
  padding: 6px 12px;
  cursor: pointer;
}
</style>
