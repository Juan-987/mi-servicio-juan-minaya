# Documento de proyecto web APP NEW WORLD

*Documento completo basado en el análisis real del proyecto de prevención de riesgos laborales en construcción y beneficios de ley ante el IESS (Ecuador), desarrollado con HTML5, CSS3, JavaScript y esquema SQL de referencia.*

Este documento presenta la especificación integral de la plataforma web **APP NEW WORLD**, siguiendo la estructura del modelo de referencia (*Café Raíz*). Su objetivo es documentar de forma clara la propuesta de valor, el público objetivo, el mapa de contenidos, la dirección visual, la arquitectura funcional/técnica y el plan de revisión para la publicación y entrega académica.

---

## 1. Resumen del proyecto

| Dato | Proyecto APP NEW WORLD |
| :--- | :--- |
| **Nombre** | APP NEW WORLD (Control contra Riesgos Laborales y Beneficios de Ley) |
| **Tipo de sitio** | Plataforma web informativa, educativa y de gestión frontend multipágina (5 páginas) para el sector de la construcción |
| **Responsable** | Juan Geovanny Minaya Cajia — Docente titular: Ing. José Luis Enríquez |
| **Institución / Asignatura** | ISP ADE — Quito, Ecuador · Fundamentos de Programación I |
| **Versión** | 2.0 — 20 de diciembre de 2026 (Rama `developed`, base `c998004`) |
| **Estado** | Desarrollo funcional completado hasta Clase 13; en revisión previa a despliegue final en GitHub Pages |
| **Objetivo de negocio / impacto** | Reducir la siniestralidad y el desconocimiento normativo en obras de construcción en Ecuador, orientando a trabajadores y constructoras sobre prevención, uso de EPP, afiliación al IESS y capacitaciones |

### Objetivo de la página

Presentar **APP NEW WORLD** como una plataforma práctica, accesible y clara de prevención de riesgos laborales en construcción y derechos ante el IESS en Ecuador. El sitio debe orientar a trabajadores, maestros mayores y empleadores hacia el catálogo de riesgos y verificación diaria de EPP, el cálculo referencial de aportes y beneficios de ley, la capacitación audiovisual con evaluación imprimible y el catálogo de servicios con cotizador y solicitud mediante cuenta de usuario.

### Alcance

Incluye un sitio web multipágina adaptable (5 páginas HTML interconectadas: Inicio y registro, Riesgos y EPP, Servicios/Cotizador/Mi cuenta, Beneficios IESS y Capacitación), estilos unificados en `css/estilos.css`, lógica modular en `js/app.js` con persistencia en `localStorage` y un script de referencia relacional en `database/servicios.sql`.

**No incluye en esta versión:** servidor backend propio, base de datos remota activa, pasarela de pagos en línea, envío real de correos electrónicos ni autenticación criptográfica en producción (el módulo de cuentas y pedidos es una simulación didáctica ejecutada en el navegador).

### Criterios de éxito

- La propuesta de valor («Control contra Riesgos Laborales y Beneficios de Ley») y los accesos principales aparecen en el primer bloque de la portada (`index.html`).
- Los botones de la portada y la barra de navegación llevan correctamente a cada módulo (`riesgos.html`, `servicios.html`, `beneficios-iess.html`, `capacitacion.html` y `#registro`).
- El usuario puede filtrar riesgos, completar el checklist diario de EPP, calcular aportes IESS, responder la evaluación y generar su constancia imprimible sin depender de servicios externos.
- El módulo de cuentas (`Mi cuenta`) valida registro, inicio/cierre de sesión persistente con `localStorage`, exige sesión activa para finalizar compras y aísla los pedidos por usuario.
- La plataforma se puede leer, navegar y operar correctamente en móvil, tableta y escritorio, con menú desplegable responsivo y sin desplazamiento horizontal.

---

## 2. Público, necesidades y contenido

| Visitante | Necesidad | Respuesta del sitio |
| :--- | :--- | :--- |
| **Trabajador de obra / obrero** | Conocer peligros reales, qué EPP usar cada día y cuáles son sus derechos de ley | Catálogo de 8 riesgos filtrables, checklist diario de 7 EPP con barra de progreso, guía IESS y calculadora salarial |
| **Maestro mayor / supervisor** | Reforzar la cultura preventiva, verificar tareas críticas y compartir experiencias | Galería visual de buenas prácticas, protocolo de 4 pasos ante accidentes, relatos de trabajadores y quiz con constancia |
| **Empleador / constructora** | Cumplir la normativa del IESS y cotizar inducciones para sus cuadrillas | Catálogo de 6 servicios ($0,00 informativos y $35,00 capacitación), carrito con pedidos por cuenta y cotizador corporativo con descuentos (0%–50%) |
| **Evaluador académico / revisor** | Verificar cumplimiento técnico de HTML5, CSS3, DOM, funciones y Clase 13 | Código limpio, estructura semántica, distintivo global de sesión en las 5 páginas, esquema SQL equivalente y documentación |

### Mapa y textos de la página

| Página / Sección | Texto real / modelo implementado | Elemento de acción |
| :--- | :--- | :--- |
| **Inicio — Portada (`index.html`)** | *«Control contra Riesgos Laborales y Beneficios de Ley. Plataforma dirigida a trabajadores y empleadores del sector de la construcción a nivel nacional.»* | Botones: Ver Servicios y Cotizador, Explorar Riesgos y EPP, Beneficios IESS, Registrarme |
| **Inicio — Funciones principales** | Tres pilares: 01 Prevención de Riesgos y EPP, 02 Beneficios de Ley e IESS, 03 Capacitación y Cultura Segura | Enlaces directos a cada página modular |
| **Inicio — Diagnóstico y alcance** | Problema que resuelve, justificación, objetivo general y usuarios beneficiados | Lectura informativa (sin acción obligatoria) |
| **Inicio — Registro (`#registro`)** | Formulario de inscripción (nombre, edad >= 18, correo, celular `09XXXXXXXX`, perfil, interés, comentario) y tabla local de registros | Botones: Completar registro, Eliminar fila, Limpiar lista |
| **Riesgos y EPP (`riesgos.html`)** | Catálogo interactivo de 8 riesgos (crítico, alto y medio) con medidas preventivas y EPP obligatorio; checklist de 7 elementos; galería visual de 5 imágenes | Filtros por categoría, buscador, casillas con barra de progreso y botón Reiniciar checklist |
| **Servicios (`servicios.html`)** | Catálogo de 6 servicios (5 gratuitos `$0.00` y 1 capacitación `$35.00`), panel lateral **Mi cuenta** (`#zonaCuenta`), carrito de servicios y **Cotizador** (`#cotizador`) | Buscar/filtrar, Agregar al carrito, Crear cuenta, Iniciar/Cerrar sesión, Finalizar compra, Vaciar carrito, Calcular total |
| **Beneficios IESS (`beneficios-iess.html`)** | Marco de protección (Riesgos del Trabajo, Salud y Maternidad, Beneficios económicos), calculadora estimada (9,45% personal / 11,15% patronal, décimos y fondos de reserva) y protocolo de 4 pasos ante accidentes | Botón: Calcular beneficios (con opción de antigüedad >= 1 año) |
| **Capacitación (`capacitacion.html`)** | Video de inducción (`video/video2.mp4`), 3 relatos base de trabajadores veteranos + formulario para nuevos relatos, evaluación de 6 preguntas (aprobación >= 70%) y constancia visual | Reproductor de video, Publicar relato, Calificar evaluación, Reiniciar respuestas, Imprimir / Guardar en PDF |

### Datos de referencia y contacto académico

- **Institución:** ISP ADE — Quito, Ecuador.
- **Autor / Desarrollador:** Juan Geovanny Minaya Cajia (Fundamentos de Programación I).
- **Docente titular:** Ing. José Luis Enríquez.
- **Repositorio GitHub:** `https://github.com/Juan-987/mi-servicio-juan-minaya.git` (rama de trabajo `developed`, rama protegida `main`).
- **Servicios de referencia:** 5 guías gratuitas (`$0.00`) y 1 servicio corporativo de capacitación (`$35.00` por sesión/cuadrilla).
- **Nota sobre datos de prueba:** Los registros de usuarios, contraseñas en `localStorage`, celulares de ejemplo (`0991234567`), SBU referencial (`$470`) y pedidos son demostrativos para entorno educativo.

---

## 3. Dirección visual

| Elemento | Especificación implementada (`css/estilos.css`) |
| :--- | :--- |
| **Personalidad** | Institucional, técnica, preventiva, confiable y de alto contraste (sector construcción) |
| **Color principal (estructura)** | Azul marino `#0F172A` (`--color-navy`), marino claro `#1E293B` y acero `#1E3A5F` (`--color-steel`) |
| **Color de acento (alertas / CTA)** | Ámbar de seguridad `#F59E0B` (`--color-amber`), ámbar oscuro `#D97706` y ámbar suave `#FEF3C7` |
| **Colores de estado** | Éxito `#15803D` / `#DCFCE7`, peligro `#B91C1C` / `#FEE2E2`, información `#0369A1` / `#E0F2FE` |
| **Fondo y superficies** | Fondo general gris hielo `#F8FAFC` (`--color-bg`), tarjetas blancas `#FFFFFF`, bordes `#E2E8F0` |
| **Texto** | Carbón azulado `#1E293B` (`--color-text`) y secundario `#475569` (`--color-text-muted`) |
| **Tipografía** | `"Segoe UI", system-ui, -apple-system, BlinkMacSystemFont, Roboto, sans-serif` (base `16px`, interlineado `1.65`) |
| **Identidad y multimedia** | Logo vectorial propio `imagenes/logo.svg` (escudo + casco + check), 5 fotografías/ilustraciones de obra (`imagen1.jpg`–`imagen5.jpg`) y video MP4 de inducción (`video2.mp4`) |
| **Ancho de contenido** | Máximo `1180px` (`--container-max`), centrado con `padding: 0 1.25rem` |
| **Estilo de botones y tarjetas** | Primarios en ámbar con texto marino, secundarios en marino con texto blanco, bordes suaves (`6px` botones / `12px` tarjetas / `18px` contenedores), sombras sutiles y foco visible ámbar (`outline: 3px solid #F59E0B`) |

### Composición implementada

- **Cabecera fija (`sticky`):** logo SVG a la izquierda, botón hamburguesa en móvil, enlaces a las 5 páginas e indicador reactivo de sesión (`#headerUserSession`) con borde inferior ámbar de `4px`.
- **Portada (Hero):** fondo marino con cuadrícula de 2 columnas en escritorio; a la izquierda insignia, título principal, resumen y botones de acción; a la derecha tarjeta visual con fotografía y 3 indicadores (`8+ Riesgos clave`, `IESS Guía y cálculo`, `100% Prevención activa`).
- **Tarjetas de contenido:** cuadrículas adaptables de 2 y 3 columnas (`.grid-2`, `.grid-3`) con acentos superiores en ámbar (`.card-accent`) o marino (`.card-navy`).
- **Paneles interactivos:** barra de filtros y buscadores, listas de verificación con barra de progreso, layout de dos columnas para catálogo + barra lateral (`Mi cuenta` y `Carrito`), calculadora de resultados destacados y constancia imprimible con reglas `@media print`.
- **Pie de página:** 3 columnas (identidad APP NEW WORLD, navegación rápida e información académica) más franja inferior de derechos (`© 2026 APP NEW WORLD`).

---

## 4. Especificación funcional y técnica

| Componente | Comportamiento implementado / requerido |
| :--- | :--- |
| **Navegación** | Barra superior compartida en las 5 páginas con enlace activo resaltado, menú colapsable móvil (`<= 768px`) y atributo `aria-expanded` actualizado por `initNavegacion()` |
| **Registro laboral (`index.html`)** | Valida nombre mínimo 3 caracteres, edad `>= 18`, correo con expresión regular, celular ecuatoriano opcional (`/^09\d{8}$/`), perfil e interés; guarda y permite eliminar registros en `localStorage` (`anw_registros_v1`) |
| **Catálogo de riesgos y checklist EPP (`riesgos.html`)** | Filtra dinámicamente 8 riesgos por categoría (`todos`, `altura`, `electrico`, `estructural`, `salud`) y búsqueda en texto; actualiza el progreso de 7 EPP (0%–100%) y persiste estado en `anw_checklist_epp_v1` |
| **Servicios, carrito y cotizador (`servicios.html`)** | Renderiza 6 servicios desde arreglo `servicios` (equivalente a `database/servicios.sql`), busca/filtra por categoría, administra carrito (`anw_carrito_servicios_v1`) y calcula cotizaciones usando `calcularTotal()` y `aplicarDescuento()` (0%–50%) |
| **Cuentas, sesión y pedidos (Clase 13)** | Gestiona `usuarios`, `usuarioActivo` y `pedidos` en `localStorage`; valida usuario no vacío, clave `>= 6` caracteres y no duplicados; mantiene sesión tras recargar (F5), refleja estado en `#headerUserSession` en las 5 páginas y bloquea compras sin sesión o con carrito vacío |
| **Calculadora IESS (`beneficios-iess.html`)** | Estima aporte personal (9,45%), patronal (11,15%), sueldo neto, décimo tercero (`sueldo/12`), décimo cuarto (`SBU/12`) y fondos de reserva (8,33% si tiene más de 1 año) |
| **Capacitación, relatos y quiz (`capacitacion.html`)** | Reproduce `video/video2.mp4`, muestra 3 relatos base y permite publicar nuevos (`anw_relatos_v1`), evalúa 6 preguntas de opción múltiple y genera constancia imprimible (`.no-print` + `@media print`) si puntaje `>= 70%` |
| **Diseño adaptable** | *Mobile-first* con puntos de quiebre en `@media (max-width: 920px)` (una columna en cuadrículas y carrito estático) y `@media (max-width: 768px)` (menú hamburguesa vertical) |
| **Imágenes y seguridad DOM** | Textos alternativos (`alt`) en imágenes y logo; sanitización mediante `escapeHtml()` al renderizar datos ingresados por el usuario |
| **Accesibilidad** | Etiquetas semánticas, `aria-label`, `aria-live="polite"`, `role="status"`, clase `.sr-only`, contraste WCAG AA y estilos `:focus-visible` |

### Estructura de archivos

```text
mi-servicio-juan-minaya/
├── index.html                          # Portada, diagnóstico y registro laboral
├── riesgos.html                        # Catálogo filtrable de riesgos, checklist EPP y galería
├── servicios.html                      # Catálogo de servicios, Mi cuenta, carrito y cotizador
├── beneficios-iess.html                # Derechos IESS, calculadora y protocolo de accidentes
├── capacitacion.html                   # Video, relatos, evaluación de 6 preguntas y constancia
├── css/
│   └── estilos.css                     # Sistema de diseño, responsive e impresión (1343 líneas)
├── js/
│   └── app.js                          # Lógica modular frontend y Clase 13 (1368 líneas)
├── database/
│   └── servicios.sql                   # Esquema SQL e INSERT de los 6 servicios PRL
├── imagenes/
│   ├── logo.svg                        # Logotipo vectorial usado en las 5 páginas
│   ├── logo1.png                       # Imagen alternativa de logo (832 KB, sin uso actual)
│   ├── imagen1.jpg                     # Ilustración protección integral
│   ├── imagen2.jpg                     # Supervisores en obra (portada y galería)
│   ├── imagen3.jpg                     # Kit completo de EPP
│   ├── imagen4.jpg                     # Plan PRL y botiquín (póster de video y galería)
│   └── imagen5.jpg                     # Trabajo en equipo sin accidentes
├── video/
│   └── video2.mp4                      # Video formativo de inducción (~30,6 MB)
├── README.md                           # Manual maestro, Clase 13, rúbrica y bitácora
├── DOCUMENTO_PROYECTO_APP_NEW_WORLD.md # Este documento en formato Markdown
└── DOCUMENTO_PROYECTO_APP_NEW_WORLD.docx # Versión Word lista para entrega/revisión
```

### Estructura semántica implementada

- `<header class="site-header">` con `<nav aria-label="Navegación principal">` para marca, menú adaptable e indicador de sesión.
- `<main>` para el contenido central de cada una de las 5 páginas.
- `<section>` con identificadores de anclaje (`#registro`, `#zonaCuenta`, `#cotizador`, `#calculadora`, `#evaluacion`) para organizar bloques funcionales.
- `<article>` para tarjetas de pilares, diagnóstico, riesgos, galería visual y cobertura IESS.
- `<aside>` para el panel lateral de carrito en `servicios.html`.
- `<form>` con `novalidate` y mensajes de retroalimentación accesibles en JavaScript.
- `<footer class="site-footer">` para descripción, navegación secundaria, créditos académicos y derechos.

### Fragmento de contenido HTML (real de `index.html`)

```html
<section class="hero">
  <div class="container hero-grid">
    <div>
      <span class="hero-badge">Seguridad en Construcción · Ecuador</span>
      <h1>Control contra Riesgos Laborales y Beneficios de Ley</h1>
      <p>
        Plataforma dirigida a trabajadores y empleadores del sector de la construcción a nivel nacional.
        Centraliza guías claras de prevención, uso obligatorio de equipos de protección personal (EPP)
        y derechos de afiliación ante el IESS para reducir la siniestralidad en obra.
      </p>
      <div class="hero-actions">
        <a href="servicios.html" class="btn btn-primary">Ver Servicios y Cotizador</a>
        <a href="riesgos.html" class="btn btn-outline-light">Explorar Riesgos y EPP</a>
        <a href="beneficios-iess.html" class="btn btn-outline-light">Beneficios IESS</a>
        <a href="#registro" class="btn btn-outline-light">Registrarme</a>
      </div>
    </div>
  </div>
</section>
```

---

## 5. Plan de trabajo y revisión

| Paso | Actividad / Hito | Resultado esperado | Estado |
| :---: | :--- | :--- | :---: |
| **1** | Definir propósito, alcance, público y recopilar recursos gráficos, video y normativa IESS (Clases 1–8). | Contenido aprobado y estructura de 5 páginas HTML5 + `css/estilos.css`. | Completado |
| **2** | Implementar formularios, validaciones DOM (`>= 18` años, correo, celular), catálogo de riesgos y checklist EPP (Clases 9–11). | Interactividad operativa con persistencia en `localStorage`. | Completado |
| **3** | Crear arreglo de servicios, funciones con `return` (`calcularTotal`, `aplicarDescuento`), cotizador y carrito (Clase 12). | Catálogo filtrable, cotizador corporativo y `database/servicios.sql`. | Completado |
| **4** | Integrar cuentas, login persistente, compra obligatoria con sesión, pedidos por usuario y badge global (Clase 13). | Módulo `Mi cuenta` completo (rúbrica 10/10). | Completado |
| **5** | Proteger el flujo de Git creando la rama `developed` desde `main` y documentar el proyecto en Markdown y Word. | Rama `origin/developed` publicada y documentación lista. | Completado |
| **6** | Corregir hallazgos menores (CSS variable, peso multimedia, sincronía del `README.md`), probar en móvil/consola y fusionar vía Pull Request a `main`. | Despliegue final auditado en GitHub Pages (Clase 14). | Pendiente |

### Lista de revisión

- [x] Los títulos de pestaña siguen el formato `Módulo | APP NEW WORLD` en las 5 páginas (y `APP NEW WORLD | Control contra Riesgos Laborales y Beneficios de Ley` en portada).
- [x] Cada página incluye etiqueta `<meta name="description">` y `<meta name="viewport">`.
- [x] Los enlaces del menú, hero y pie de página dirigen a destinos válidos dentro del proyecto.
- [x] Las imágenes y el logotipo SVG cuentan con texto alternativo (`alt`) descriptivo.
- [x] La hoja de estilos implementa diseño adaptable (`920px` y `768px`), alto contraste y `@media print` para la constancia.
- [x] El módulo de cuentas y pedidos cumple con las validaciones de Clase 13 y refleja la sesión en el encabezado de las 5 páginas.
- [ ] Corregir la variable CSS no definida `--color-navy-dark` en `css/estilos.css` (línea 1322, usar `--color-navy`).
- [ ] Comprimir o revisar el peso de `video/video2.mp4` (`~30,6 MB`) para carga rápida en GitHub Pages y datos móviles.
- [ ] Eliminar o documentar `imagenes/logo1.png` (`~812 KB`), ya que ninguna página lo referencia (se usa `imagenes/logo.svg`).
- [ ] Actualizar en `README.md` el nombre de carpeta de referencia (`proyecto_dos/` -> `mi-servicio-juan-minaya/`) e incluir `database/servicios.sql` en el árbol.
- [ ] Activar reglas de protección de la rama `main` (*Branch Protection / Ruleset*) en GitHub Settings antes de fusionar cambios vía PR.

### Riesgos y pendientes

1. **Seguridad en producción (crítico si sale de entorno académico):** El registro y las contraseñas se guardan en texto plano en `localStorage`. Antes de uso real con empresas constructoras debe migrarse a un backend seguro (API REST, PostgreSQL/MySQL, contraseñas con *hash* bcrypt/Argon2, JWT o cookies `HttpOnly` y HTTPS).
2. **Rendimiento multimedia:** El archivo `video/video2.mp4` pesa `32,1 MB` (`~30,6 MB`). En redes móviles o bajo ciertas cuotas de GitHub Pages puede tardar en cargar; conviene optimizarlo o alojarlo en un servicio de streaming educativo si crece la biblioteca.
3. **Defecto CSS menor detectado en auditoría:** En `css/estilos.css` (línea 1322), la clase `.nav-session-badge.activa` usa `color: var(--color-navy-dark);`, pero en `:root` solo está declarada `--color-navy`. Esto puede afectar el contraste del badge dorado cuando la sesión está activa.
4. **Higiene de repositorio:** `imagenes/logo1.png` no se usa actualmente en el sitio y `README.md` aún lista `proyecto_dos/` sin mencionar `database/servicios.sql`. Conviene actualizarlo dentro de la rama `developed`.
5. **Confirmaciones de publicación:** Verificar vigencia del SBU anual usado en la calculadora (`$470` como referencia), permisos/autoría de imágenes y video, y activar la regla de protección sobre `main` en GitHub.

### Entrega del documento

- **Archivos a entregar:** `index.html`, `riesgos.html`, `servicios.html`, `beneficios-iess.html`, `capacitacion.html`, carpeta `css/`, carpeta `js/`, carpeta `database/`, carpeta `imagenes/`, carpeta `video/`, `README.md` y este documento de proyecto (`.md` y `.docx`).
- **Persona que revisa:** Ing. José Luis Enríquez / `[nombre del revisor]`.
- **Fecha de aprobación:** `_______________________________`
- **Versión aprobada:** `_______________________________`
