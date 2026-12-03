# TP10 YoLo - Proyecto Integrador (Redes y Software)

## Integrantes

- Tomas Arias
- Facundo

## Resumen de lo realizado

### 1. Organización de carpetas y subida a GitHub
- Se organizó el proyecto en la carpeta tp final con la subcarpeta frontend/ (index.html, styles.css y app.js), además de servidor-prueba.js, package.json, package-lock.json, README.md y capturas de prueba.
- Se vinculó el proyecto con el repositorio de GitHub trabajo-final-redes-software1 en la rama main (git init, git branch -M main, git add ., git commit, git push).
- Se resolvió el rechazo inicial por historial remoto (! [rejected] main -> main (fetch first)) utilizando git push -u origin main --force para dejar subida la base limpia del proyecto.
- Se cubrió cómo compartir el proyecto con el compañero mediante *Fork* y git clone (o agregándolo como colaborador en el repositorio) y se revisó el uso de .gitignore para evitar arrastrar node_modules/.

### 2. Bitácora (bitacora.md) y portada (README.md)
- Se subió bitacora.md tras hacer git add y git commit (resolviendo el mensaje Everything up-to-date que aparecía al ejecutar git push sin cambios confirmados).
- Se corrigió el formato de saltos de línea en bitacora.md agregando líneas vacías entre párrafos/secciones (## Dia 1, ## Dia 2, ## Dia 3) para que GitHub muestre cada bloque separado en la vista de previsualización.
- Se estructuró README.md como portada y guía de ejecución rápida del entorno local.

### 3. Explicación línea por línea del frontend

#### index.html
- Configura el documento HTML5 en español (lang="es"), codificación UTF-8 y viewport adaptable.
- Vincula styles.css en el <head> y carga app.js al final del <body>.
- Define tres secciones principales dentro de <main class="contenedor">:
  - *Video:* <img id="visor-video" src="/api/video" alt="Transmisión de cámara YOLO" /> para mostrar el flujo MJPEG.
  - *Controles:* cinco botones con atributo data-comando (adelante, atras, izquierda, derecha y stop).
  - *Estado:* <p id="texto-estado"> para mensajes de estado y <pre id="caja-respuesta">{}</pre> para mostrar la respuesta JSON del servidor.

#### styles.css
- Aplica tema oscuro (#121212 en body, #1e1e1e en paneles, #000 en el visor y en <pre>) y tipografía Arial, sans-serif.
- Centra el contenido con .contenedor (max-width: 800px; margin: auto;).
- Estiliza #visor-video (width: 100%, max-height: 450px, object-fit: contain), la .botonera con Flexbox (display: flex, flex-wrap: wrap, gap: 10px) y el estado :disabled de los botones.

#### app.js
- Obtiene referencias a #texto-estado, #caja-respuesta y todos los button[data-comando].
- Define async function enviarComando(nombreComando):
  1. Deshabilita todos los botones (btn.disabled = true) para evitar dobles clics accidentales y actualiza #texto-estado.
  2. Envía una petición fetch("/api/comando", ...) con method: "POST", cabecera "Content-Type": "application/json" y cuerpo JSON.stringify({ comando: nombreComando }).
  3. Parsea la respuesta con await respuesta.json() y verifica respuesta.ok (lanzando error si el estado HTTP no es exitoso).
  4. Actualiza #texto-estado con el éxito y muestra el JSON formateado en #caja-respuesta (JSON.stringify(datos, null, 2)).
  5. En catch (error), informa el error de red o servidor y limpia #caja-respuesta.
  6. En finally, vuelve a habilitar los botones (btn.disabled = false).
- Asocia el evento click a cada botón para leer data-comando y llamar a enviarComando(comando).

### 4. Simulador de router y configuración IP fija (TP N°8 - Redes I)
- Se revisó el funcionamiento del simulador del router (Simulador del router · Redes I) y el uso de herramientas de organización como Trello (indicando que no es obligatoria si no la pide la consigna).
- En el ejercicio *4a) — IP fija y copia de seguridad* sobre *«Otra PC»*:
  - Se corrigió el intento inicial con una IP fuera de la red del router (203.0.113.45 frente a la red 192.168.0.2 a 192.168.0.254).
  - Se configuró una dirección IP fija dentro de 192.168.0.x (fuera del rango DHCP del router), máscara 255.255.255.0 y *puerta de enlace predeterminada 192.168.0.1* desde *Propiedades de protocolo de Internet versión 4 (TCP/IPv4)* de *Ethernet*, comprobando el resultado con ipconfig.

## Estructura del proyecto

```text
tp final/
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── servidor-prueba.js
├── bitacora.md
├── README.md
├── package.json
└── package-lock.json
