<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Infographie Menu - Raiz</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Oswald:wght@300;500;700&family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Roboto+Condensed:wght@300;400;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        :root {
            --bg-color: #f4f1ea;
            --accent-color: #c0392b; /* Rojo vino para acentos */
            --text-color: #2c3e50;
            --line-color: #dcdcdc;
            --card-bg: #ffffff;
        }

        body {
            background-color: #e0e0e0;
            font-family: 'Roboto Condensed', sans-serif;
            margin: 0;
            padding: 40px 0;
            display: flex;
            justify-content: center;
        }

        /* Contenedor Principal Estilo Póster */
        .poster-container {
            background-color: var(--bg-color);
            width: 1000px; /* Ancho fijo para sensación de póster */
            box-shadow: 0 0 50px rgba(0,0,0,0.2);
            padding: 60px;
            position: relative;
            overflow: hidden;
        }

        /* Texturas de fondo */
        .poster-container::before {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 100%; height: 10px;
            background: repeating-linear-gradient(45deg, var(--accent-color), var(--accent-color) 10px, transparent 10px, transparent 20px);
        }
        .poster-container::after {
            content: '';
            position: absolute;
            bottom: 0; left: 0; width: 100%; height: 10px;
            background: repeating-linear-gradient(45deg, var(--accent-color), var(--accent-color) 10px, transparent 10px, transparent 20px);
        }

        /* Encabezado */
        header {
            text-align: center;
            margin-bottom: 60px;
            border-bottom: 2px solid var(--text-color);
            padding-bottom: 30px;
        }

        h1 {
            font-family: 'Playfair Display', serif;
            font-size: 80px;
            margin: 0;
            color: var(--text-color);
            letter-spacing: 5px;
            line-height: 0.8;
        }

        .subtitle {
            font-family: 'Oswald', sans-serif;
            font-size: 24px;
            color: var(--accent-color);
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-top: 10px;
        }

        .chef-note {
            font-style: italic;
            color: #7f8c8d;
            max-width: 600px;
            margin: 20px auto 0;
        }

        /* Estructura Timeline */
        .timeline {
            position: relative;
            max-width: 900px;
            margin: 0 auto;
        }

        /* Línea central */
        .timeline::after {
            content: '';
            position: absolute;
            width: 4px;
            background-color: var(--accent-color);
            top: 0;
            bottom: 0;
            left: 50%;
            margin-left: -2px;
            opacity: 0.3;
        }

        /* Contenedor de cada item */
        .dish-container {
            padding: 10px 40px;
            position: relative;
            background-color: inherit;
            width: 50%;
            box-sizing: border-box;
            margin-bottom: 40px;
        }

        .dish-container.left { left: 0; text-align: right; }
        .dish-container.right { left: 50%; text-align: left; }

        /* Puntos en la línea */
        .dish-container::after {
            content: '';
            position: absolute;
            width: 20px;
            height: 20px;
            right: -10px;
            background-color: var(--card-bg);
            border: 4px solid var(--accent-color);
            top: 20px;
            border-radius: 50%;
            z-index: 1;
        }
        .dish-container.right::after {
            left: -10px;
        }

        /* Tarjeta del plato */
        .dish-card {
            background: var(--card-bg);
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            transition: transform 0.3s ease;
            position: relative;
            border-top: 5px solid var(--accent-color);
        }

        .dish-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }

        /* Imagen del plato */
        .dish-img {
            width: 100%;
            height: 180px;
            object-fit: cover;
            border-radius: 4px;
            margin-bottom: 15px;
        }

        /* Tipografía Plato */
        .dish-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 5px;
        }

        .dish-region {
            font-family: 'Oswald', sans-serif;
            font-size: 14px;
            color: var(--accent-color);
            text-transform: uppercase;
            letter-spacing: 1px;
            display: block;
            margin-bottom: 5px;
        }

        .dish-title {
            font-family: 'Playfair Display', serif;
            font-size: 24px;
            font-weight: 700;
            margin: 0;
            color: var(--text-color);
            text-align: left;
        }
        
        .left .dish-title { text-align: right; } /* Override for left side alignment if needed, but flex handles it */
        .left .dish-header { flex-direction: row-reverse; } /* Flip header for left side cards */


        .dish-price {
            font-family: 'Oswald', sans-serif;
            font-size: 22px;
            color: var(--text-color);
            font-weight: 700;
            background: #eee;
            padding: 2px 8px;
            border-radius: 4px;
            white-space: nowrap;
        }

        .dish-desc {
            font-size: 16px;
            color: #555;
            line-height: 1.5;
            margin-bottom: 15px;
        }

        /* Iconos y Alérgenos */
        .meta-info {
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-top: 1px dashed #ddd;
            padding-top: 10px;
            font-size: 13px;
            color: #888;
        }

        .left .meta-info { flex-direction: row-reverse; }

        /* Secciones Especiales (Quesos/Vinos) ancho completo */
        .full-width-section {
            background: #fff;
            margin: 60px 0;
            padding: 40px;
            border-radius: 10px;
            position: relative;
            z-index: 2; /* Sobre la línea */
            border: 1px solid #eee;
            text-align: center;
        }

        .grid-3 {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            text-align: left;
        }

        .wine-box {
            border-left: 3px solid var(--accent-color);
            padding-left: 15px;
        }
        .wine-box h4 { margin: 0 0 5px 0; font-family: 'Playfair Display', serif; display: flex; justify-content: space-between;}
        .wine-box span { font-size: 14px; color: #666; font-style: italic; }
        
        .small-price { font-family: 'Oswald'; font-weight: normal; font-size: 16px; color: var(--text-color); }

        /* Footer */
        footer {
            margin-top: 60px;
            text-align: center;
            color: #7f8c8d;
            font-size: 14px;
            border-top: 1px solid #ddd;
            padding-top: 30px;
        }
        
        .footer-logo {
            font-family: 'Playfair Display', serif;
            font-weight: 700;
            font-size: 24px;
            color: var(--text-color);
            margin-bottom: 10px;
            display: inline-block;
        }

    </style>
</head>
<body>

<div class="poster-container">
    <header>
        <div style="font-size: 20px; margin-bottom: 10px; color: #555;">RESTAURANT</div>
        <h1>RAIZ</h1>
        <div class="subtitle">Le Tour de France Gastronomique</div>
        <p class="chef-note">"Une voyage culinaire à travers les terroirs, du Nord au Sud."</p>
    </header>

    <div class="timeline">
        
        <!-- STOP 1: PARIS -->
        <div class="dish-container left">
            <div class="dish-card">
                <span class="dish-region"><i class="fa-solid fa-location-dot"></i> Paris / Île-de-France</span>
                <div class="dish-header">
                    <h3 class="dish-title">Soupe à l'Oignon</h3>
                    <span class="dish-price">12€</span>
                </div>
                <p class="dish-desc">Bouillon de bœuf maison, oignons caramélisés, pain de campagne et Comté gratiné.</p>
                <div class="meta-info">
                    <span><i class="fa-solid fa-utensils"></i> Entrée</span>
                    <span><i class="fa-solid fa-triangle-exclamation"></i> Gluten, Lait</span>
                </div>
            </div>
        </div>

        <!-- STOP 2: LORRAINE -->
        <div class="dish-container right">
            <div class="dish-card">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/3091401738151678678" class="dish-img" alt="Quiche">
                <span class="dish-region"><i class="fa-solid fa-location-dot"></i> Lorraine</span>
                <div class="dish-header">
                    <h3 class="dish-title">Quiche Lorraine</h3>
                    <span class="dish-price">14€</span>
                </div>
                <p class="dish-desc">L'originale. Pâte brisée, appareil aux œufs fermiers, crème fraîche et lardons fumés.</p>
                <div class="meta-info">
                    <span><i class="fa-solid fa-utensils"></i> Entrée</span>
                    <span><i class="fa-solid fa-triangle-exclamation"></i> Gluten, Œuf, Lait</span>
                </div>
            </div>
        </div>

        <!-- STOP 3: NORMANDIE -->
        <div class="dish-container left">
            <div class="dish-card">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/5341720383063071760" class="dish-img" alt="Sole">
                <span class="dish-region"><i class="fa-solid fa-location-dot"></i> Normandie</span>
                <div class="dish-header">
                    <h3 class="dish-title">Sole Meunière</h3>
                    <span class="dish-price">28€</span>
                </div>
                <p class="dish-desc">Sole sauvage dorée au beurre noisette, citron et persil. Pommes vapeur.</p>
                <div class="meta-info">
                    <span><i class="fa-solid fa-fish"></i> Poisson</span>
                    <span><i class="fa-solid fa-triangle-exclamation"></i> Poisson, Lait, Gluten</span>
                </div>
            </div>
        </div>

        <!-- STOP 4: BOURGOGNE -->
        <div class="dish-container right">
            <div class="dish-card">
                <img src="http://googleusercontent.com/image_collection/image_retrieval/4583745573692724930" class="dish-img" alt="Boeuf">
                <span class="dish-region"><i class="fa-solid fa-location-dot"></i> Bourgogne</span>
                <div class="dish-header">
                    <h3 class="dish-title">Bœuf Bourguignon</h3>
                    <span class="dish-price">24€</span>
                </div>
                <p class="dish-desc">Mijoté 6h au vin rouge, garniture grand-mère (lardons, oignons, champignons).</p>
                <div class="meta-info">
                    <span><i class="fa-solid fa-drumstick-bite"></i> Viande</span>
                    <span><i class="fa-solid fa-triangle-exclamation"></i> Sulfites, Gluten</span>
                </div>
            </div>
        </div>

        <!-- STOP 5: PROVENCE -->
        <div class="dish-container left">
            <div class="dish-card">
                <span class="dish-region"><i class="fa-solid fa-location-dot"></i> Provence</span>
                <div class="dish-header">
                    <h3 class="dish-title">Bouillabaisse "Raiz"</h3>
                    <span class="dish-price">26€</span>
                </div>
                <p class="dish-desc">Ragoût de poissons de roche, safran, fenouil et sauce rouille.</p>
                <div class="meta-info">
                    <span><i class="fa-solid fa-fish"></i> Poisson</span>
                    <span><i class="fa-solid fa-triangle-exclamation"></i> Poisson, Crustacés</span>
                </div>
            </div>
        </div>

        <!-- STOP 6: OCCITANIE -->
        <div class="dish-container right">
            <div class="dish-card">
                <span class="dish-region"><i class="fa-solid fa-location-dot"></i> Occitanie</span>
                <div class="dish-header">
                    <h3 class="dish-title">Cassoulet</h3>
                    <span class="dish-price">22€</span>
                </div>
                <p class="dish-desc">Haricots blancs lingots, confit de canard et saucisse de Toulouse.</p>
                <div class="meta-info">
                    <span><i class="fa-solid fa-drumstick-bite"></i> Viande</span>
                    <span><i class="fa-solid fa-triangle-exclamation"></i> Gluten</span>
                </div>
            </div>
        </div>

    </div> <!-- End Timeline -->

    <!-- SECCIÓN QUESOS Y POSTRES (Wide) -->
    <div class="full-width-section">
        <h2 style="font-family: 'Playfair Display'; color: var(--accent-color); margin-bottom: 30px;">Fromages & Douceurs</h2>
        <div class="grid-3">
            <div style="text-align: center;">
                <i class="fa-solid fa-cheese" style="font-size: 40px; color: #f39c12; margin-bottom: 15px;"></i>
                <h3 style="margin: 0;">Le Plateau</h3>
                <p style="font-size: 20px; font-weight: bold; margin: 5px 0; font-family: 'Oswald';">16€</p>
                <p style="font-size: 14px; color: #666;">Comté, Roquefort, Camembert</p>
            </div>
            <div style="text-align: center;">
                <i class="fa-solid fa-apple-whole" style="font-size: 40px; color: #c0392b; margin-bottom: 15px;"></i>
                <h3 style="margin: 0;">Tarte Tatin</h3>
                <p style="font-size: 20px; font-weight: bold; margin: 5px 0; font-family: 'Oswald';">9€</p>
                <p style="font-size: 14px; color: #666;">Pommes caramélisées & Crème</p>
            </div>
            <div style="text-align: center;">
                <i class="fa-solid fa-spoon" style="font-size: 40px; color: #7f8c8d; margin-bottom: 15px;"></i>
                <h3 style="margin: 0;">Crème Brûlée</h3>
                <p style="font-size: 20px; font-weight: bold; margin: 5px 0; font-family: 'Oswald';">8€</p>
                <p style="font-size: 14px; color: #666;">Vanille Bourbon</p>
            </div>
        </div>
    </div>

    <!-- SECCIÓN INFOGRÁFICA DE VINOS -->
    <div style="background-color: #2c3e50; color: white; padding: 40px; border-radius: 10px;">
        <h2 style="text-align: center; font-family: 'Playfair Display'; margin-top: 0;"><i class="fa-solid fa-wine-glass"></i> La Cave</h2>
        <div class="grid-3" style="gap: 40px;">
            <div class="wine-box" style="border-color: #f1c40f;">
                <h4>Chablis 1er Cru <span class="small-price" style="color:#eee">38€</span></h4>
                <span>Bourgogne (Blanc)</span>
                <p style="font-size: 13px; opacity: 0.8; margin-top: 5px;">Mineralité & Fraîcheur</p>
            </div>
            <div class="wine-box" style="border-color: #e74c3c;">
                <h4>St-Émilion GC <span class="small-price" style="color:#eee">45€</span></h4>
                <span>Bordeaux (Rouge)</span>
                <p style="font-size: 13px; opacity: 0.8; margin-top: 5px;">Structure & Fruits Rouges</p>
            </div>
            <div class="wine-box" style="border-color: #e67e22;">
                <h4>Sauternes <span class="small-price" style="color:#eee">32€</span></h4>
                <span>Bordeaux (Doux)</span>
                <p style="font-size: 13px; opacity: 0.8; margin-top: 5px;">Miel & Abricot</p>
            </div>
        </div>
    </div>

    <!-- OPCIÓN SIN ALÉRGENOS -->
    <div style="margin-top: 40px; padding: 20px; border: 2px dashed #27ae60; border-radius: 10px; text-align: center; background-color: #effcf3;">
        <h3 style="color: #27ae60; margin: 0 0 10px 0;">
            <i class="fa-solid fa-leaf"></i> Option Sans Allergènes <span style="color: #2c3e50; font-family: 'Oswald'; margin-left: 10px;">18€</span>
        </h3>
        <p style="margin: 0; color: #2c3e50;"><strong>Ratatouille Niçoise & Poulet Rôti</strong> — Sans les 14 allergènes majeurs.</p>
    </div>

    <footer>
        <div class="footer-logo">RAIZ</div>
        <p>Théo Bornia Perez | CIFP Paseo das Pontes</p>
        <p>Projet : Direction des Services en Hôtellerie | 2026</p>
    </footer>

</div>

</body>
</html>
