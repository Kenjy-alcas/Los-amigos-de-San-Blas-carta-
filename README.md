<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Carta Restaurante Peruano</title>
    <!-- Carga de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8f8f8; /* Fondo claro para la carta */
        }
        .menu-section-title {
            font-size: 2.25rem; /* text-4xl */
            font-weight: 700; /* font-bold */
            color: #8b5cf6; /* Color morado vibrante */
            margin-bottom: 1.5rem; /* mb-6 */
            text-align: center;
            border-bottom: 3px solid #a78bfa; /* Borde inferior para destacar */
            padding-bottom: 0.5rem;
        }
        .menu-item {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            margin-bottom: 0.75rem; /* mb-3 */
            flex-wrap: wrap; /* Permite que los elementos se envuelvan en pantallas pequeñas */
        }
        .menu-item-name {
            font-weight: 600; /* font-semibold */
            color: #333;
            flex-grow: 1; /* Permite que el nombre ocupe el espacio disponible */
            margin-right: 0.5rem; /* Espacio entre el nombre y los puntos/precio */
        }
        .menu-item-dots {
            flex-grow: 1; /* Permite que los puntos ocupen el espacio restante */
            border-bottom: 1px dotted #ccc; /* Puntos punteados */
            margin-left: 0.5rem;
            margin-right: 0.5rem;
            min-width: 20px; /* Evita que los puntos desaparezcan en pantallas muy pequeñas */
        }
        .menu-item-price {
            font-weight: 700; /* font-bold */
            color: #555;
            white-space: nowrap; /* Evita que el precio se rompa en varias líneas */
        }
        .image-placeholder {
            background-color: #e0e0e0;
            display: flex;
            justify-content: center;
            align-items: center;
            color: #777;
            font-size: 0.875rem; /* text-sm */
            border-radius: 0.5rem; /* rounded-lg */
            overflow: hidden; /* Asegura que el texto no se desborde */
        }
        /* Estilos para pantallas pequeñas */
        @media (max-width: 640px) {
            .menu-section-title {
                font-size: 1.75rem; /* text-3xl en móviles */
            }
            .menu-item {
                flex-direction: column; /* Apila nombre y precio en móviles */
                align-items: flex-start;
            }
            .menu-item-dots {
                display: none; /* Oculta los puntos en móviles para un diseño más limpio */
            }
            .menu-item-price {
                margin-top: 0.25rem;
            }
        }
    </style>
</head>
<body class="p-4 sm:p-8 bg-gradient-to-br from-purple-100 to-pink-100 min-h-screen">
    <div class="max-w-4xl mx-auto bg-white shadow-2xl rounded-xl p-6 sm:p-10 border border-purple-200">
        <h1 class="text-5xl font-extrabold text-center text-purple-800 mb-8 tracking-tight">
            Menú del Restaurante
        </h1>

        <!-- DESAYUNOS PERUANOS -->
        <section class="mb-12">
            <h2 class="menu-section-title">DESAYUNOS PERUANOS</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-8">
                <div class="flex flex-col items-center">
                    <img src="https://placehold.co/300x200/a78bfa/ffffff?text=Pan+con+chicharrón" alt="Pan con chicharrón" class="w-full h-48 object-cover rounded-lg shadow-md mb-2">
                    <p class="text-lg font-semibold text-gray-800 text-center">Pan con chicharrón y café</p>
                </div>
                <div class="flex flex-col items-center">
                    <img src="https://placehold.co/300x200/a78bfa/ffffff?text=Pan+con+lomito+al+jugo" alt="Pan con lomito al jugo" class="w-full h-48 object-cover rounded-lg shadow-md mb-2">
                    <p class="text-lg font-semibold text-gray-800 text-center">Pan con lomito al jugo + café</p>
                </div>
                <div class="flex flex-col items-center">
                    <img src="https://placehold.co/300x200/a78bfa/ffffff?text=Tamal" alt="Tamal" class="w-full h-48 object-cover rounded-lg shadow-md mb-2">
                    <p class="text-lg font-semibold text-gray-800 text-center">Tamal + café</p>
                </div>
            </div>
        </section>

        <!-- PLATOS PERUANOS -->
        <section class="mb-12">
            <h2 class="menu-section-title">PLATOS PERUANOS</h2>
            <div class="space-y-3">
                <div class="menu-item">
                    <span class="menu-item-name">Arroz chaufa de pollo</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">13,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Arroz chaufa de carne</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">15,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Arroz chaufa mixto</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">15,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Arroz con marisco</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">18,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Ceviche mixto</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">25,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Ceviche de pescado</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">18,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Salchipapas</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">9,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Parihuela</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">20,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Chupe de pescado</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">18,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Chupe de marisco</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">18,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Sudado</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">18,00€</span>
                </div>
                <div class="menu-item">
                    <span class="menu-item-name">Menú del día</span>
                    <span class="menu-item-dots"></span>
                    <span class="menu-item-price">11,00€</span>
                </div>
            </div>
        </section>

        <!-- DESAYUNOS -->
        <section class="mb-12">
            <h2 class="menu-section-title">DESAYUNOS</h2>
            <div class="space-y-3">
                <p class="text-lg text-gray-700">Café o infusiones</p>
                <p class="text-lg text-gray-700">Café todo completo</p>
                <p class="text-lg text-gray-700">Café con 3 churros o 2 porras</p>
                <p class="text-lg text-gray-700">Café con barrita de mantequilla y mermelada</p>
                <p class="text-lg text-gray-700">Café con barrita de tomate</p>
                <p class="text-lg text-gray-700">Café con tostada</p>
                <p class="text-lg text-gray-700">Café con bollería</p>
                <p class="text-md text-gray-600 italic mt-4">*SUPLEMENTO POR INGREDIENTE EXTRA: 0,50CT. JAMÓN YORK, QUESO, TOMATE.</p>
            </div>
        </section>

        <!-- SANDWICHES -->
        <section class="mb-12">
            <h2 class="menu-section-title">SANDWICHES</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
                <div>
                    <img src="https://placehold.co/300x200/a78bfa/ffffff?text=Sandwich+Mixto" alt="Sandwich Mixto" class="w-full h-48 object-cover rounded-lg shadow-md mb-2">
                    <p class="text-lg font-semibold text-gray-800">Mixto</p>
                    <p class="text-md text-gray-600">Jamón york y queso</p>
                </div>
                <div>
                    <img src="https://placehold.co/300x200/a78bfa/ffffff?text=Sandwich+Vegetal" alt="Sandwich Vegetal" class="w-full h-48 object-cover rounded-lg shadow-md mb-2">
                    <p class="text-lg font-semibold text-gray-800">Vegetal</p>
                    <p class="text-md text-gray-600">Lechuga, tomate, cebolla, mayonesa, espárragos, huevo duro y atún</p>
                </div>
                <div>
                    <img src="https://placehold.co/300x200/a78bfa/ffffff?text=Sandwich+Mixto+con+huevo" alt="Sandwich Mixto con huevo" class="w-full h-48 object-cover rounded-lg shadow-md mb-2">
                    <p class="text-lg font-semibold text-gray-800">Mixto con huevo</p>
                    <p class="text-md text-gray-600">Jamón york, queso y huevo a la plancha</p>
                </div>
                <div>
                    <img src="https://placehold.co/300x200/a78bfa/ffffff?text=Sandwich+Especial+de+la+casa" alt="Sandwich Especial de la casa" class="w-full h-48 object-cover rounded-lg shadow-md mb-2">
                    <p class="text-lg font-semibold text-gray-800">Especial de la casa</p>
                    <p class="text-md text-gray-600">Lechuga, tomate, cebolla, mayonesa, espárragos, Jamón york, queso, huevo a la plancha y atún</p>
                </div>
            </div>
        </section>

        <!-- BOCADILLOS Y MONTADOS -->
        <section class="mb-12">
            <h2 class="menu-section-title">BOCADILLOS Y MONTADOS</h2>
            <div class="space-y-3">
                <p class="text-lg text-gray-700">Queso</p>
                <p class="text-lg text-gray-700">Calamares</p>
                <p class="text-lg text-gray-700">Bacon</p>
                <p class="text-lg text-gray-700">Panceta</p>
                <p class="text-lg text-gray-700">Chorizo frito</p>
                <p class="text-lg text-gray-700">Morcilla frita</p>
                <p class="text-lg text-gray-700">Brascada <span class="text-sm text-gray-500">(Ternera, serrano y cebolla a la plancha)</span></p>
                <p class="text-lg text-gray-700">Reventao <span class="text-sm text-gray-500">(Lomo, pechuga, bacon, jamón, queso, tomate, 3 huevos fritos, lechuga y mayonesa)</span></p>
                <p class="text-lg text-gray-700">Tortilla francesa</p>
                <p class="text-lg text-gray-700">Tortilla de patatas</p>
                <p class="text-lg text-gray-700">Pepito de ternera</p>
                <p class="text-lg text-gray-700">Jamón serrano</p>
                <p class="text-lg text-gray-700">Jamón ibérico</p>
                <p class="text-lg text-gray-700">Chivito <span class="text-sm text-gray-500">(Lomo, bacon, queso, huevo, lechuga y mayonesa)</span></p>
            </div>
        </section>

        <!-- RACIONES -->
        <section class="mb-12">
            <h2 class="menu-section-title">RACIONES</h2>
            <div class="space-y-3">
                <p class="text-lg text-gray-700">Jamón serrano</p>
                <p class="text-lg text-gray-700">Jamón ibérico</p>
                <p class="text-lg text-gray-700">Queso</p>
                <p class="text-lg text-gray-700">Chorizo al infierno</p>
                <p class="text-lg text-gray-700">Lacón a la gallega</p>
                <p class="text-lg text-gray-700">Alitas (10 und)</p>
                <p class="text-lg text-gray-700">Croquetas caseras (10 und)</p>
                <p class="text-lg text-gray-700">Huevos rotos con jamón</p>
                <p class="text-lg text-gray-700">Patatas bravas, mixtas o Ali oli</p>
                <p class="text-lg text-gray-700">Oreja a la plancha</p>
                <p class="text-lg text-gray-700">Gambón a la plancha</p>
                <p class="text-lg text-gray-700">Calamares</p>
                <p class="text-lg text-gray-700">Chopitos</p>
                <p class="text-lg text-gray-700">Sepia</p>
                <p class="text-lg text-gray-700">Boquerones fritos</p>
                <p class="text-lg text-gray-700">Boquerones en vinagre</p>
            </div>
        </section>

        <!-- PARRILLADA PERUANA -->
        <section class="mb-12">
            <h2 class="menu-section-title">PARRILLADA PERUANA</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
                <div class="flex flex-col items-center">
                    <img src="https://placehold.co/400x250/a78bfa/ffffff?text=Parrillada+Peruana+1" alt="Parrillada Peruana" class="w-full h-64 object-cover rounded-lg shadow-md mb-2">
                    <p class="text-lg font-semibold text-gray-800 text-center">Parrillada Peruana (Opción 1)</p>
                </div>
                <div class="flex flex-col items-center">
                    <img src="https://placehold.co/400x250/a78bfa/ffffff?text=Parrillada+Peruana+2" alt="Parrillada Peruana" class="w-full h-64 object-cover rounded-lg shadow-md mb-2">
                    <p class="text-lg font-semibold text-gray-800 text-center">Parrillada Peruana (Opción 2)</p>
                </div>
            </div>
        </section>

        <footer class="text-center text-gray-600 text-sm mt-12 pt-6 border-t border-purple-200">
            ¡Gracias por visitarnos!
        </footer>
    </div>
</body>
</html>
