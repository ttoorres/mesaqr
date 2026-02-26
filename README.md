# 🍽️ MesaQR – Guía completa para subir a internet GRATIS

## Archivos del proyecto

```
mesaqr/
├── index.html          ← Landing page principal
└── pages/
    ├── menu.html       ← Vista del cliente (escanea el QR)
    ├── admin.html      ← Panel de administración
    └── cocina.html     ← Pantalla para el equipo de cocina
```

---

## 🚀 Cómo subir a internet GRATIS (paso a paso)

Vamos a usar **GitHub Pages** — completamente gratuito, sin tarjeta de crédito.

---

### PASO 1 — Instalar Git

#### Windows:
1. Ve a https://git-scm.com/download/win
2. Descarga e instala (opciones por defecto)
3. Abre "Git Bash" o "Terminal"

#### Mac:
```bash
# Abre Terminal y ejecuta:
xcode-select --install
# o instala Homebrew: https://brew.sh y luego:
brew install git
```

#### Linux (Ubuntu/Debian):
```bash
sudo apt update && sudo apt install git
```

---

### PASO 2 — Crear cuenta en GitHub

1. Ve a **https://github.com**
2. Clic en "Sign up"
3. Elige un nombre de usuario (importante: este irá en tu URL)
4. Verifica tu email

---

### PASO 3 — Crear el repositorio

1. En GitHub, clic en el **+** (arriba a la derecha) → "New repository"
2. Nombre: `mesaqr` (o como quieras)
3. Marca **"Public"** (necesario para GitHub Pages gratis)
4. NO marques "Add README" ni nada más
5. Clic en **"Create repository"**

---

### PASO 4 — Configurar Git en tu ordenador

Abre una terminal y escribe (cambia con tus datos):
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

---

### PASO 5 — Subir los archivos

Navega hasta la carpeta del proyecto y ejecuta:
```bash
# Entrar a la carpeta del proyecto
cd ruta/a/mesaqr

# Inicializar Git
git init

# Añadir todos los archivos
git add .

# Hacer el primer commit
git commit -m "Primer commit - MesaQR"

# Conectar con GitHub (cambia TU_USUARIO por tu usuario de GitHub)
git remote add origin https://github.com/TU_USUARIO/mesaqr.git

# Subir los archivos
git branch -M main
git push -u origin main
```

Cuando pida usuario/contraseña:
- Usuario: tu usuario de GitHub
- Contraseña: usa un **Token** (ver nota abajo)

> **Nota sobre el token**: GitHub ya no acepta contraseñas normales.
> Ve a: GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token
> Marca "repo" y genera. Copia ese token y úsalo como contraseña.

---

### PASO 6 — Activar GitHub Pages

1. En tu repositorio en GitHub → **Settings**
2. En el menú lateral → **Pages**
3. En "Source" → selecciona **"Deploy from a branch"**
4. Branch: **main** / Folder: **/ (root)**
5. Clic en **Save**
6. Espera 1-2 minutos

¡Tu web estará en: `https://TU_USUARIO.github.io/mesaqr`! 🎉

---

## 🔄 Actualizar la web en el futuro

Cuando cambies archivos:
```bash
git add .
git commit -m "Descripción del cambio"
git push
```
Los cambios se ven online en 1-2 minutos.

---

## 🌐 Dominio personalizado (opcional, gratis con Freenom o de pago)

Si quieres `www.mesaqr.es` en vez del dominio de GitHub:

1. Compra o consigue un dominio (Namecheap, GoDaddy, etc.)
2. En GitHub Pages → "Custom domain" → escribe tu dominio
3. En tu proveedor DNS añade estos registros:
   ```
   A     @    185.199.108.153
   A     @    185.199.109.153
   A     @    185.199.110.153
   A     @    185.199.111.153
   CNAME www  TU_USUARIO.github.io
   ```
4. Activa "Enforce HTTPS" en GitHub Pages

---

## 📱 Generar QR para cada mesa

1. Ve a **https://qr-code-generator.com** (gratis)
2. Tipo: URL
3. URL: `https://TU_USUARIO.github.io/mesaqr/pages/menu.html?mesa=1`
   - Cambia `?mesa=1` por `?mesa=2`, `?mesa=3`, etc. para cada mesa
4. Descarga en PNG o SVG
5. Imprime y plastifica

---

## 📋 URLs del sistema

Una vez desplegado:

| Vista | URL |
|-------|-----|
| 🏠 Landing | `https://TU_USUARIO.github.io/mesaqr/` |
| 📱 Menú cliente (Mesa 1) | `https://TU_USUARIO.github.io/mesaqr/pages/menu.html?mesa=1` |
| 💻 Panel Admin | `https://TU_USUARIO.github.io/mesaqr/pages/admin.html` |
| 🍳 Cocina | `https://TU_USUARIO.github.io/mesaqr/pages/cocina.html` |

---

## 💡 Próximos pasos para el negocio real

Para monetizar y escalar MesaQR necesitarás:

1. **Base de datos real**: Firebase (gratis hasta cierto volumen) o Supabase
2. **Backend**: Para que los pedidos lleguen de verdad a cocina
3. **Autenticación**: Para que cada restaurante tenga su cuenta
4. **Pagos**: Stripe (cobrar la suscripción mensual)

Opciones de stack gratuito para empezar:
- **Firebase** (Google) — base de datos en tiempo real, hosting, auth — plan gratis generoso
- **Vercel** — hosting con funciones serverless — gratis para proyectos personales/pequeños
- **Netlify** — alternativa a Vercel

---

## 🆘 Problemas comunes

**"Permission denied" al hacer push:**
→ Usa el token de GitHub como contraseña (ver Paso 5)

**La web sale en blanco:**
→ Espera 2-3 minutos. GitHub Pages tarda en activarse

**"Failed to fetch" o errores de red:**
→ Verifica que el repositorio sea público

**Los estilos no cargan:**
→ Asegúrate de que las rutas en el HTML sean relativas (../pages/ no /pages/)
