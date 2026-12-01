# Sistema de Gestión de Biblioteca Pública Municipal

Proyecto de la actividad integradora — Caso 1: Biblioteca.
Arquitectura basada en dos servicios contenedorizados (web y agente), con
Supabase PostgreSQL como base de datos administrada.

## Componentes

| Servicio | Descripción | Puerto |
|----------|-------------|--------|
| `Supabase` | PostgreSQL administrado — usuarios, libros, préstamos y reservas | externo |
| `agent`  | Agente de IA (Agent Development Kit) que recomienda libros | interno, no publicado |
| `web`    | Aplicación Flask — gestión de usuarios/libros/préstamos y UI de recomendaciones | 5000 |

## Requisitos previos

- Docker y Docker Compose instalados.
- Un proyecto de Supabase y su cadena de conexión PostgreSQL.
- Las direcciones de correo del personal que podrá iniciar sesión.
- Una API key de Google AI Studio (https://aistudio.google.com/apikey) para que
  el agente ADK pueda usar el modelo Gemini. Sin esta key, el resto del sistema
  (usuarios, libros, préstamos) funciona normalmente; solo la pantalla de
  "Recomendaciones" requiere el agente activo.

## Puesta en marcha

```bash
cp .env.example .env
```

En Windows PowerShell, usa `Copy-Item .env.example .env`. Docker Compose lee
`.env`, no `.env.example`; edita ese archivo y reemplaza los valores de ejemplo
antes de ejecutar `docker compose up --build`.

Genera dos secretos distintos con
`python -c "import secrets; print(secrets.token_hex(32))"` y configura
`SECRET_KEY` y `AGENT_SHARED_TOKEN` en `.env`; añade también las cuentas de
personal a `ALLOWED_EMAILS`. Estos valores son obligatorios para iniciar.

Configura `DATABASE_URL` con la conexión "Session pooler" de Supabase,
`SUPABASE_URL` y `SUPABASE_ANON_KEY` desde Project Settings > API. `GOOGLE_API_KEY`
activa el agente Gemini. Para SMTP con STARTTLS usa `SMTP_PORT=587`; para TLS
implícito, `SMTP_PORT=465`. Configura SMTP o usa `RESEND_API_KEY` y `EMAIL_FROM`.

```bash
docker compose up --build
```

La aplicación web queda disponible en `http://localhost:5000`.
El servicio del agente solo es accesible desde la red interna de Docker.

Si pruebas por HTTP local sin TLS, establece `SESSION_COOKIE_SECURE=0`;
en cualquier despliegue HTTPS debe permanecer en `1`.

El acceso administrativo usa Supabase Auth con correo y contraseña. Ejecuta el
SQL de `db/init.sql` en Supabase, configura `SUPABASE_URL` y la clave pública
`SUPABASE_ANON_KEY`, y añade a `ALLOWED_EMAILS` los correos autorizados. La
aplicación permite registrar o iniciar sesión solo con esos correos; valida cada
sesión contra Supabase Auth. También se recomienda desactivar registros públicos
en Supabase Auth. Las tablas tienen RLS habilitado sin políticas para `anon` ni
`authenticated`; la aplicación accede a PostgreSQL como `postgres` mediante
`DATABASE_URL`.

## Estructura del proyecto

```
biblioteca-proyecto/
├── docker-compose.yml
├── .env.example
├── db/
│   └── init.sql            # SQL PostgreSQL para ejecutar en Supabase
├── web/                     # app Flask (usuarios, libros, préstamos)
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── app.py
│   ├── templates/
│   └── static/
└── agent/                   # agente de IA con ADK
    ├── Dockerfile
    ├── requirements.txt
    ├── agent.py             # definición del LlmAgent
    └── main.py              # servicio FastAPI que expone el agente
```

## Flujo del agente de IA

1. La app web (`/recomendaciones`) envía el usuario, el mensaje y el `session_id`.
2. `agent/main.py` consulta el historial en Supabase PostgreSQL y conserva la sesión
  mediante `InMemoryRunner` para permitir preguntas de seguimiento.
3. El `LlmAgent` usa `buscar_libros_disponibles` y `verificar_disponibilidad` como
  tools reales con function calling; no recibe un catálogo estático inyectado.
4. La pantalla acepta lenguaje natural, como "quiero algo de terror corto", y
  muestra un mensaje amigable si Gemini no está disponible.

## Notas para la entrega

- Sustituye todos los valores de ejemplo en `.env` antes de iniciar el proyecto.
- Las notificaciones usan SMTP si `SMTP_HOST` y `SMTP_FROM` están configurados; si no, se hace fallback a Resend con `RESEND_API_KEY` y `EMAIL_FROM`. Sin ningún proveedor configurado, la gestión funciona normalmente.
- Ejecuta `db/init.sql` en el SQL Editor de Supabase para crear tablas y datos de ejemplo.
- El contenedor web usa Gunicorn con un worker para evitar iniciar un hilo de
  notificaciones por worker. Mantén una sola instancia del servicio web si
  utilizas ese programador en memoria.
- No se necesita un contenedor local de base de datos; `DATABASE_URL` es obligatoria.
