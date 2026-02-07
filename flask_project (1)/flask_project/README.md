# 🚀 PROYECTO FLASK - LOGIN Y REGISTRO

## 📁 Estructura del Proyecto

```
flask_project/
├── app.py                          # Archivo principal de Flask
├── templates/                      # Carpeta con archivos HTML
│   ├── login.html
│   ├── register.html
│   ├── index.html
│   ├── mi_perfil.html
│   ├── recuperar_contraseña.html
│   └── restablecer_contraseña.html
└── static/                         # Carpeta con archivos CSS
    ├── style.css
    └── perfil.css
```

## ⚙️ INSTALACIÓN

### 1. Instala las dependencias necesarias:

```bash
pip install flask
pip install flask-bcrypt
pip install pymongo
pip install sendgrid
pip install itsdangerous
```

### 2. Configura tus credenciales en `app.py`:

**Línea 14-16**, reemplaza con tus datos:

```python
MONGODB_URI = "mongodb+srv://<usuario>:<contraseña>@cluster0.w19hmj8.mongodb.net/?appName=Cluster0"
SENDGRID_API_KEY = "TU_API_KEY_DE_SENDGRID"
SENDGRID_FROM_EMAIL = "tu_email@gmail.com"
```

**IMPORTANTE:** 
- Reemplaza `<usuario>` y `<contraseña>` en la URI de MongoDB
- Obtén tu API Key de SendGrid en: https://sendgrid.com/
- Usa el email que verificaste en SendGrid

## 🚀 EJECUTAR EL PROYECTO

1. Abre una terminal en la carpeta del proyecto
2. Ejecuta:

```bash
python app.py
```

3. Abre tu navegador en: `http://127.0.0.1:5000/login`

## 🔐 FUNCIONALIDADES

✅ **Registro de usuarios**
- Validación de email único
- Contraseñas hasheadas con bcrypt
- Redirección automática después del registro

✅ **Inicio de sesión**
- Autenticación segura
- Sesiones persistentes
- Mensajes de error informativos

✅ **Página principal**
- Solo accesible con sesión iniciada
- Dashboard con opciones
- Navegación a perfil

✅ **Perfil de usuario**
- Muestra información del usuario
- Email registrado
- Botón para volver

✅ **Recuperar contraseña**
- Envío de email con enlace
- Token temporal (1 hora)
- Restablecimiento seguro

✅ **Cerrar sesión**
- Limpia la sesión
- Redirección al login

## 🌐 RUTAS DISPONIBLES

- `/` → Página de inicio (redirige según estado de sesión)
- `/login` → Inicio de sesión
- `/registro` → Registro de nuevo usuario
- `/pagina_principal` → Dashboard principal (requiere login)
- `/mi_perfil` → Perfil del usuario (requiere login)
- `/recuperar_contrasena` → Recuperar contraseña
- `/restablecer_contrasena/<token>` → Restablecer contraseña con token
- `/logout` → Cerrar sesión

## ⚠️ SOLUCIÓN DE PROBLEMAS

### Problema: Página en blanco
**Causa:** Archivos HTML vacíos
**Solución:** Usa los archivos que vienen en este proyecto

### Problema: Error de MongoDB
**Causa:** Credenciales incorrectas
**Solución:** Verifica tu URI de MongoDB en app.py

### Problema: No llegan los emails
**Causa:** API Key de SendGrid incorrecta o email no verificado
**Solución:** 
1. Verifica tu API Key en SendGrid
2. Verifica tu email remitente en SendGrid
3. Revisa la consola para ver el error específico

### Problema: Error 404
**Causa:** Archivos no están en las carpetas correctas
**Solución:** Asegúrate de que:
- Los HTML estén en `templates/`
- Los CSS estén en `static/`

## 🔒 SEGURIDAD

**NUNCA subas a GitHub o compartas públicamente:**
- API Keys de SendGrid
- URI de MongoDB con credenciales
- Claves secretas

**Usa variables de entorno en producción:**

1. Crea un archivo `.env`:
```
MONGODB_URI=tu_uri_aqui
SENDGRID_API_KEY=tu_key_aqui
SECRET_KEY=tu_clave_secreta_aqui
```

2. Instala python-dotenv:
```bash
pip install python-dotenv
```

3. En app.py:
```python
from dotenv import load_dotenv
import os

load_dotenv()

app.secret_key = os.getenv('SECRET_KEY')
MONGODB_URI = os.getenv('MONGODB_URI')
SENDGRID_API_KEY = os.getenv('SENDGRID_API_KEY')
```

4. Añade `.env` a `.gitignore`

## 📝 NOTAS

- Los archivos tienen encoding UTF-8 para soportar tildes
- Las contraseñas se hashean con bcrypt antes de guardarse
- Las sesiones expiran al cerrar el navegador
- El token de recuperación expira en 1 hora

## 🎨 PERSONALIZACIÓN

Puedes personalizar los estilos editando:
- `static/style.css` → Estilos generales, login, registro
- `static/perfil.css` → Estilos del perfil de usuario

Colores principales:
- Primario: #667eea
- Secundario: #764ba2
- Gradiente: linear-gradient(135deg, #667eea 0%, #764ba2 100%)

## ✅ TODO ESTÁ LISTO

Solo necesitas:
1. Instalar las dependencias
2. Configurar tus credenciales en app.py
3. Ejecutar `python app.py`
4. ¡Disfrutar de tu aplicación!

---

**¿Problemas?** Revisa la consola de Flask y del navegador (F12) para más detalles.
