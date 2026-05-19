# CLAUDE.md — AUDITORIA SEO

## Propósito del proyecto

Proyecto de auditoría SEO para analizar páginas web, detectar problemas de posicionamiento y generar informes con recomendaciones priorizadas.

## Estructura del proyecto

```
AUDITORIA-SEO/
├── CLAUDE.md                  # Este archivo
├── informes/                  # Informes SEO generados (HTML, PDF, Markdown)
├── clientes/                  # Datos y análisis por cliente
└── plantillas/                # Plantillas reutilizables de informes
```

## Convenciones

- Todo el contenido en **español**
- Los informes se generan en HTML autocontenido (un solo archivo, sin dependencias externas)
- Cada cliente tiene su propia subcarpeta dentro de `clientes/`
- Nomenclatura de archivos: `cliente-nombre-YYYY-MM-DD.html`

## Flujo de trabajo habitual

1. Recibir URL del cliente a auditar
2. Analizar: SEO técnico, contenido, velocidad, móvil, estructura
3. Generar informe HTML con problemas detectados y prioridad (alta / media / baja)
4. Guardar en `informes/` o `clientes/nombre-cliente/`

## Tipos de análisis SEO que cubre

- **SEO técnico**: meta tags, títulos, canonical, robots.txt, sitemap, hreflang
- **Contenido**: densidad de palabras clave, headings, imágenes sin alt
- **Rendimiento**: Core Web Vitals, tiempo de carga, compresión
- **Móvil**: responsive design, viewport, usabilidad touch
- **Enlazado**: links rotos, estructura de URLs, redirecciones

## Stack habitual

- Claude Code (análisis y generación de informes)
- Skill `/skill-6-auditor-seo` (auditoría completa)
- Outputs: HTML autocontenido, Markdown

## Contexto de negocio

- Canal: La Tribu Divisual
- Audiencia: Emprendedores y agencias hispanohablantes
- Objetivo: ofrecer auditorías SEO profesionales como servicio o como recurso educativo
