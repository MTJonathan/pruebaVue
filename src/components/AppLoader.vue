<template>
  <div class="loader-container">
    <div class="loader"></div>
    <p>Cargando...</p>
  </div>
</template>

<script>
export default {
  name: 'AppLoader',
}
</script>
<style>
.loader-container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
.loader-container p {
  font-size: 1.5rem;
}
.loader {
  width: 70px;
  aspect-ratio: 1;
  border-radius: 50%;
  border: 8px solid lightblue;
  border-right-color: orange;
  animation: l2 1s infinite linear;
}
@keyframes l2 {
  to {
    transform: rotate(1turn);
  }
}
</style>
