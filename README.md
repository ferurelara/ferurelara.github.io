# ferurelara.github.io
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Demo Avanzada - Información del Dispositivo</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .section { margin: 20px 0; padding: 15px; border: 1px solid #ddd; }
        button { padding: 10px 15px; margin: 5px; cursor: pointer; }
    </style>
</head>
<body>
    <h1>📍 Demo Avanzada - Datos del Dispositivo</h1>
    
    <div class="section">
        <h3>Información Básica</h3>
        <p><strong>User Agent:</strong> <span id="ua"></span></p>
        <p><strong>Memoria RAM aprox:</strong> <span id="memory"></span> GB</p>
        <p><strong>Núcleos de CPU:</strong> <span id="cores"></span></p>
    </div>

    <div class="section">
        <h3>Geolocalización (requiere permiso)</h3>
        <button onclick="getLocation()">Obtener Ubicación</button>
        <div id="location"></div>
    </div>

    <div class="section">
        <h3>Cámara (requiere permiso)</h3>
        <button onclick="accessCamera()">Probar Cámara</button>
        <video id="video" width="300" style="display:none;"></video>
    </div>

    <script>
        // Información básica
        document.getElementById('ua').textContent = navigator.userAgent;
        document.getElementById('memory').textContent = (navigator.deviceMemory || 'No disponible');
        document.getElementById('cores').textContent = navigator.hardwareConcurrency || 'No disponible';

        // Geolocalización
        function getLocation() {
            if (navigator.geolocation) {
                navigator.geolocation.getCurrentPosition(
                    position => {
                        const loc = document.getElementById('location');
                        loc.innerHTML = `
                            <p><strong>Latitud:</strong> ${position.coords.latitude}</p>
                            <p><strong>Longitud:</strong> ${position.coords.longitude}</p>
                            <p><strong>Precisión:</strong> ${position.coords.accuracy} metros</p>
                        `;
                    },
                    error => {
                        document.getElementById('location').innerHTML = 
                            'Permiso denegado o no disponible';
                    }
                );
            }
        }

        // Acceso a cámara
        function accessCamera() {
            navigator.mediaDevices.getUserMedia({ video: true })
                .then(stream => {
                    const video = document.getElementById('video');
                    video.style.display = 'block';
                    video.srcObject = stream;
                })
                .catch(err => {
                    alert('Acceso a cámara denegado: ' + err.message);
                });
        }
    </script>
</body>
</html>
