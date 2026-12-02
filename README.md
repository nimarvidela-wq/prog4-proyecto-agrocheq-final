# AgroCheq — Sistema de Gestión y Control de Cheques

## Integrantes
- **Nicolás Videla** *(Modalidad individual)*: Diseño UX/UI, maquetado semántico y responsive, desarrollo frontend en React (gestión de estado, formularios controlados, filtros y reportes) y desarrollo backend API REST con Node.js, Express y persistencia en JSON.

## Descripción
**AgroCheq** es una aplicación web diseñada para empresas agropecuarias y comercios que necesitan centralizar el seguimiento de cheques recibidos o emitidos. Resuelve el problema del control manual en planillas dispersas, calculando automáticamente el plazo legal de **30 días corridos** desde la fecha de pago para alertar vencimientos próximos, consolidar saldos por proveedor y banco, y exportar reportes a Excel (CSV).

## Enlaces del Proyecto
- **Aplicación en producción (Vercel):** https://agro-cheq-react.vercel.app
- **API REST en producción (Render):** https://agrocheq-api.onrender.com
- **Prototipo interactivo (Figma):** [Ver prototipo en Figma](https://www.figma.com/make/b8VshNnAbmX5qm7QBAL8oC/AgroChequ?t=7mDiO6z
1yw2ttgn6-20&fullscreen=1)

## Estructura del Repositorio
```text
prog4-proyecto-agrocheq-final/
├── backend/          # API REST en Node.js + Express con almacenamiento JSON
├── frontend/         # Aplicación SPA en React + Vite
├── capturas/         # Evidencia visual en escritorio y móvil
└── README.md         # Documentación del proyecto