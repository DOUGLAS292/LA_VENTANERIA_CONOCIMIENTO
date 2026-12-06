```
Nombre del documento: Manual de Marca — Enganche
Código: LV-MKT-ENG-001
Versión: 2.0 (aprobado el 2026-12-06)
Fecha: 2026-12-04
Responsable: Dirección General (Douglas Castillo)
Revisor: —
Aprobador: Dirección General
Estado: Aprobado
```

# Manual de Marca — Enganche

Enganche es el mercado donde quien necesita producir o instalar **aluminio y vidrio** se conecta con quien lo sabe hacer, cerca de él. Es una marca comercial independiente; La Ventanería es un usuario más de la plataforma. Este manual fija cómo se ve, cómo habla y cómo se protege la marca. Fuente de los valores visuales: `app/globals.css` y `app/layout.tsx` del repositorio `DOUGLAS292/Enganche`; si difieren, manda el código.

## 1. Esencia

- **Propósito:** que el trabajo bien hecho y bien pagado llegue a quien lo ejecuta.
- **Promesa:** "Conecta con quien produce o instala aluminio y vidrio, cerca de ti."
- **Valores:** pago digno, palabra cumplida, cuidado del gremio, claridad en el precio.
- **Público:** maestros, talleres, instaladores y empresas del sector (quien ejecuta) y quien necesita el trabajo (quien publica).
- **Postura:** protege al operario. Por eso existen valores mínimos de referencia por m², m² obligatorios y moderación de ofertas falsas.

## 2. Identidad visual — "Enganche Vidriado"

El lenguaje visual imita el vidrio y el aluminio: paneles con profundidad, marcos con escuadras técnicas y retícula de fondo tipo marco de ventana.

### Color
| Uso | Nombre | Hex |
|---|---|---|
| Marca / fondos de identidad | Azul corporativo | `#04253A` |
| Acento principal / acciones | Naranja | `#FF7F00` |
| Acento secundario / alertas suaves | Ámbar | `#E08A00` (claro `#FFAD01`) |
| Apoyo | Azul suave | `#2F76A3` |
| Fondo de la app | Azul cielo | `#C7DEF2` |
| Superficies | Blanco / gris azulado | `#FFFFFF` / `#EAF0F6` |
| Texto | Tinta | `#12222C` (tenue `#3F5768`) |
| Negro de apoyo | Negro | `#1C1C1C` |

Reglas: el azul `#04253A` y el naranja son los dos colores protagonistas; el naranja se reserva para la acción principal de cada pantalla. Rojo `#DC2626` solo para errores y acciones destructivas; verde `#15803D` solo para confirmaciones.

### Tipografía
- **Unbounded** — titulares y nombre de la marca.
- **Manrope** — texto corrido e interfaz.
- **IBM Plex Mono** — cifras, ciudades y fichas técnicas.

### Componentes
Paneles blancos con sombra suave y radio de 14 px; botón primario naranja, botón de línea para acciones secundarias; chips técnicos para etiquetas.

### Logo
- **Símbolo principal:** ventana de aluminio y vidrio con sol ámbar sobre azul `#04253A` (ícono de la app, `icon-1024.png`; en la app `public/icons/` 192 y 512 px).
- **Versión fotográfica para redes:** ventana de aluminio realista con sol, solo para foto de perfil y piezas grandes.
- **Logo horizontal:** símbolo + "ENGANCHE.APP" en Unbounded ExtraBold, ".APP" siempre en naranja, frase "CONECTA CON TU PRÓXIMO TRABAJO" en IBM Plex Mono. Versión principal sobre azul; alterna sobre blanco.
- **Área de protección:** espacio libre igual a la altura del sol del símbolo (X) alrededor del logo.
- **Tamaño mínimo:** símbolo 48 px en pantalla / 12 mm impreso; logo horizontal 160 px / 40 mm de ancho; marca de agua en video 6 % del ancho, esquina fija, opacidad 70 %.
- **Usos incorrectos:** estirar o aplastar, girar, cambiar colores, naranja sobre ámbar o fondos sin contraste, sobre fotos cargadas o con transparencia, escribir el nombre con otra letra, mezclar con La Ventanería u otras marcas, agregar bordes o sombras duras.

### Personajes
**Luci** es la modelo oficial y la cara principal de Enganche (avatar oficial 001). Reglas: mismo rostro, peinado (cabello largo liso) y tono de piel en todas las piezas; vestuario formal (blazer azul `#04253A` y camisa blanca) para clientes y empresas; vestuario de equipo (polo azul marino con el logo) para maestros y talleres; habla de tú, sonríe, mira a cámara. Solo se publica en material aprobado por Dirección.
Luci es la única modelo de la marca.

### Fotografía
- Sí: maestros reales con dotación y herramientas, ventanería, fachadas, divisiones de baño, perfilería; luz de día o atardecer cálido; personas de la región. Imagen de referencia: cliente y maestro dándose la mano frente a una fachada vidriada (portada).
- No: fotos de banco genéricas o de otros países, obras mal hechas o sin seguridad (sin arnés en altura), logos de marcas de perfilería sin permiso.

### Aplicaciones
| Pieza | Medida | Qué usar |
|---|---|---|
| Ícono de la app (Android y PWA) | 512×512 / 192×192 | Símbolo principal |
| Foto de perfil en redes | 1080×1080 | Símbolo o versión redes |
| Portada de Facebook | 1640×624 | Portada oficial |
| Portada de Google Business | 1080×608 | Foto de obra + logo |
| Reels, TikTok, historias | 1080×1920 (9:16) | Luci + marca de agua; logo animado al cierre |
| Publicación de feed | 1080×1350 (4:5) | Foto real + titular Unbounded |
| Uniforme | Polo azul marino | Símbolo + ENGANCHE.APP en el pecho |

Video: música a volumen constante sin bajones entre clips; logo pequeño en una esquina todo el video; cierre con logo y frase 1 a 2 segundos.

La app se instala como PWA con el nombre "Enganche". Versión diagramada con imágenes: `ENGANCHE_MANUAL_DE_MARCA_PRESENTACION/Manual_de_Marca_Enganche_v2.pdf`.

## 3. Voz y tono

- Trato de **tú**, cordial y directo; español neutro, sin regionalismos que no se entiendan en otro país.
- Frases cortas, lenguaje del oficio ("maestro", "instalación", "producción", m², perfil, vidrio).
- Siempre se habla del trabajo y del pago con claridad; nunca se promete lo que la plataforma no hace (p. ej. avisos por WhatsApp mientras Meta no apruebe el canal).
- Con el gremio: respeto. Ante un error ajeno, primero cordialidad, luego la regla.
- Mensajes de moderación: saludo cordial, motivo concreto, camino para corregir. Ejemplo vigente en el aviso enviado el 2026-11-28.

## 4. Mensajes clave

1. "Conecta con tu próximo trabajo." (frase de marca)
2. "Publica tu trabajo y recibe postulaciones de maestros cerca de ti."
3. "Producción e instalación de aluminio y vidrio, con valores de referencia justos."
4. "Aquí se cuida el gremio: pago digno y ofertas reales."
5. Urgente: destaca una oferta para recibir postulaciones más rápido (promoción de lanzamiento hasta el 2026-12-22).

## 5. Usos correctos e incorrectos

- Correcto: azul de fondo con naranja en la acción, tipografía de la marca, fotos reales de obra.
- Incorrecto: cambiar la paleta, alargar o deformar el logo, usar el naranja sobre ámbar, mezclar con la identidad de La Ventanería en piezas de Enganche.
- Enganche y La Ventanería no se mezclan en la comunicación comercial.

## 6. Nombre y expansión a Latinoamérica (decisión pendiente)

**Riesgo identificado:** en México, "enganche" significa el pago inicial de una compra (casa, auto), lo que compite con la idea de la marca; en Ecuador puede ocurrir algo similar (por verificar). En Colombia funciona como "engancharse a un trabajo".

**Candidatos con dominio disponible** (consulta de registro del 2026-11-28; no es una verificación de marca):
`maestrovidrio.com`, `cristalero.app`, `alumihub.com`, `vidrihub.com`, `alumivia.com`, `manovidrio.com`, entre otros.

**Ruta de decisión:**
1. Elegir 3 finalistas.
2. Consultar marca en SIC (Colombia), IMPI (México) e IEPI (Ecuador).
3. Prueba con 10–15 maestros por país: ¿qué entiende al oír el nombre? ¿lo recuerda?
4. Decidir antes de aumentar la inversión en pauta y videos. Hasta entonces, Enganche sigue vigente en Colombia.

## 7. Control

Cualquier cambio de nombre, paleta, tipografía o personaje requiere aprobación de Dirección General y actualiza este documento y su versión.

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | 2026-11-28 | Primer borrador en texto |
| 2.0 | 2026-12-04 | Logo, área de protección, usos incorrectos, personajes, fotografía y aplicaciones; versión PDF con imágenes |
| 2.0 | 2026-12-06 | Aprobado por Dirección General. Luci queda como única modelo de la marca |
