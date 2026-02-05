<template>
  <table class="users-table">
    <thead>
      <tr>
        <th>#</th>
        <th>Nombre</th>
        <th>Usuario</th>
        <th>Email</th>
        <th>Teléfono</th>
        <th>Acciones</th>
      </tr>
    </thead>

    <tbody>
      <!---->
      <tr v-for="user in users" :key="user.id">
        <td>{{ user.id }}</td>
        <td>{{ user.name }}</td>
        <td>{{ user.username }}</td>
        <td>{{ user.email }}</td>
        <td>{{ user.phone }}</td>
        <td class="actions">
          <button @click="$emit('delete', user.id)">
            <DeleteIcon />
          </button>
          <button @click="$emit('edit', user)">
            <EditIcon />
          </button>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<script>
import DeleteIcon from "@/assets/svg/DeleteIcon.vue";
import EditIcon from "@/assets/svg/EditIcon.vue";

export default {
  name: "UsersTable",
  components: {
    DeleteIcon,
    EditIcon,
  },
  props: {
    users: {
      type: Array,
      required: true,
    },
  },
};
</script>

<style scoped>
.users-table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
  margin-bottom: 20px;
}

.users-table th,
.users-table td {
  border-bottom: 1.5px solid #ddd;
  padding: 10px;
  font-size: 14px;
}

.users-table .actions {
  text-align: center;
}
.users-table .actions button {
  padding: 5px 10px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  background-color: #FEC114;
}

.users-table .actions button:first-child {
  margin-right: 5px;
  background-color: #dd3645;
}
</style>
