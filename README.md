# Bazarymas
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bazarymas</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f5f5f5;
}

header{
    background:#111;
    color:white;
    text-align:center;
    padding:20px;
}

header h1{
    font-size:2.5rem;
}

.hero{
    text-align:center;
    padding:50px 20px;
    background:white;
}

.hero h2{
    margin-bottom:10px;
}

.productos{
    padding:40px 20px;
}

.grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.producto{
    background:white;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 2px 10px rgba(0,0,0,.1);
}

.producto img{
    width:100%;
    height:250px;
    object-fit:cover;
}

.producto h3{
    padding:10px;
}

.producto p{
    padding:0 10px 10px;
}

.precio{
    color:green;
    font-weight:bold;
}

.boton{
    display:block;
    text-align:center;
    background:#111;
    color:white;
    text-decoration:none;
    padding:12px;
}

footer{
    background:#111;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:40px;
}
</style>

</head>
<body>

<header>
    <h1>BAZARYMAS</h1>
    <p>Todo para tu hogar</p>
</header>

<section class="hero">
    <h2>Bienvenido a Bazarymas</h2>
    <p>Productos de bazar, cocina y hogar al mejor precio.</p>
</section>

<section class="productos">
    <div class="grid">

        <div class="producto">
            <img src="producto1.jpg" alt="Producto">
            <h3>Sacacorchos Premium</h3>
            <p class="precio">$15.000</p>
            <a class="boton" href="https://wa.me/549XXXXXXXXXX">
                Comprar
            </a>
        </div>

        <div class="producto">
            <img src="producto2.jpg" alt="Producto">
            <h3>Organizador de Cocina</h3>
            <p class="precio">$12.000</p>
            <a class="boton" href="https://wa.me/549XXXXXXXXXX">
                Comprar
            </a>
        </div>

    </div>
</section>

<footer>
    © 2026 Bazarymas
</footer>

</body>
</html>
