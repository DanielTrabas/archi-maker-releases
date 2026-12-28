<p align="center">
  <img src="assets/archimaker-logo.png" alt="ArchiMaker" width="112" />
</p>

<h1 align="center">ArchiMaker — Releases Oficiales</h1>

<p align="center">
  <strong>Estudio nativo multiplataforma en Rust para diseño de arquitecturas Cloud, documentación técnica profesional e Infraestructura como Código (IaC).</strong>
</p>

<p align="center">
  <a href="https://github.com/DanielTrabas/archi-maker-releases/releases/latest"><img src="https://img.shields.io/badge/Última%20versión-v0.12.1-0284c7?style=for-the-badge" alt="Última versión v0.12.1" /></a>
  <img src="https://img.shields.io/badge/Plataformas-macOS%20%7C%20Windows%20%7C%20Linux-0f172a?style=for-the-badge" alt="Plataformas" />
  <a href="https://github.com/DanielTrabas/archi-maker-releases/tree/ayuda"><img src="https://img.shields.io/badge/Guías%20PDF-Rama%20ayuda-f59e0b?style=for-the-badge" alt="Guías PDF" /></a>
</p>

---

## ¿Qué es ArchiMaker?

**ArchiMaker** es una aplicación autocontenida escrita en **Rust** diseñada para arquitectos de soluciones, equipos de ingeniería y docencia en arquitectura Cloud. Permite diseñar diagramas editables de nivel profesional, redactar documentación técnica enriquecida (`SPEC.md`), exportar informes PDF A4 listos para entregar y generar código determinista de despliegue en la nube, todo desde un único ejecutable ligero y sin dependencias externas (sin Node.js ni Python).

### Capacidades clave

- **Canvas de Arquitectura 100 % Editable y Capas:** contenedores redimensionables, conectores arrastrables con 4 puertos y enrutado Bezier/ortogonal/recto, formato tipográfico por objeto, capas con visibilidad independiente y sincronización bidireccional con **ArchiMaker DSL**.
- **Más de 1.600 Iconos Oficiales Pre-cargados (`AWS`, `Azure` y `GCP`):** listos desde el primer arranque, junto con importación persistente de librerías ZIP propias y catálogos de componentes en Markdown/JSON.
- **IA Local Privada (Ollama) y Modelos Frontera por API:** autodetección de modelos locales cuantizados en Ollama con streaming NDJSON sin timeouts, además de soporte para perfiles API (OpenAI/compatibles, Groq, OpenRouter, Claude y Google Gemini) y conexión/exposición **MCP (Model Context Protocol)**.
- **Documentación Técnica `SPEC.md` y Exportación PDF A4 Editorial:** vista enriquecida editable (Lato + Fira Mono), ficha de metadatos (`Creado por | Fecha | Detalle`), tabla de componentes automática, diagrama vectorial transparente escalado a A4, portada limpia, índice, pie de página y **Anexos** (DSL + código IaC si se ha generado).
- **Traducción Rápida en Segundo Plano (`ES / EN / FR / IT`):** barra de porcentaje real en vivo, cancelación instantánea y 3 motores seleccionables en Ajustes (**Ollama rápido dedicado**, **LibreTranslate AGPLv3** con protección de Markdown o **Perfil API rápido**).
- **Generador Determinista de Infraestructura como Código (IaC):** validación *pre-flight* interactiva y exportación validada a **Terraform / OpenTofu (HCL)**, **AWS CloudFormation (YAML)**, **Azure Bicep** y **GCP Config Connector (YAML)** en paquete `.zip`.
- **Actualizador Seguro con Snapshots, Rollback y Backup Portable:** verificación en modo depuración (`--self-test --debug`), reinicio automático en caliente y exportación/restauración completa del workspace en `.zip`.

---

## Descarga Directa — Última Versión (`v0.12.1` · 2026-12-28)

Consulta todos los detalles y archivos en la página de la release: [**v0.12.1**](https://github.com/DanielTrabas/archi-maker-releases/releases/tag/v0.12.1)

| Sistema Operativo | Arquitectura | Instalador Recomendado | Paquete Portable / Auto-Update |
| :--- | :--- | :--- | :--- |
| **macOS** | Apple Silicon (M1–M4 / `arm64`) | [ArchiMaker-v0.12.1-macos-arm64.dmg](https://github.com/DanielTrabas/archi-maker-releases/releases/download/v0.12.1/ArchiMaker-v0.12.1-macos-arm64.dmg) | [ArchiMaker-v0.12.1-macos-arm64-portable.zip](https://github.com/DanielTrabas/archi-maker-releases/releases/download/v0.12.1/ArchiMaker-v0.12.1-macos-arm64-portable.zip) |
| **macOS** | Intel (`x86_64`) | [ArchiMaker-v0.12.1-macos-x86_64.dmg](https://github.com/DanielTrabas/archi-maker-releases/releases/download/v0.12.1/ArchiMaker-v0.12.1-macos-x86_64.dmg) | [ArchiMaker-v0.12.1-macos-x86_64-portable.zip](https://github.com/DanielTrabas/archi-maker-releases/releases/download/v0.12.1/ArchiMaker-v0.12.1-macos-x86_64-portable.zip) |
| **Windows** | 64-bit (`x86_64`) | [ArchiMaker-v0.12.1-windows-x86_64-setup.exe](https://github.com/DanielTrabas/archi-maker-releases/releases/download/v0.12.1/ArchiMaker-v0.12.1-windows-x86_64-setup.exe) | [ArchiMaker-v0.12.1-windows-x86_64-portable.zip](https://github.com/DanielTrabas/archi-maker-releases/releases/download/v0.12.1/ArchiMaker-v0.12.1-windows-x86_64-portable.zip) |
| **Linux** | 64-bit (`x86_64` · Debian/Ubuntu y genérico) | [ArchiMaker-v0.12.1-linux-x86_64.deb](https://github.com/DanielTrabas/archi-maker-releases/releases/download/v0.12.1/ArchiMaker-v0.12.1-linux-x86_64.deb) | [ArchiMaker-v0.12.1-linux-x86_64.tar.gz](https://github.com/DanielTrabas/archi-maker-releases/releases/download/v0.12.1/ArchiMaker-v0.12.1-linux-x86_64.tar.gz) |

---

## Guías de Ayuda e Instalación (PDF)

Las guías oficiales en PDF se mantienen versionadas en la rama dedicada [**`ayuda`**](https://github.com/DanielTrabas/archi-maker-releases/tree/ayuda) y también se adjuntan en cada Release:

- **Guía de Uso Completa (PDF ilustrado):**
  - Versión actual (`v0.12.1`): [ArchiMaker-Guia-de-Uso.pdf](https://github.com/DanielTrabas/archi-maker-releases/blob/ayuda/latest/ArchiMaker-Guia-de-Uso.pdf) · [Descargar desde Release](https://github.com/DanielTrabas/archi-maker-releases/releases/download/v0.12.1/ArchiMaker-Guia-de-Uso.pdf)
- **Guía de Instalación para Alumnos + Ollama (PDF):**
  - Versión actual (`v0.12.1`): [ArchiMaker-Guia-Instalacion-Alumnos.pdf](https://github.com/DanielTrabas/archi-maker-releases/blob/ayuda/latest/ArchiMaker-Guia-Instalacion-Alumnos.pdf) · [Descargar desde Release](https://github.com/DanielTrabas/archi-maker-releases/releases/download/v0.12.1/ArchiMaker-Guia-Instalacion-Alumnos.pdf)
- **Histórico de guías por versión:** [Explorar rama `ayuda`](https://github.com/DanielTrabas/archi-maker-releases/tree/ayuda)

---

## Instalación Rápida

### macOS (`.dmg`)
1. Descarga el `.dmg` correspondiente a tu Mac (**Apple Silicon `arm64`** o **Intel `x86_64`**).
2. Ábrelo y arrastra **ArchiMaker.app** a la carpeta **Aplicaciones**.
3. La primera vez, haz clic derecho sobre `ArchiMaker.app` → **Abrir** (o *Ajustes del Sistema → Privacidad y Seguridad → Abrir de todas formas*).
4. Tus diagramas y configuraciones se guardan de forma persistente en `~/Library/Application Support/io.archimaker.ArchiMaker/`.

### Windows (`Setup.exe` o `.zip` portable)
1. Ejecuta `ArchiMaker-v0.12.1-windows-x86_64-setup.exe` (no requiere permisos de administrador y permite elegir el puerto HTTP local durante la instalación).
2. Si prefieres no instalar nada, descomprime el `.zip` portable y abre `Iniciar_ArchiMaker.bat`.

### Linux (`.deb` o `.tar.gz`)
- **Debian / Ubuntu:**
  ```bash
  sudo apt install ./ArchiMaker-v0.12.1-linux-x86_64.deb
  ```
- **Genérico (`.tar.gz`):** descomprime el archivo y ejecuta `./install.sh` (te permitirá elegir el puerto local).

### IA Local Recomendada (Opcional, 100 % Offline)
Si quieres generar diagramas, documentación y traducciones sin depender de APIs externas:
1. Instala **[Ollama](https://ollama.com)**.
2. Descarga un modelo recomendado:
   ```bash
   ollama pull qwen2.5-coder:7b
   # Opcional: modelo ligero muy rápido para traducir SPEC.md en segundos
   ollama pull qwen3:4b
   ```
3. Abre ArchiMaker y el modelo aparecerá detectado automáticamente en la barra superior.

---

## Historial de Versiones

| Versión | Fecha | Novedades Principales | Guías PDF |
| :--- | :---: | :--- | :---: |
| [**v0.12.1**](https://github.com/DanielTrabas/archi-maker-releases/releases/tag/v0.12.1) | 2026-12-28 | Relevo automático de puerto entre versiones, reinicio en caliente tras actualizar o hacer rollback, traducción en segundo plano con 3 motores, PDF A4 editorial con anexos y más de 1.600 iconos oficiales AWS/Azure/GCP integrados. | [Guías PDF](https://github.com/DanielTrabas/archi-maker-releases/tree/ayuda/v0.12.1) |

---

<p align="center">
  Creado por <strong>Daniel Trabas</strong> (<a href="https://www.linkedin.com/in/dtrabas/">LinkedIn</a>) y <strong>Google Antigravity</strong> · Distribución automatizada desde el proyecto ArchiMaker.
</p>
