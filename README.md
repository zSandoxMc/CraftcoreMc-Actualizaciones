<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CraftCore - Registro de Cambios</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            color: #e4e4e4;
            line-height: 1.6;
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            text-align: center;
            padding: 60px 20px;
            background: linear-gradient(135deg, #0f3460 0%, #16213e 100%);
            border-radius: 15px;
            margin-bottom: 40px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }

        header h1 {
            font-size: 3em;
            background: linear-gradient(135deg, #00d4ff 0%, #0099ff 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
        }

        header p {
            font-size: 1.2em;
            color: #b0b0b0;
        }

        .countdown {
            display: inline-block;
            background: rgba(255, 59, 59, 0.1);
            border: 2px solid #ff3b3b;
            border-radius: 10px;
            padding: 15px 30px;
            margin-top: 20px;
        }

        .countdown-label {
            color: #ff3b3b;
            font-size: 0.9em;
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .countdown-time {
            font-size: 2em;
            font-weight: bold;
            color: #00d4ff;
            margin-top: 5px;
        }

        .update-card {
            background: rgba(255, 255, 255, 0.05);
            border-radius: 15px;
            padding: 30px;
            margin-bottom: 30px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .update-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(0, 212, 255, 0.2);
        }

        .update-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 2px solid rgba(0, 212, 255, 0.3);
        }

        .update-title {
            font-size: 1.8em;
            color: #00d4ff;
        }

        .update-date {
            background: rgba(0, 212, 255, 0.2);
            padding: 8px 15px;
            border-radius: 20px;
            font-size: 0.9em;
            color: #00d4ff;
        }

        .update-section {
            margin: 25px 0;
        }

        .section-title {
            font-size: 1.4em;
            color: #00d4ff;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .section-icon {
            font-size: 1.2em;
        }

        .feature-list {
            list-style: none;
            padding-left: 0;
        }

        .feature-item {
            padding: 12px 20px;
            margin: 8px 0;
            background: rgba(0, 212, 255, 0.05);
            border-left: 4px solid #00d4ff;
            border-radius: 5px;
            transition: background 0.3s ease;
        }

        .feature-item:hover {
            background: rgba(0, 212, 255, 0.1);
        }

        .badge {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 15px;
            font-size: 0.85em;
            font-weight: bold;
            margin-left: 10px;
        }

        .badge-new {
            background: #ff3b3b;
            color: white;
        }

        .badge-improved {
            background: #00d4ff;
            color: #1a1a2e;
        }

        .badge-fixed {
            background: #00ff88;
            color: #1a1a2e;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 30px 0;
        }

        .stat-card {
            background: linear-gradient(135deg, rgba(0, 212, 255, 0.1) 0%, rgba(0, 153, 255, 0.05) 100%);
            padding: 25px;
            border-radius: 10px;
            text-align: center;
            border: 1px solid rgba(0, 212, 255, 0.2);
        }

        .stat-number {
            font-size: 2.5em;
            font-weight: bold;
            color: #00d4ff;
            display: block;
        }

        .stat-label {
            color: #b0b0b0;
            margin-top: 5px;
            font-size: 0.9em;
        }

        .cta-section {
            text-align: center;
            margin: 50px 0;
            padding: 40px;
            background: linear-gradient(135deg, rgba(0, 212, 255, 0.1) 0%, rgba(255, 59, 59, 0.1) 100%);
            border-radius: 15px;
            border: 2px solid rgba(0, 212, 255, 0.3);
        }

        .cta-buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
            margin-top: 25px;
        }

        .btn {
            padding: 15px 40px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1em;
            transition: all 0.3s ease;
            display: inline-block;
        }

        .btn-primary {
            background: linear-gradient(135deg, #00d4ff 0%, #0099ff 100%);
            color: #1a1a2e;
        }

        .btn-primary:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 30px rgba(0, 212, 255, 0.4);
        }

        .btn-secondary {
            background: transparent;
            border: 2px solid #00d4ff;
            color: #00d4ff;
        }

        .btn-secondary:hover {
            background: rgba(0, 212, 255, 0.1);
            transform: scale(1.05);
        }

        footer {
            text-align: center;
            padding: 40px 20px;
            color: #b0b0b0;
            margin-top: 50px;
        }

        @media (max-width: 768px) {
            header h1 {
                font-size: 2em;
            }

            .update-header {
                flex-direction: column;
                gap: 15px;
                text-align: center;
            }

            .stats-grid {
                grid-template-columns: 1fr;
            }

            .cta-buttons {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>⚡ CRAFTCORE</h1>
            <p>Registro Oficial de Cambios y Actualizaciones</p>
            <div class="countdown">
                <div class="countdown-label">🎮 Lanzamiento Oficial</div>
                <div class="countdown-time" id="countdown">15 de Diciembre, 2024</div>
            </div>
        </header>

        <!-- ACTUALIZACIÓN PRINCIPAL -->
        <div class="update-card">
            <div class="update-header">
                <h2 class="update-title">🎉 Actualización Mayor v2.0</h2>
                <span class="update-date">30 de Noviembre, 2024</span>
            </div>

            <!-- BEDROCK COMPATIBILITY -->
            <div class="update-section">
                <h3 class="section-title">
                    <span class="section-icon">🌉</span>
                    Compatibilidad Multiplataforma
                    <span class="badge badge-new">NUEVO</span>
                </h3>
                <ul class="feature-list">
                    <li class="feature-item">✅ Soporte completo para Minecraft Bedrock Edition</li>
                    <li class="feature-item">✅ Crossplay entre Java y Bedrock confirmado</li>
                    <li class="feature-item">✅ Compatible con móviles (iOS/Android)</li>
                    <li class="feature-item">✅ Compatible con consolas (Xbox, PlayStation, Switch)</li>
                    <li class="feature-item">✅ Compatible con Windows 10/11 Edition</li>
                </ul>
            </div>

            <!-- LOCALIZACIÓN -->
            <div class="update-section">
                <h3 class="section-title">
                    <span class="section-icon">🌐</span>
                    Localización Completa
                    <span class="badge badge-improved">MEJORADO</span>
                </h3>
                <ul class="feature-list">
                    <li class="feature-item">📝 200+ mensajes traducidos al español profesional</li>
                    <li class="feature-item">📝 Todas las interfaces en español</li>
                    <li class="feature-item">📝 Descripciones detalladas en ítems</li>
                    <li class="feature-item">📝 Sistema de moderación localizado</li>
                    <li class="feature-item">📝 Lenguaje formal y consistente</li>
                </ul>
            </div>

            <!-- TIENDA -->
            <div class="update-section">
                <h3 class="section-title">
                    <span class="section-icon">🏪</span>
                    Sistema Económico
                    <span class="badge badge-improved">MEJORADO</span>
                </h3>
                <ul class="feature-list">
                    <li class="feature-item">💎 6 categorías completamente renovadas</li>
                    <li class="feature-item">💎 100+ ítems rebalanceados (+20% dificultad)</li>
                    <li class="feature-item">💎 Nuevas descripciones para cada ítem</li>
                    <li class="feature-item">💎 Sistema de colores por categoría</li>
                    <li class="feature-item">💎 Interfaz visual mejorada</li>
                </ul>
            </div>

            <!-- ISLAS -->
            <div class="update-section">
                <h3 class="section-title">
                    <span class="section-icon">🏝️</span>
                    Sistema de Islas
                    <span class="badge badge-improved">MEJORADO</span>
                </h3>
                <ul class="feature-list">
                    <li class="feature-item">🏜️ Isla Desértica renovada - $1,200</li>
                    <li class="feature-item">🌴 Isla Selvática renovada - $1,200</li>
                    <li class="feature-item">🍄 Isla de Hongos premium - $1,500 (Sin hostiles)</li>
                    <li class="feature-item">⚙️ 13 opciones de configuración personalizables</li>
                    <li class="feature-item">🌍 Dimensiones Nether y End incluidas</li>
                </ul>
            </div>

            <!-- MODERACIÓN -->
            <div class="update-section">
                <h3 class="section-title">
                    <span class="section-icon">⚖️</span>
                    Sistema de Moderación
                    <span class="badge badge-improved">MEJORADO</span>
                </h3>
                <ul class="feature-list">
                    <li class="feature-item">🛡️ Interface completamente en español</li>
                    <li class="feature-item">🛡️ Sistema de advertencias progresivo</li>
                    <li class="feature-item">🛡️ Registro detallado de historial</li>
                    <li class="feature-item">🛡️ Sistema de apelaciones integrado</li>
                    <li class="feature-item">🛡️ Plantillas profesionales actualizadas</li>
                </ul>
            </div>

            <!-- ESTADÍSTICAS -->
            <div class="stats-grid">
                <div class="stat-card">
                    <span class="stat-number">200+</span>
                    <span class="stat-label">Mensajes Traducidos</span>
                </div>
                <div class="stat-card">
                    <span class="stat-number">100+</span>
                    <span class="stat-label">Ítems Actualizados</span>
                </div>
                <div class="stat-card">
                    <span class="stat-number">13</span>
                    <span class="stat-label">Configuraciones</span>
                </div>
                <div class="stat-card">
                    <span class="stat-number">2</span>
                    <span class="stat-label">Plataformas</span>
                </div>
            </div>
        </div>

        <!-- CTA SECTION -->
        <div class="cta-section">
            <h2 style="color: #00d4ff; margin-bottom: 15px;">🎮 Únete a la Comunidad</h2>
            <p style="font-size: 1.2em; margin-bottom: 20px;">Prepárate para la mejor experiencia de SkyBlock en español</p>
            <div class="cta-buttons">
                <a href="https://discord.gg/9yj9mTa9cw" class="btn btn-primary" target="_blank">💬 Únete al Discord</a>
                <a href="https://craftcoremc.tebex.io" class="btn btn-secondary" target="_blank">🛒 Visita la Tienda</a>
            </div>
        </div>

        <footer>
            <p><strong>CraftCore Network</strong></p>
            <p>Lanzamiento Oficial: 15 de Diciembre, 2024</p>
            <p style="margin-top: 20px; font-size: 0.9em;">Versión del documento: 1.0 | Última actualización: 30/11/2024</p>
        </footer>
    </div>

    <script>
        // Countdown Timer
        const launchDate = new Date('December 15, 2024 00:00:00').getTime();
        
        function updateCountdown() {
            const now = new Date().getTime();
            const distance = launchDate - now;
            
            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);
            
            document.getElementById('countdown').innerHTML = 
                days + "d " + hours + "h " + minutes + "m " + seconds + "s";
            
            if (distance < 0) {
                document.getElementById('countdown').innerHTML = "¡YA DISPONIBLE!";
            }
        }
        
        updateCountdown();
        setInterval(updateCountdown, 1000);
    </script>
</body>
</html>
