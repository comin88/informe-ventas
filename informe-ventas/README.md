# Informes de Ventas IA — Para PYMEs

Aplicación web para generar informes de ventas automáticos con inteligencia artificial.

## Cómo publicar en Vercel (5 minutos)

### Opción A — Desde la web (más fácil, sin instalar nada)

1. Ve a **https://vercel.com** y crea una cuenta gratuita
2. En el dashboard haz clic en **"Add New Project"**
3. Elige **"Deploy from existing code"** → selecciona **"Browse"**
4. Sube la carpeta entera (index.html + vercel.json)
5. Haz clic en **Deploy** — en 30 segundos tendrás tu URL

### Opción B — Desde terminal (si tienes Node.js instalado)

```bash
npm install -g vercel
cd informe-ventas
vercel
```

Sigue los pasos del asistente. Al final te dará una URL como:
`https://informe-ventas-tu-nombre.vercel.app`

---

## Personalizar para cada cliente

Para adaptar la app a un cliente concreto, edita estas líneas en `index.html`:

```html
<!-- Cambia el nombre por defecto de la empresa -->
<input id="empresa" value="NOMBRE DE TU CLIENTE S.L." ...

<!-- Cambia el sector -->
<input id="sector" value="Sector del cliente" ...
```

También puedes cambiar los datos de ejemplo (ventas, productos, clientes) buscando el objeto `state` en el `<script>`.

---

## Estructura del proyecto

```
informe-ventas/
├── index.html      ← Toda la aplicación en un solo archivo
└── vercel.json     ← Configuración de despliegue
```

---

## Tecnologías usadas

- HTML + CSS + JavaScript puro (sin frameworks)
- Chart.js — gráficas
- SheetJS (XLSX) — importar Excel
- API de Claude (Anthropic) — generación del informe con IA

---

## Notas importantes

- La app llama directamente a la API de Claude desde el navegador
- Para producción con muchos clientes, considera crear un backend propio que gestione la API key
- El plan gratuito de Vercel permite hasta 100GB de tráfico/mes (más que suficiente para empezar)
