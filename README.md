# CRUD de Usuarios - Vue 3

Aplicación web desarrollada con Vue 3 que permite listar, crear, editar y eliminar usuarios,
consumiendo la API pública [jsonplaceholder](https://jsonplaceholder.typicode.com/users) y se manejan localmente en la app.
.

## Tecnologías

- Vue 3 (Composition API)
- Axios
- CSS puro

## Funcionalidades

- Listado de usuarios desde API
- Loader durante la carga de datos
- Crear y editar usuarios mediante modal
- Eliminación con confirmación
- Manejo de estado local

## Instalación

pnpm install
pnpm run serve

## Estructura del Proyecto

```text
src/
├── components/
│   ├── UserTable.vue
│   ├── UserFormModal.vue
│   └── AppLoader.vue
├── services/
│   └── userServices.js
├── App.vue
└── main.js
```

> También puede ejecutarse con npm si se prefiere.
