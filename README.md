# Consultora BA 2026

Sitio web corporativo profesional para Consultora BA - Business Intelligence & Control de Gestión.

Construido con **Astro 5**, **React 19** y **Tailwind CSS 4**.

## 🎨 Características

- ✅ Diseño responsive profesional (móvil, tablet, desktop)
- ✅ Animaciones suaves y transiciones modernas
- ✅ Formulario de contacto con validación TypeScript
- ✅ Sistema de diseño coherente con CSS variables
- ✅ Sección de casos de uso interactivos
- ✅ Perfiles de equipo con hover effects
- ✅ Optimizado para SEO y performance
- ✅ Navegación móvil con menú hamburguesa

## 🚀 Estructura del Proyecto

```
bizarre-belt/
├── public/
│   └── images/              # Imágenes estáticas
├── src/
│   ├── components/
│   │   ├── Navbar.astro     # Navegación con menú móvil
│   │   ├── Hero.astro       # Hero con stats y CTA
│   │   ├── Services.astro   # Cards de servicios
│   │   ├── UseCases.astro   # Casos de uso (4 tarjetas)
│   │   ├── About.astro      # Información corporativa
│   │   ├── Team.astro       # Equipo con perfiles
│   │   ├── ContactForm.tsx  # Formulario con validación
│   │   └── Footer.astro     # Footer completo
│   ├── lib/
│   │   └── utils.ts         # Utilidades
│   ├── pages/
│   │   └── index.astro      # Página principal
│   └── styles/
│       └── global.css       # Sistema de diseño + Tailwind
├── astro.config.mjs
└── package.json
```

## 📦 Instalación

```bash
npm install
```

## 🏃 Desarrollo

```bash
npm run dev
```

## 🎨 Sistema de Diseño

### Paleta de Colores

- **Primary**: `#384259` (Azul corporativo)
- **Accent**: `#6366f1` (Índigo moderno)
- **Gradientes personalizados** por sección
- **Sombras multinivel** para profundidad

### Imágenes requeridas en `/public/images/`:

**Casos de Uso:**
- `decision-tools.jpg` - Herramientas para decisiones (ajedrez)
- `organize-numbers.jpg` - Ordenar números (dashboard)
- `process-optimization.jpg` - Optimización de procesos (planificación)
- `growth-profitability.jpg` - Crecimiento y rentabilidad (gráficos)

**Hero:**
- `compass.png` - Imagen principal del hero

## 📧 Contacto

- **Email**: contacto@consultoraba.com
- **Teléfono**: +54 9 11 3623-5586

## 🧞 Comandos

| Comando                   | Acción                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Instala dependencias                            |
| `npm run dev`             | Inicia servidor local en `localhost:4321`      |
| `🌐 Despliegue en Vercel

Este proyecto está optimizado para desplegarse en Vercel:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/patohed/consultoraba2026)

### Configuración automática:
- **Framework**: Astro
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Install Command**: `npm install`

## 🧞 Comandos

| Comando           | Acción                                      |
| :---------------- | :------------------------------------------ |
| `npm install`     | Instala dependencias                        |
| `npm run dev`     | Inicia servidor local en `localhost:4321`   |
| `npm run build`   | Construye para producción en `./dist/`      |
| `npm run preview` | Vista previa del build localmente           |

## 📧 Contacto

**Consultora BA**
- Buenos Aires, Argentina
- Email: contacto@consultoraba.com
- Tel: +54 9 11 3623-5586

---

Hecho con ❤️ en Buenos Aires | Powered by Astro + React + Tailwind