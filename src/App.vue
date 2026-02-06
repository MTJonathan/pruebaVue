<template>
  <main class="container">
    <section class="users-list">
      <header>
        <h1>Lista de Usuarios</h1>
        <input
          type="text"
          v-model="searchQuery"
          placeholder="Buscar (usuario, username o email)..."
          class="search-input"
        />

        <div class="header-actions">
          <span>Total de usuarios: {{ users.length }}</span>
          <button @click="openCreate">Agregar Usuario</button>
        </div>
      </header>
      <UserTable :users="filteredUsers" @delete="deleteUser" @edit="openEdit" />
      <AppLoader v-if="loading" />
    </section>
  </main>

  <UserFormModal
    v-if="showModal"
    :user="selectedUser"
    @save="saveUser"
    @close="closeModal"
  />
</template>

<script>
import { ref, onMounted, computed } from "vue";
import { getUsers } from "./services/userServices";
import UserTable from "./components/UserTable.vue";
import AppLoader from "./components/AppLoader.vue";
import UserFormModal from "./components/UserFormModal.vue";

export default {
  name: "App",
  components: {
    UserTable,
    AppLoader,
    UserFormModal,
  },
  setup() {
    const users = ref([]);
    const loading = ref(true);

    const showModal = ref(false);
    const selectedUser = ref(null);

    const searchQuery = ref('');

    const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms))

    //Cargamos los usuarios al montar el componente
    onMounted(async () => {
      try {
        await delay(3000)
        users.value = await getUsers();
      } catch (error) {
        console.error("Error al obtener usuarios", error);
      } finally {
        loading.value = false;
      }
    });

    //Filtrar usuarios por nombre, username o email
    const filteredUsers = computed(() => {
      if (!searchQuery.value) return users.value;
      return users.value.filter(
        (user) =>
          user.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
          user.username
            .toLowerCase()
            .includes(searchQuery.value.toLowerCase()) ||
          user.email.toLowerCase().includes(searchQuery.value.toLowerCase()),
      );
    });

    //Funcion para eliminar un usuario
    const deleteUser = (id) => {
      if (confirm("¿Seguro que deseas eliminar este usuario?")) {
        users.value = users.value.filter((user) => user.id !== id);
      }
    };

    // Abrir modal para crear
    const openCreate = () => {
      selectedUser.value = null;
      showModal.value = true;
    };

    // Abrir modal para editar
    const openEdit = (user) => {
      selectedUser.value = user;
      showModal.value = true;
    };

    // Cerrar modal
    const closeModal = () => {
      showModal.value = false;
    };

    // Guardar (crear o editar)
    const saveUser = (data) => {
      if (selectedUser.value) {
        // EDITAR
        const index = users.value.findIndex(
          (u) => u.id === selectedUser.value.id,
        );
        users.value[index] = {
          ...selectedUser.value,
          ...data,
        };
      } else {
        // CREAR
        const newId =
          users.value.length > 0
            ? Math.max(...users.value.map((u) => u.id)) + 1
            : 1;

        users.value.push({
          id: newId,
          ...data,
        });
      }

      closeModal();
    };

    // 👇 ESTO ES CLAVE
    return {
      users,
      loading,
      deleteUser,
      openCreate,
      openEdit,
      closeModal,
      saveUser,
      showModal,
      selectedUser,
      searchQuery,
      filteredUsers,
    };
  },
};
</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 0;
}
#app {
  min-height: 100vh;
  font-family: Arial, sans-serif;
}
.container {
  padding: 20px;
}

.users-list header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 2px solid #e1f7e9;
}

.users-list .header-actions {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}
.users-list .header-actions button {
  background-color: #07c046;
  border: none;
  color: white;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
}
.search-input {
  padding: 6px 10px;
  border-radius: 4px;
  border: 1px solid #ccc;
  margin-bottom: 10px;
  width: 500px;
  outline: none;
}
</style>
