<template>
  <div class="perfil">
    <h1>Perfil de Usuario</h1>
    <img :src="fotoUrl" alt="foto de perfil" class="foto-perfil">
    <h2>{{ nombre || 'Javiera' }}</h2>
    <h3>{{ ocupacion }}</h3>
    <hr/>
    <form>
        <div>
            <label>Nombre:</label><br/>
            <input type="text" v-model="nombre" />
        </div>
        <div>
            <label>Ocupación:</label><br/>
            <input type="text" v-model="ocupacion"/>
        </div>
        <div>
            <label>Biografía:</label><br/>
            <textarea v-model="biografia"></textarea>
        </div>
        <div>
            <label>Nivel de Experiencia</label><br/>
            <input type="number" v-model.number="nivelExperiencia"/>
        </div>
    </form>
    
  </div>
</template>

<script>
export default {
  name: 'PerfilUsuario',
  data(){
    return{
        nombre: '',
        ocupacion: 'Desarrolladora Web',
        biografia: 'Soy una persona apasionada por la tecnología y el desarrollo web. Me gusta aprender constantemente nuevas herramientas y mejorar mis habilidades en programación frontend. Disfruto crear interfaces intuitivas, accesibles y visualmente atractivas, siempre buscando entregar una buena experiencia al usuario. Actualmente me encuentro en proceso de formación y crecimiento profesional, con interés en seguir profundizando en frameworks modernos como Vue.',
        fotoUrl: require('@/assets/imagen-perfil.jpg'),
        nivelExperiencia: 5
    }
  }
}
</script>

<style scoped>
.perfil {
    max-width: 500px;
    margin: 40px auto;
    padding: 24px;
    background-color: #f3c0fa;
    border-radius: 12px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
    font-family: Arial, sans-serif;
}
.foto-perfil{
    width: 140px;
    height: 140px;
    object-fit: cover;
    object-position: top;
    border-radius: 50%;
    display: block;
    margin: 0 auto 16px;
    border: 3px solid #42b983;
}
h1{
    margin-bottom: 4px;
    color: #2c3e50;
}
h2{
    margin-top: 0;
    color: #42b983;
    font-weight: bold;
}
h3{
    color: #444;
}
form{
    margin-top: 24px;
}
form div{
    margin-bottom: 16px;
}
label{
    font-weight: bold;
    display: block;
    margin-bottom: 6px;
}
input, textarea {
    width: 100%;
    padding: 10px 12px;
    border-radius: 6px;
    box-sizing: border-box;
    border: 1px solid #ccc;
    font-size: 14px;
}
input:focus, textarea:focus{
    outline: none;
    border-color: #42b983;
}
textarea{
    resize: vertical;
    min-height: 80px;
}

</style>