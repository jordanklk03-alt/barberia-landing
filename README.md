# Barbería Premium - Landing Page

Una landing page moderna, elegante y optimizada para una barbería premium en República Dominicana.

## 🎯 Características

- ✅ Diseño premium y moderno
- ✅ Responsive completo (móvil, tablet, desktop)
- ✅ Animaciones suaves y scroll effects
- ✅ Galería de trabajos
- ✅ Sistema de testimonios
- ✅ Integración con WhatsApp
- ✅ Mapa embebido
- ✅ SEO optimizado
- ✅ Performance optimizado
- ✅ Listo para Netlify

## 🛠️ Stack Tecnológico

- **Astro** - Framework estático ultra-rápido
- **TailwindCSS** - Estilos y diseño responsivo
- **JavaScript Vanilla** - Animaciones y interactividad

## 📁 Estructura

```
src/
├── components/       # Componentes reutilizables
│   ├── Header.astro
│   ├── Hero.astro
│   ├── Services.astro
│   ├── Gallery.astro
│   ├── About.astro
│   ├── Testimonials.astro
│   ├── Location.astro
│   └── Footer.astro
├── layouts/          # Layouts
│   └── Layout.astro
├── pages/            # Páginas
│   └── index.astro
└── styles/           # Estilos globales
    └── global.css
```

## 🚀 Desarrollo Local

```bash
# Instalar dependencias
pnpm install

# Iniciar servidor de desarrollo
pnpm dev

# Construir para producción
pnpm build

# Previsualizar build
pnpm preview
```

## 🎨 Personalización

### Cambiar Número de WhatsApp

Busca `18095551234` en todos los archivos y reemplázalo con tu número.

### Cambiar Información de la Barbería

- **Nombre**: Busca "Barbería Premium" en los componentes
- **Dirección**: Actualiza en `Location.astro`
- **Horarios**: Modifica en `Location.astro`
- **Equipo**: Edita en `About.astro`

### Cambiar Colores

Los colores están definidos en `tailwind.config.mjs`:

```javascript
colors: {
  'barber-dark': '#0a0a0a',
  'barber-gold': '#d4af37',
  'barber-accent': '#1a1a1a',
}
```

### Cambiar Imágenes

Las imágenes están en los componentes. Reemplaza las URLs con tus propias imágenes.

## 📱 Secciones Incluidas

1. **Header** - Navegación sticky con logo y botón de reserva
2. **Hero** - Sección principal con CTA
3. **Servicios** - 6 servicios con precios
4. **Galería** - Trabajos y transformaciones
5. **Sobre Nosotros** - Historia y equipo
6. **Testimonios** - 6 testimonios verificados
7. **Ubicación** - Dirección, horarios y mapa
8. **Footer** - Enlaces y redes sociales

## 🔧 Configuración de Netlify

El proyecto ya incluye `netlify.toml` configurado. Solo necesitas:

1. Subir a GitHub
2. Conectar con Netlify
3. Netlify detectará automáticamente la configuración

## 📊 Optimizaciones

- Imágenes optimizadas (WebP)
- Lazy loading
- Code splitting
- CSS minificado
- Compresión de assets
- Cache headers configurados

## 🌐 SEO

- Meta tags optimizados
- Estructura semántica HTML5
- Open Graph tags
- Sitemap automático (Astro)
- Robots.txt

## 📞 Soporte

Para cambios o personalizaciones, edita los componentes en `src/components/`.

## 📄 Licencia

Código abierto - Libre para usar y personalizar.

---

**Creado con ❤️ para barbería premium dominicana**
