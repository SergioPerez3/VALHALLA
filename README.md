# ⚔️ VALHALLA · Training Club Madrid

Web ficticia de un centro deportivo en una nave industrial de Madrid con temática vikinga: boxeo, sala de fuerza, CrossFit y Pilates & Yoga. Proyecto de portfolio pensado como web real para un cliente, con reservas, tarifas y todo preparado para conectar un backend.

**🔗 [Ver la web en vivo](https://sergioperez3.github.io/VALHALLA/)**

![VALHALLA](media/puertas.jpg)

## ✨ Funcionalidades

- **Portada cinematográfica con el scroll**:
  - Las puertas vikingas se abren en 3D (3 capas recortadas de la misma imagen) y la cámara atraviesa el umbral hasta la nave.
  - Brasas animadas en `canvas`, destello de luz, temblor de pantalla y título en runas que se transforman en letras.
- **Disciplinas en scroll horizontal**: La Arena (Boxeo), La Forja (Sala de gym), Ragnarök (CrossFit) e Yggdrasil (Pilates & Yoga).
- **🥊 La Arena**:
  - Saco de boxeo con física: se balancea según dónde golpeas y tiene contador de combos y potencia.
  - Sonido de golpe generado con Web Audio API, sin archivos.
  - Generador de combos por niveles y temporizador de rounds con campana.
- **🏋️ La Forja**: calculadora de 1RM (fórmulas de Epley y Brzycki) con barra y discos que se cargan animados, tabla de porcentajes y nivel según el peso corporal.
- **⚡ Ragnarök**: carta rúnica que se gira para revelar el WOD del día, con temporizador AMRAP / EMOM / For time y contador de rondas.
- **🌳 Yggdrasil**: sección clara y tranquila con ejercicio de respiración guiada.
- **📅 Horario semanal interactivo**:
  - Filtros por disciplina y entrenador, y semana actual o siguiente.
  - Reservas con plazas limitadas, "Mis reservas" y cancelación.
  - Exportación a calendario (`.ics`) y confirmación por WhatsApp.
- **Instalaciones** con puntos interactivos sobre las fotos.
- **Equipo**: tarjetas de entrenadores que se giran.
- **Tarifas**: 3 planes, descuento trimestral o anual, extras con total animado y botón preparado para Stripe.
- **Contacto**:
  - Indicador "Abierto/Cerrado ahora" con la hora de Madrid, mapa y formulario de clase de prueba gratis.
  - Textos legales (RGPD), banner de cookies y botón flotante de WhatsApp.
- Diseño responsive con versión específica para móvil.

## 🛠️ Tecnologías

HTML5, CSS3 (3D transforms, sticky, custom properties, backdrop-filter) y JavaScript vanilla, sin frameworks:
- `canvas` para las brasas y Web Audio API para los sonidos.
- `IntersectionObserver` y Web Animations API.
- `Intl` para la hora de Madrid.
- Generación de archivos `.ics` con `Blob`.

## 🔌 Próximamente: backend

Ahora funciona en **modo demo**: las reservas se guardan en el navegador (`localStorage`). Todas las llamadas pasan por un objeto `api`, preparado para conectarse a una API en **Node + Express + MongoDB**, con panel de administración para el dueño y pagos con **Stripe**. Solo hará falta rellenar `API_URL`.

## 🎨 Imágenes

Generadas con IA (Google Gemini) a partir de prompts diseñados para que todo el centro tenga el mismo estilo: una nave industrial real con murales vikingos.

---

Centro deportivo ficticio · Teléfono, precios y reservas simulados · Diseño y desarrollo: **Sergio Pérez**
