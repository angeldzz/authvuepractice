<template>
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
    <div class="container-fluid">
        <a class="navbar-brand" href="#">Mi App</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav ms-auto">
                <li class="nav-item">
                    <router-link to="/" class="nav-link">Home</router-link>
                </li>
                <li class="nav-item">
                    <router-link to="/subordinados" class="nav-link btn btn-primary">Subordinados</router-link>
                </li>
                <li class="nav-item">
                    <router-link to="/perfil" class="nav-link btn btn-primary">Perfil</router-link>
                </li>
                <li class="nav-item">
                    <router-link to="/login" class="nav-link btn btn-primary">Login</router-link>
                </li>
            </ul>
        </div>
    </div>
</nav>
</template>

<script>
export default {
    name:"NavBar"
}
</script>

<style>

</style>