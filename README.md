# ✦ LUMINA Studio — 3D Path Tracing PBR + Copiloto IA + Físicas

> **Esculpe dioramas 3D fotorrealistas en el navegador con luz física real, Fusión Orgánica SDF, Físicas 3D y Copiloto Creativo Multimodal.**

🔗 **Pruébalo en vivo (PC y móvil):** [https://k-n-u-m.github.io/RENDER/](https://k-n-u-m.github.io/RENDER/)

---

## Características Principales

### 1. Motor de Path Tracing PBR en WebGL 2 (Sin dependencias)
- **Integrador Monte Carlo HDR (`RGBA32F` / `RGBA16F`)** con muestreo de microfacetas GGX VNDF, Fresnel-Schlick, refracción dieléctrica con absorción volumétrica Beer-Lambert y Next Event Estimation (NEE) para luces de estudio, sol atmosférico y objetos emisivos.
- **Bloom HDR multi-pasada + ACES Filmic Tone Mapping** + **Denoiser bilateral interactivo**.
- **Geometría analítica + Fusión Orgánica SDF (`smin`) y Sustracción Booleana:** combina esferas, cubos biselados, cilindros, conos, toroides y cápsulas con **fusión líquida tipo arcilla/mercurio** y **tallado booleano de huecos**.
- **12 materiales PBR de lujo:** Diamante prismático, Ópalo dicroico (iridiscencia sin ruido), Oro 24K, Cromo, Cobre, Cristal, Esmeralda, Hielo, Obsidiana, Laca, Mate y Neón HDR.

### 2. Copiloto Creativo v2 (Visión Multimodal + Memoria)
- **Visión real de la escena (`👁 Visión + Pulido`):** captura el render del viewport para que Gemini vea la obra real y ejecute un bucle de **auto-pulido visual en 2 pasadas**.
- **Señala y Habla + Parches quirúrgicos:** selecciona cualquier pieza y pide cambios específicos (*"haz esto de neón cian y súbelo"*) sin alterar el resto de la escena.
- **Grimorio 3D (Memoria Creativa + ADN de Estilo):** guarda tus obras con miniatura en `localStorage`, aprende tus gustos y recupera tus mejores referencias automáticamente (*RAG local*, exportable en `.json`).
- **5 Personalidades de Director Creativo** + **✨ Crítica del Director** en 1 clic + **🖼 Mood-to-3D** desde imagen de referencia.

### 3. Modo Juguete Viral: Físicas 3D + Grabador de Reels
- **Motor de físicas 3D (`⚡ Físicas` / tecla `F`):** gravedad real, colisiones objeto-objeto y con paredes/suelo, **agarrar y lanzar con el cursor**, **Gravedad Cero (`0G`)**, **💥 Explosión Caos** y audio táctil procedural Web Audio.
- **🎬 Grabador de Reel (`9:16`, `1:1`, `16:9`):** renderiza clips acumulados en **MP4 / WebM** con órbita 360°, amanecer, *rack focus* o **explosión física a cámara lenta**.
- **↗ Enlaces compartibles (`#s=...`):** comparte y remixa cualquier diorama en 1 clic sin backend.

---

## Atajos de Teclado
- `Arrastrar` / `Pinch`: Orbitar y Zoom (en modo Físicas, arrastra cualquier objeto para **agarrarlo y lanzarlo**)
- `F`: Activar / pausar Físicas 3D
- `H`: Modo Cine (oculta la interfaz)
- `R`: Centrar cámara
- `Ctrl+Z` / `Ctrl+Shift+Z`: Deshacer / Rehacer
- `Supr`: Eliminar pieza seleccionada