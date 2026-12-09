# VALHALLA · Training Club Madrid

Web demo de un centro deportivo con temática vikinga (negocio ficticio): boxeo, sala de fuerza, CrossFit y Pilates & Yoga.

**Hecha con:** HTML, CSS y JavaScript sin librerías, en un solo archivo.

## Qué incluye
- **Portada:** puertas vikingas en 3 capas que se abren en 3D con el scroll y entran a la nave. Brasas en canvas y título en runas que se convierten en letras.
- **Disciplinas:** scroll horizontal con las 4 disciplinas.
- **La Arena (boxeo):** saco con física, combos y sonido generado con WebAudio; generador de combos; temporizador de rounds con campana.
- **La Forja (fuerza):** calculadora de 1RM (Epley + Brzycki), barra con discos animados y nivel según el peso corporal.
- **Ragnarök (CrossFit):** WOD del día en carta rúnica que se gira, con temporizador AMRAP / EMOM / For time.
- **Yggdrasil (Pilates & Yoga):** respiración guiada.
- **Horario semanal:** filtros por disciplina y entrenador, reservas con plazas limitadas, "Mis reservas", cancelación, archivo .ics y confirmación por WhatsApp.
- **Instalaciones:** fotos con puntos interactivos.
- **Equipo:** tarjetas de entrenadores que se giran.
- **Tarifas:** 3 planes, descuento trimestral o anual, extras y botón preparado para Stripe.
- **Contacto:** indicador de abierto o cerrado en tiempo real (hora de Madrid), mapa y formulario de clase gratis.
- **Legal (RGPD):** aviso legal, privacidad, banner de cookies y botón flotante de WhatsApp.

## Backend
Ahora mismo funciona en **modo demo**: las reservas se guardan en el navegador con `localStorage`.
Todo pasa por el objeto `api` del script. Para conectar el backend (Node + Express + MongoDB + Stripe), basta con rellenar:

```js
const API_URL = 'https://tu-api.onrender.com';
```

Endpoints previstos:
- `GET /api/clases`
- `POST /api/reservas`
- `DELETE /api/reservas/:id`
- `POST /api/contacto`
- `POST /api/checkout`

---
Diseño y desarrollo: **Sergio Pérez** · Imágenes generadas con IA
