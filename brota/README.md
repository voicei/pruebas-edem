# Brota 🌱

Tracker de huerto urbano. Dibujas el plano a escala de tu terraza, balcón o huerto, apuntas tus plantas, riegos y el análisis de la tierra, y la app te dice qué hacer hoy. Incluye red social, asistente de voz y panel de administración.

**App en producción:** https://brota-delta.vercel.app
**Administración:** https://brota-delta.vercel.app/admin.html (solo cuentas con rol de administrador)

## Qué hace
- **Plano a escala** con bancales, jardineras, mesas y macetas arrastrables. Cada planta es un círculo con carita que cambia según su estado (contenta, con sed, con frío, con calor, con sal).
- **Tareas de hoy** calculadas con el tiempo real, el tipo de tierra, el sol y el estado de cada planta.
- **Análisis de tierra:** pH, nitrógeno, hierro, potasio y sal, con soluciones sencillas.
- **Cuenta de usuario** con confirmación por email. El huerto se guarda en la nube y cada usuario solo ve el suyo.
- **Asistente de voz** (ElevenLabs, en español) que conoce el huerto del usuario y responde con sus datos.
- **Red social:** actividad de amigos, me gusta, comentarios y privacidad (de momento con amigos de ejemplo).
- **Panel de administración:** usuarios, huertos y plantas.

## Tecnología
| Parte | Servicio |
|---|---|
| Web | HTML, CSS y JavaScript (una sola página, sin build) |
| Alojamiento | Vercel |
| Base de datos y cuentas | Supabase (Auth + Postgres con RLS) |
| Correo de confirmación | Brevo (SMTP) |
| Datos de un tercero | Open-Meteo (tiempo), fuente citada en pantalla |
| Voz | ElevenLabs Agents |

## Datos de terceros
El tiempo viene de [Open-Meteo](https://open-meteo.com) (licencia CC BY 4.0, uso no comercial). Si falla, la app lo avisa y deja elegir el tiempo a mano.

## Seguridad
- Las claves secretas **no están** en el repositorio. Solo la clave pública de Supabase, que está pensada para ir en el cliente.
- Todas las tablas tienen RLS: cada usuario solo lee y escribe su huerto; solo un administrador ve el de los demás.
- El rol de administrador solo se cambia desde una función de base de datos que comprueba que quien lo pide ya es administrador.
- Al cerrar sesión, el huerto se borra del navegador y una cuenta nueva no hereda datos de la anterior.

## Estructura
- `index.html`: la aplicación.
- `admin.html`: el panel de administración.

## Limitaciones conocidas
- Los amigos de la pestaña Amigos son de ejemplo.
- El correo de confirmación puede llegar a Spam (se envía desde una dirección de Brevo, no desde un dominio propio).
- La estimación del pH de la zona no está disponible (servicio externo en pausa).

## Equipo
Marc, Andrea, Alejandra y Jorge.
