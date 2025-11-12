<template>
<div class="container">
    <div class="row justify-content-center align-items-center">
        <div class="col-md-4">
            <div class="card shadow">
                <div class="card-body p-4">
                    <h3 class="card-title text-center mb-4">Iniciar Sesión</h3>
                    <form >
                        <div class="mb-3">
                            <label for="user" class="form-label">Usuario</label>
                            <input 
                                v-model="username" 
                                type="text" 
                                class="form-control" 
                            />
                        </div>
                        <div class="mb-3">
                            <label for="password" class="form-label">Contraseña</label>
                            <input 
                                v-model="password" 
                                type="password" 
                                class="form-control" 
                            />
                        </div>
                        <div class="d-grid">
                            <button @click.prevent="Loguearse()" class="btn btn-primary">
                                Iniciar Sesión
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
</template>

<script>
import ServiciosEmpleados from '@/services/ServiciosEmpleados'
const service = new ServiciosEmpleados()
export default {
    name:"LoginComponent",
    data() {
        return {
            username: "",
            password: "",
        }
    },
    methods: {
        Loguearse() {
            service.getToken(this.username, this.password).then((response)=>{
                console.log("Login exitoso", response);
                // Guardar token si es necesario
                localStorage.setItem('token', response.data.response);
                this.$router.push('/perfil'); // Redirigir a home
            }).catch((error)=>{
                console.error("Error al iniciar sesión", error);
            })
        }
    },
}
</script>

<style>

</style>