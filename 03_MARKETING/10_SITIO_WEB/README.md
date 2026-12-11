# Sitio web laventaneria.co (nuevo, en Vercel)

Sitio estático (HTML + CSS + JS, sin WordPress) en `laventaneria-web/`. Proyecto Vercel: `laventaneria-web` (equipo La Ventaneria-Enganche).
Reemplaza el WordPress del hosting Latinoamérica Hosting (tema Windazo, WordPress 7.1.2), que el 2026-12-10 cargaba solo la portada y daba error 500 en el resto (sitemap, páginas internas).

## Inventario del sitio viejo (revisado 2026-12-10)

| Elemento del sitio viejo | Estado en el sitio nuevo |
|---|---|
| Logo "LaVentanería · Ingeniería & diseño" (PNG naranja, 5001×1251) | Recuperado y usado en el encabezado |
| Ícono de la marca (PERFIL.jpeg) | Recuperado, usado como favicon |
| Banner de inicio, imagen de bienestar (about-bg), ventana proyectante y planta (about-1/2) | Recuperados; se usan la imagen de bienestar y la ventana |
| Título SEO "Inicio \| LaVentanería", site_name "LaVentanería" | Mejorado: título y descripción con palabras clave (Cali, aluminio y vidrio) |
| Meta description | El sitio viejo no tenía; el nuevo sí |
| Mensaje principal: fabricación e instalación de sistemas de cerramiento; desempeño: viento, impermeabilidad, sellado, reducción acústica, seguridad | Usado en la portada |
| "Cumplimos la Norma Sismo Resistente Colombiana NSR-10" | Usado |
| "Somos una empresa que ofrece soluciones arquitectónicas en aluminio y vidrio… asesoría personalizada" | Usado |
| Proceso en 4 pasos (contacto, recibimos, estudiamos, cotización) | Reemplazado por el proceso técnico (levantamiento, selección, fabricación, instalación) |
| Reseñas de Google (widget Trustindex, "Excelente, 85 reseñas") | 4 reseñas cortas citadas y "más de 80 reseñas en Google" |
| Catálogo (carpeta de Google Drive) | Enlazado en menú, portada y pie |
| Redes: Facebook, Instagram, LinkedIn, YouTube, X/Twitter | Enlazadas (X solo en datos estructurados) |
| WhatsApp 315 354 3454, correo laventaneria@laventaneria.co | Usados; botón flotante de WhatsApp |
| Horario: lunes a viernes 8:00–5:00, sábado y domingo cerrado | Usado (confirmar que sigue vigente) |
| Formulario de contacto (Contact Form 7: nombre, teléfono, correo, mensaje) | Reemplazado por formulario que abre WhatsApp o el correo con el mensaje listo |
| URL /contacto/ | Redirige a /#contacto (no se pierde el enlace) |
| Dirección vieja "CL. 20 #8a-25 Cali" | NO usada: se puso la actual Cra 2A #44-42, Manzanares |
| PBX 602 3744988 | NO usado: confirmar si sigue activo |

## Fotos y video de obras (2026-12-10)
- Fuente: `Marketing/001-laventaneria-antes-despues-redes.mp4` de la carpeta de la empresa (casa campestre, Línea Superior ALUMINA). Se usa el video comprimido (2,6 MB, sin audio) y 5 fotos tomadas de él (antes, después, interior, baranda, equipo instalando).
- Descartadas: fotos de Producción y Bodega (eran una cotización de un proveedor y un documento de identidad, con datos personales).
- No se pudieron leer: las fotos y catálogos de `Archivo historico/…/MARKETING TU VENTANA` (catálogos 2023, Bosque Encantado Palmira 2019). Windows reporta tamaños imposibles (~26 GB cada una), como si fueran archivos de la nube sin descargar o dañados. Los catálogos PDF también están en el Drive del catálogo (cuenta infolaventaneria).

## Fuente oficial de material (instrucción de Douglas, 2026-12-10)
Todo contenido del sitio sale de `D:\01 EMPRESAS\LA VENTANERIA - MULTICONFORT\COMERCIAL, MARKETING Y MERCADEO`.
- `REGISTRO FOTOGRÁFICO DE OBRAS/obras LA VENTANERIA`: ~1.700 fotos y ~230 videos (2019 a 2026). Se revisaron 96 fotos repartidas por todo el periodo y 6 videos; se publicaron 12 fotos y 2 clips cortos (sin audio, 0,6 MB cada uno).
- Criterio: obra terminada o claramente avanzada, buena luz, sin placas de vehículos ni datos de clientes. Se descartaron fotos de herramientas, material en bodega, camiones, selfies y planos de detalle.
- Sin revisar todavía: carpetas `01_COMERCIAL`, `02_MARKETING` (catálogos, videos institucionales, marca) y `03_MERCADEO`, y la carpeta `obras varias LV Y TV` (mezcla con la marca anterior Tu Ventana).

## Pendiente de confirmar con Douglas
- Si el PBX 602 3744988 y el horario siguen vigentes.
- Fotos reales de obras propias (el sitio viejo no tenía galería de proyectos) y referencias de constructoras que se puedan publicar.
- Si se quiere un envío de formulario a correo sin abrir WhatsApp (requiere servicio de correo, p. ej. Resend).
- Fecha de cambio de DNS.

## Actualización: material oficial (2026-12-11)
- Video institucional (LaVentaneria-Video-Corporativo.mp4, 02_MARKETING/03_VIDEOS) en sección "Conózcanos"; el uniforme naranja muestra el logo actual LaVentanería.
- Catálogo: Portafolio corporativo 2026 (PDF) enlazado desde menú, hero y pie; reemplaza el enlace a la carpeta de Drive.
- Auditoría de marca anterior: se retiró la foto con parche ilegible en el uniforme; PDF, video y fotos revisados sin marca anterior visible.

## Rediseño v2 y landing de Google Ads (2026-12-11)
- Sitio principal rediseñado con línea de ingeniería: tipografía Outfit, cuadrícula técnica, panel de respaldo técnico (NSR-10, ASTM E1300, planta y cuadrillas propias), sección Ingeniería, proceso en 6 pasos y banda de cotización. Contenido tomado del Portafolio 2026.
- Landing para campañas: `/ventanas-aluminio-vidrio-cali` (base: landing-la-ventaneria.zip). Titular "Ventanas y fachadas en aluminio y vidrio en Cali", selector que abre WhatsApp con mensaje armado, galería de obras, noindex.
- Etiquetas: variables GA4_ID, ADS_ID, ADS_LABEL_WA, ADS_LABEL_TEL al inicio del HTML de la landing (vacías = no carga nada). Eventos: generate_lead (WhatsApp), click_to_call, view_catalog, scroll_50.
- WhatsApp oficial: +57 315 354 3454 en todo el sitio.

## Propuesta de rediseño v3 (2026-12-11, pendiente de aprobación de Douglas)
- Ruta oculta `/propuesta` (noindex, sin enlace desde el sitio): hero cinematográfico, tipografía Outfit ligera/negrita, logo oficial transparente "Logo sin fondo.png" (versión blanca derivada para fondos oscuros), dibujo técnico animado, sistemas en lista editorial, mosaico de obras. No reemplaza el sitio actual hasta que Douglas apruebe.
