<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Разрешение геолокации</title>
<style>
body{
font-family:Arial;
text-align:center;
margin-top:100px;
background:#111;
color:white;
}
button{
font-size:30px;
padding:20px 50px;
border:none;
border-radius:15px;
}
</style>
</head>
<body>

<h1>Разрешить доступ к местоположению</h1>

<button onclick="getLocation()">Разрешить</button>

<p id="demo"></p>

<script>
function getLocation() {
navigator.geolocation.getCurrentPosition(
(position) => {
document.getElementById("demo").innerHTML =
"Широта: " + position.coords.latitude +
"<br>Долгота: " + position.coords.longitude;
},
() => {
alert("Доступ отклонён");
}
);
}
</script>

</body>
</html>
