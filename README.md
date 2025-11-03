# natur-game
un juego de aventura, en imágenes de stop motion Un insecto palo, un escarabajo, y una luciérnaga, son los tres personajes que puedes elegir para recorrer los distintos niveles de esta pequeña y emotiva historia.  Tres aventuras diferentes con múltiples posibilidades.
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Insecto Palo - Aventuras en Natur</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #2c5e1a, #8b5a2b, #4a6f4c);
            margin: 0;
            padding: 0;
            color: white;
            min-height: 100vh;
            overflow-x: hidden;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        header {
            text-align: center;
            padding: 30px 0;
            position: relative;
        }
        h1 {
            font-size: 3.5em;
            text-shadow: 3px 3px 6px rgba(0,0,0,0.7);
            margin: 0;
            color: #FFD700;
            letter-spacing: 2px;
        }
        .subtitle {
            font-size: 1.4em;
            margin-top: 15px;
            color: #E0F7FA;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }
        .character-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            background: rgba(0, 0, 0, 0.4);
            border-radius: 20px;
            padding: 30px;
            margin: 40px 0;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }
        .character-image {
            width: 300px;
            height: auto;
            border-radius: 15px;
            border: 3px solid #FFD700;
            box-shadow: 0 5px 20px rgba(0,0,0,0.4);
            transition: transform 0.3s ease;
            margin-bottom: 25px;
        }
        .character-image:hover {
            transform: scale(1.05) rotate(5deg);
        }
        .character-info {
            text-align: center;
            max-width: 800px;
        }
        .character-info h2 {
            color: #FFD700;
            font-size: 2.5em;
            margin: 20px 0 15px;
        }
        .character-info p {
            font-size: 1.2em;
            line-height: 1.7;
            margin-bottom: 20px;
        }
        .story-points {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin: 30px 0;
        }
        .story-point {
            background: rgba(30, 30, 50, 0.6);
            padding: 20px;
            border-radius: 15px;
            text-align: center;
            transition: transform 0.3s ease;
            border-left: 4px solid #FFD700;
        }
        .story-point:hover {
            transform: translateY(-5px);
            background: rgba(40, 40, 70, 0.7);
        }
        .story-point h3 {
            color: #FFD700;
            margin: 10px 0;
        }
        .story-point p {
            line-height: 1.6;
            font-size: 1.1em;
        }
        .cta {
            text-align: center;
            padding: 40px 0;
        }
        .btn {
            background: linear-gradient(45deg, #FFD700, #FFA500);
            color: #1a1a2e;
            border: none;
            padding: 15px 40px;
            font-size: 1.3em;
            border-radius: 50px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }
        .btn:hover {
            transform: scale(1.05);
            box-shadow: 0 8px 20px rgba(0,0,0,0.4);
        }
        footer {
            text-align: center;
            padding: 20px;
            margin-top: 20px;
            color: #E0F7FA;
            font-size: 0.9em;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>INSECTO PALO</h1>
            <div class="subtitle">El rebelde que busca su propio camino en el mundo de Natur</div>
        </header>

        <div class="character-container">
            <img src="image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='400' viewBox='0 0 100 100'%3E%3Crect x='45' y='10' width='10' height='80' fill='%238B4513'/%3E%3Ccircle cx='50' cy='5' r='3' fill='%238B4513'/%3E%3Cpath d='M40,20 Q50,10 60,20' stroke='%237FFF00' stroke-width='4' fill='none'/%3E%3Cpath d='M40,30 Q50,20 60,30' stroke='%237FFF00' stroke-width='4' fill='none'/%3E%3Crect x='40' y='40' width='20' height='10' fill='%237FFF00'/%3E%3Crect x='45' y='50' width='10' height='30' fill='%237FFF00'/%3E%3Crect x='40' y='80' width='10' height='10' fill='%238B4513'/%3E%3Crect x='50' y='80' width='10' height='10' fill='%238B4513'/%3E%3C/svg%3E" alt="Insecto Palo" class="character-image">
            
            <div class="character-info">
                <h2>El Rebelde de las Llanuras</h2>
                <p>El Insecto Palo es un ser único en Natur, con una personalidad tan firme como su estructura. Con sus largos brazos verdes y su cuerpo robusto marrón, este personaje no se conforma con seguir las normas establecidas por la guardia de control.</p>
                <p>Su historia comienza cuando despierta en las Llanuras de Corteza, lejos de los hogares tradicionales de su especie. En lugar de buscar aceptación, decide crear su propio hogar, libre de reglas y restricciones.</p>
            </div>

            <div class="story-points">
                <div class="story-point">
                    <h3>🌿 Su Misión</h3>
                    <p>Construir un hogar auténtico, donde pueda vivir según sus propias reglas y valores, sin depender de la aprobación de otros.</p>
                </div>
                <div class="story-point">
                    <h3>⚔️ Sus Desafíos</h3>
                    <p>Enfrentarse a la Guardia de Control, superar obstáculos naturales y encontrar materiales para construir su refugio en terrenos hostiles.</p>
                </div>
                <div class="story-point">
                    <h3>🌟 Su Personalidad</h3>
                    <p>Independiente, creativo y valiente. No teme tomar decisiones difíciles ni caminar solo si eso significa mantener su libertad.</p>
                </div>
                <div class="story-point">
                    <h3>🏡 Su Hogar Soñado</h3>
                    <p>Un refugio hecho de ramas entrelazadas, hojas y musgo, oculto entre las rocas, donde nadie pueda imponerle normas o limitaciones.</p>
                </div>
            </div>
        </div>

        <div class="cta">
            <button class="btn">¡EMPEZAR LA AVENTURA DEL INSECTO PALO!</button>
            <p style="margin-top: 15px; font-size: 1.1em;">Tu elección determinará cómo se construye tu hogar en Natur</p>
        </div>

        <footer>
            <p>Natur - Un juego de aventuras en stop motion | El Insecto Palo espera tu ayuda para construir su futuro</p>
        </footer>
    </div>
</body>
</html>

