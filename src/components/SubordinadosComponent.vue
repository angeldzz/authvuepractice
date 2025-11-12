<template>
  <div>
    <div class="container mt-5">
        <h2 class="text-center mb-4"><i class="bi bi-people-fill"></i> Subordinados</h2>
        <div class="row">
            <div class="col-md-6 mb-4" v-for="empleado in empleados" :key="empleado.idEmpleado">
                <div class="card shadow-lg">
                    <div class="card-header bg-primary text-white text-center">
                        <h3><i class="bi bi-person-circle"></i> Empleado</h3>
                    </div>
                    <div class="card-body">
                        <div class="mb-3">
                            <label class="text-muted fw-bold">ID Empleado</label>
                            <p class="h5">{{ empleado.idEmpleado }}</p>
                        </div>
                        <div class="mb-3">
                            <label class="text-muted fw-bold">Apellido</label>
                            <p class="h5">{{ empleado.apellido }}</p>
                        </div>
                        <div class="mb-3">
                            <label class="text-muted fw-bold">Oficio</label>
                            <p class="h5">{{ empleado.oficio }}</p>
                        </div>
                        <div class="mb-3">
                            <label class="text-muted fw-bold">Salario</label>
                            <p class="h5">{{ empleado.salario }}€</p>
                        </div>
                        <div class="mb-3">
                            <label class="text-muted fw-bold">Director</label>
                            <p class="h5">{{ empleado.director }}</p>
                        </div>
                    </div>
                    <div class="card-footer text-center">
                        <button class="btn btn-secondary" @click="$router.push('/')">
                            <i class="bi bi-arrow-left"></i> Volver
                        </button>
                    </div>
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
    name:"SubordinadosComponent",
    data() {
        return {
            empleados: []
        }
    },
    mounted(){
        const token = localStorage.getItem("token")
        if(token !== null && token !== ""){
            service.getSubordinados(token).then(response => {
                this.empleados = response
                console.log(response);
            })
        }else{
            this.$router.push("/login")
        }
    }
}
</script>

<style>

</style>