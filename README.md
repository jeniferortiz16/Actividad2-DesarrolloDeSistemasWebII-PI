# Actividad2-DesarrolloDeSistemasWebII-PI
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="bootstrap.min.css">
</head>
<body>
<nav class="navbar navbar-expand-lg bg-body-tertiary">
    <div class="container-fluid">
        <a class="navbar-brand" href="#">TiendaSara</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            <li class="nav-item">
            <a class="nav-link active" aria-current="page" href="index.html">Inicio</a>
            </li>
            <li class="nav-item">
            <a class="nav-link" href="#">Mejores Ofertas</a>
            </li>
            <li class="nav-item dropdown">
            <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false">
                Categorias
            </a>
            <ul class="dropdown-menu">
                <li><a class="dropdown-item" href="galeria.html">Ropa</a></li>
                <li><a class="dropdown-item" href="#">Muebles</a></li>
                <li><a class="dropdown-item" href="#">Joyeria</a></li>
                <li><a class="dropdown-item" href="#">Electronica</a></li>
                <li><a class="dropdown-item" href="#">Perfumes</a></li>
            </ul>
            </li>
        </ul>
        <form class="d-flex" role="Search">
            <input class="form-control me-2" type="search" placeholder="Busca tus articulos" aria-label="Search"/>
            <button class="btn btn-outline-success" type="submit">Buscar</button>
        </form>
        </div>
    </div>
    </nav>

    <div id="carouselExampleCaptions" class="carousel slide">
        <div class="carousel-indicators">
            <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="0" class="active" aria-current="true" aria-label="Slide 1"></button>
            <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="1" aria-label="Slide 2"></button>
            <button type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide-to="2" aria-label="Slide 3"></button>
        </div>
        <div class="carousel-inner">
            <div class="carousel-item active">
            <img src="IMG/IMG1.jpg" class="d-block w-100" alt="..." height="800">
            <div class="carousel-caption d-none d-md-block">
                <h5>Hasta un 50% de descuento en perfumes</h5>
                <p>"Para quienes no piden permiso para brillar y prefieren que su aroma conquiste el lugar"</p>
            </div>
            </div>
            <div class="carousel-item">
            <img src="IMG/IMG2.jpg" class="d-block w-100" alt="..."height="700">
            <div class="carousel-caption d-none d-md-block">
                <h5>Aprovecha las ofertan en pantallas</h5>
                <p>"El corazon de tu hogar merece la mejor vista del mundo"</p>
            </div>
            </div>
            <div class="carousel-item">
            <img src="IMG/IMG3.jpg" class="d-block w-100" alt="..."height="800">
            <div class="carousel-caption d-none d-md-block">
                <h5>Arma tu propio estilo y ahorra</h5>
                <p>"Piezas diseñadas para destacar en los detalles que otros ignoran"</p>
            </div>
            </div>
        </div>
        <button class="carousel-control-prev" type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide="prev">
            <span class="carousel-control-prev-icon" aria-hidden="true"></span>
            <span class="visually-hidden">Previous</span>
        </button>
        <button class="carousel-control-next" type="button" data-bs-target="#carouselExampleCaptions" data-bs-slide="next">
            <span class="carousel-control-next-icon" aria-hidden="true"></span>
            <span class="visually-hidden">Next</span>
        </button>
        </div>
    <div class="container text-center" style="margin-top: 50px;">
        <div class="container text-center">
        <div class="row">
            <div class="col">
            <div class="card" style="width: 18rem;">
                <img src="IMG/IMG4.jpg" class="card-img-top" alt="...">
                <div class="card-body">
                    <h5 class="card-title">Nueva Coleccion</h5>
                    <p class="card-text">Sillon blanco primavera-verano elaborado con madera de pino </p>
                    <a href="#" class="btn btn-primary">AGREGAR AL CARRITO</a>
                </div>
                </div>
            </div>
            <div class="col">
           <div class="card" style="width: 18rem;">
            <img src="IMG/IMG5.jpg" class="card-img-top" alt="...">
            <div class="card-body">
                <h5 class="card-title">Complementa tu Outfit</h5>
                <p class="card-text">Collar de plata con diamantes incrustados</p>
                <a href="#" class="btn btn-primary">AGREGAR AL CARRITO</a>
            </div>
            </div>
            </div>
            <div class="col">
            <div class="card" style="width: 18rem;">
                <img src="IMG/IMG6.jpg" class="card-img-top" alt="...">
                <div class="card-body">
                    <h5 class="card-title">Estrena Smartphone</h5>
                    <p class="card-text">Celular samsung negro 128GB 8RAM</p>
                    <a href="#" class="btn btn-primary">AGREGAR AL CARRITO</a>
                </div>
                </div>
            </div>
        </div>
        </div>

    <script src="bootstrap.min.js"></script> 
    <script src="bootstrap.bundle.min.js"></script>  
</body>
</html>
