<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Registro Interactivo</title>

<style>
body {
    font-family: Arial;
    background: linear-gradient(135deg, #84fab0, #8fd3f4);
    padding: 20px;
}

h1 {
    text-align: center;
}

/* Formulario */
.formulario {
    background: white;
    padding: 20px;
    border-radius: 10px;
    max-width: 400px;
    margin: auto;
    box-shadow: 0 5px 10px rgba(0,0,0,0.2);
}

input, select {
    width: 95%;
    padding: 10px;
    margin: 10px 0;
}

button {
    width: 100%;
    padding: 10px;
    background: #007BFF;
    color: white;
    border: none;
    cursor: pointer;
}

button:hover {
    background: #0056b3;
}

/* Tabla */
table {
    width: 90%;
    margin: 30px auto;
    border-collapse: collapse;
    background: white;
}

th, td {
    padding: 10px;
    border: 1px solid #ccc;
    text-align: center;
}

th {
    background: #007BFF;
    color: white;
}
</style>

</head>
<body>

<h1>Registro de Estudiantes</h1>

<div class="formulario">
    <input type="text" id="nombre" placeholder="Nombre">
    <input type="number" id="edad" placeholder="Edad">
    
    <select id="turno">
        <option value="">Seleccionar Turno</option>
        <option>Mañana</option>
        <option>Noche</option>
    </select>

    <button onclick="agregar()">Guardar</button>
</div>

<table id="tabla">
    <tr>
        <th>Nombre</th>
        <th>Edad</th>
        <th>Turno</th>
    </tr>
</table>

<script>
function agregar() {
    let nombre = document.getElementById("nombre").value;
    let edad = document.getElementById("edad").value;

    let turno = "";
    if (edad >= 14 && edad <= 30) {
        turno = "Mañana";
    } else if (edad >= 31) {
        turno = "Noche";
    }

    if (nombre === "" || edad === "") {
        alert("Completa todos los campos");
        return;
    }

    let tabla = document.getElementById("tabla");
    let fila = tabla.insertRow();

    fila.insertCell(0).innerHTML = nombre;
    fila.insertCell(1).innerHTML = edad;
    fila.insertCell(2).innerHTML = turno;

    // Limpiar campos
    document.getElementById("nombre").value = "";
    document.getElementById("edad").value = "";
}
</script>

</body>
</html>
