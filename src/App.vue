<template>
  <main class="container">
    <header>
      <h1>Lista de Usuarios</h1>
    </header>
    <section>
      <div></div>
      <div>
        <UserTable :users="users" @delete="deleteUser" />
        <AppLoader v-if="loading" />
      </div>
    </section>
  </main>
</template>

<script>
import { ref, onMounted } from "vue";
import { getUsers } from "./services/userServices";
import UserTable from "./components/UserTable.vue";
import AppLoader from "./components/AppLoader.vue";

export default {
  name: "App",
  components: {
    UserTable,
    AppLoader,
  },
  setup() {
    const users = ref([]);
    const loading = ref(true);

    // const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms))

    //Cargamos los usuarios al montar el componente
    onMounted(async () => {
      try {
        // await delay(3000)
        users.value = await getUsers();
      } catch (error) {
        console.error("Error al obtener usuarios", error);
      } finally {
        loading.value = false;
      }
    });

    //Funcion para eliminar un usuario
    const deleteUser = (id) => {
      if (confirm("¿Seguro que deseas eliminar este usuario?")) {
        users.value = users.value.filter((user) => user.id !== id);
      }
    };

    // 👇 ESTO ES CLAVE
    return {
      users,
      loading,
      deleteUser,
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
.container h1 {
  text-align: center;
}
</style>
