![Logo Institucional](https://github.com/JonatanBogadoUNLZ/PPS-Jonatan-Bogado/blob/9952aac097aca83a1aadfc26679fc7ec57369d82/LOGO%20AZUL%20HORIZONTAL%20-%20fondo%20transparente.png)

# Relevamiento y documentación técnica de una máquina CNC para perforado de postes plásticos

📄 **Informe de PPS:** [Informe_PPS_CNC_Postes_Toranzo.pdf](INFORMES/Informe_PPS_CNC_Postes_Toranzo.pdf)

🎥 **Video de la máquina:** [https://youtube.com/shorts/TjBbxfzjxcI](https://youtube.com/shorts/TjBbxfzjxcI)

**Tipo:** PPS
**Año:** 2026 — **Cuatrimestre:** 2C

**Carrera:** Ingeniería Mecatrónica

**Materia / Curso:** Práctica Profesional Supervisada

**Docente / Cátedra:** Ing. Cristian Lukaszewicz (tutor académico)

**Tutor institucional:** Roberto Smith (Straplas)

**Modalidad:** Empresa privada — Straplas, taller de operaciones

**Autor/es:** TORANZO, Lucas Martín

![Vista general de la máquina](MULTIMEDIA/fotos/14_vista_general_maquina.jpg)

---

## Introducción / Objetivo

**Contexto:**
Straplas fabrica postes de material plástico pensados para reemplazar los postes de madera que usa Telecentro en el tendido de su red en la vía pública. Para perforarlos, el taller de operaciones diseñó y armó una máquina CNC de casi 16 m de largo, construida con perfiles y chapas de recupero y con el control electrónico provisto por un proveedor externo.

**Problema a resolver:**
la máquina solo estaba definida por bocetos hechos a mano, sin cotas completas ni un modelo que reflejara la estructura tal como fue construida. Sin esa documentación es difícil mantenerla, reemplazar piezas o replicarla.

**Objetivo general:**
relevar la estructura real de la máquina, modelarla en SolidWorks y generar los planos que la documentan.

**Objetivos específicos:**
- Medir en el taller la bancada, la estructura superior, las patas y las uniones.
- Identificar los perfiles comerciales y los componentes normalizados utilizados.
- Modelar las piezas y el ensamble completo en SolidWorks.
- Generar los planos del bastidor, la estructura superior y el conjunto.

---

## Índice
- [Brief](#brief)
- [Descripción técnica](#descripción-técnica)
- [Arquitectura del sistema](#arquitectura-del-sistema)
- [Instrucciones de uso](#instrucciones-de-uso)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Listado de componentes](#listado-de-componentes)
- [Esquemáticos / Planos](#esquemáticos--planos)
- [Fotos / Videos](#fotos--videos)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Autor](#autor)
- [Licencia](#licencia)

---

## Brief

**One-liner:**
documentación técnica completa (modelo 3D y planos) de una máquina CNC de 16 m que perfora postes plásticos, armada en el taller de Straplas a partir de bocetos a mano.

**Elevator pitch:**
este proyecto (tipo **PPS**, **2026 2C**) resuelve **la falta de documentación de una máquina CNC construida en el taller** mediante **el relevamiento dimensional, el modelado 3D y la generación de planos normalizados**.
Está orientado al **taller de operaciones de Straplas** y permite **mantener, reparar y replicar la máquina con información confiable**.
Se implementa con **SolidWorks y normas IRAM de dibujo técnico** y se valida **contrastando los planos con la máquina real**.

### Problema
- **Contexto:** taller de operaciones de una empresa que fabrica postes plásticos.
- **Dolor principal:** la máquina se construyó con materiales de recupero a partir de bocetos a mano; no había planos ni modelo 3D.
- **Impacto:** dificultad para mantenimiento, reemplazo de piezas, mejoras y réplicas.

### Solución propuesta
- **Qué hace (features):**
  - Modelo 3D en SolidWorks de la estructura real y del ensamble completo.
  - Planos del bastidor, la estructura superior, el conjunto y un prototipo de un tramo de 3 m.
  - Informe con la descripción de cada subconjunto y sus especificaciones.
- **Cómo lo hace (alto nivel):** bocetos existentes → relevamiento en el taller → modelado 3D → planos → verificación contra la máquina.
- **Valor diferencial:** documenta la máquina tal como fue construida, incluyendo los perfiles de recupero realmente usados.

### Alcance
**Incluye:**
- Relevamiento y modelado de la estructura mecánica (bastidor, estructura superior, guías, cremallera, cabezal y contrapunto).
- Planos en PDF y archivos de SolidWorks.

**No incluye:**
- El diseño del sistema de control electrónico, provisto e instalado por un proveedor externo.

### Estado del proyecto
- **Madurez:** documentación terminada y verificada contra la máquina.
- **Qué hay hoy:** modelo 3D completo, cuatro planos e informe final.
- **Próximos pasos:** incorporar la documentación del sistema de control del proveedor.

### Demo rápida
- **Video:** [https://youtube.com/shorts/TjBbxfzjxcI](https://youtube.com/shorts/TjBbxfzjxcI)
- **Fotos:** carpeta `MULTIMEDIA/fotos/`.
- **Instrucciones express (2 minutos):**
  1) Abrir el plano del conjunto: `PLANOS/04_Ensamblaje_Conjunto.pdf`.
  2) Ver las fotos en `MULTIMEDIA/fotos/` para comparar con la máquina real.
  3) Con SolidWorks, abrir `CAD/Modelos Nuevos/Ensamblaje Conjunto.SLDASM`.

---

## Descripción técnica

La máquina tiene una configuración tipo pórtico de bancada larga. El poste se sujeta entre un cabezal y un contrapunto, y un carro se desplaza a lo largo de una estructura superior llevando el electrohusillo de perforado.

- **Bastidor:** dos largueros de perfil UPN 120 sobre patas de perfil L 127 × 127 × 6,35 mm soldadas a chapas de base de 5 × 127 × 374 mm, con una separación de 2000 mm entre patas. Largo total 15 710 mm, ancho 1100 mm y altura de bancada 740 mm.
- **Estructura superior:** viga reticulada de tubo 100 × 100 × 5 mm con soldadura de garganta a = 5 mm, sobre columnas de perfil L 80 × 80 × 6 mm.
- **Eje X:** carro sobre guías lineales HIWIN HGR35R3000H (rieles de acero de 3000 mm montados en tramos), accionado por piñón y cremallera de módulo 3.
- **Eje Z:** cabezal de perforado con tornillo de bolas sobre soportes BK15 / BF15.
- **Eje A:** el cabezal gira el poste para perforar en distintas caras sin desmontarlo.
- **Portacables:** bandeja de chapa plegada y cadena portacables que acompañan al carro.

El relevamiento se hizo en el taller, módulo por módulo, para evitar que los errores de medición se acumularan a lo largo de los casi 16 m. Los perfiles de recupero se identificaron con su equivalente comercial. Primero se modeló un prototipo de un tramo de 3 m para definir la arquitectura del modelo y después la estructura completa.

El detalle de cada subconjunto, las especificaciones y los desafíos del relevamiento están en el [informe](INFORMES/Informe_PPS_CNC_Postes_Toranzo.pdf).

---

## Arquitectura del sistema

**Entradas:**
- Programa de perforado en código G (ver `CODIGO/`).
- Comandos del operario desde el tablero de control.

**Procesamiento / Control:**
- Controlador CNC y drivers provistos por un proveedor externo.

**Salidas (actuadores):**
- Eje X: servomotor HIWIN con reductor planetario PF115, piñón y cremallera.
- Eje Z: tornillo de bolas.
- Eje A: giro del poste en el cabezal (cuarto eje).
- Electrohusillo ELTE TMPE4 con pinza ER32.

**Interfaz:**
- Tablero de control de la máquina.

---

## Instrucciones de uso

### Requisitos previos
- Visor de PDF para los planos.
- SolidWorks para abrir los modelos 3D.

### Puesta en marcha
1) Clonar o descargar el repositorio.
2) Abrir los planos desde `PLANOS/`.
3) Para los modelos 3D, abrir en SolidWorks `CAD/Modelos Nuevos/Ensamblaje Conjunto.SLDASM`.

### Uso
- **Ensambles:** los archivos de `CAD/Modelos Nuevos/` usan piezas de `CAD/06-Straplas-proyecto15m/`. Las dos carpetas tienen que quedar una al lado de la otra y con esos nombres para que SolidWorks encuentre las referencias.
- **Programa CNC:** `CODIGO/9MR300-M0-Telecentro.ngc` es el programa que usa la empresa para perforar los postes de Telecentro. Su funcionamiento se explica en `CODIGO/README.md`.

### Troubleshooting
- **Problema:** SolidWorks no encuentra una pieza al abrir un ensamble. → **Solución:** verificar que no se haya renombrado ninguna carpeta de `CAD/`, o indicar la carpeta en *Herramientas > Opciones > Ubicaciones de archivos > Documentos referenciados*.

---

## Tecnologías utilizadas
- **Diseño mecánico:** SolidWorks (piezas, ensambles y planos).
- **Dibujo técnico:** normas IRAM (formatos, rótulo, escalas y acotación).
- **Control de la máquina:** CNC de proveedor externo, programado en código G.
- **Componentes normalizados:** guías lineales HIWIN, perfiles UPN y L.

---

## Listado de componentes

| Componente | Cantidad | Modelo / Especificación | Función |
|---|---:|---|---|
| Largueros de bancada | 2 | Perfil UPN 120 | Soporte longitudinal del poste |
| Patas | — | Perfil L 127 × 127 × 6,35 mm sobre chapa 5 × 127 × 374 mm | Apoyo del bastidor |
| Columnas | — | Perfil L 80 × 80 × 6 mm | Soporte de la estructura superior |
| Estructura superior | 1 | Tubo 100 × 100 × 5 mm | Viga portarriel |
| Guías lineales | — | HIWIN HGR35R3000H | Guiado del eje X |
| Patines | — | HIWIN HGW35CC | Carro sobre las guías |
| Cremallera | — | Módulo 3, acero SAE 1045 rectificada | Transmisión del eje X |
| Piñón | 1 | Engranaje recto módulo 3 | Transmisión del eje X |
| Servomotor y reductor | 1 | HIWIN con reductor planetario PF115 L1-10 | Accionamiento del eje X |
| Soportes de tornillo de bolas | 1 + 1 | BK15 / BF15 | Eje Z |
| Electrohusillo | 1 | ELTE TMPE4 14/2, pinza ER32 | Perforado |
| Cadena portacables | 1 | 370-100-70 | Conducción de cables del carro |
| Cabezal y contrapunto | 1 + 1 | Punto cónico / contrapunto con volante | Sujeción y giro del poste |

---

## Esquemáticos / Planos
- Ensamble preliminar, prototipo de un tramo de 3 m (A3, 1:50) → `PLANOS/01_Ensamble_Preliminar_Prototipo.pdf`
- Bastidor (A3, 1:50) → `PLANOS/02_Bastidor.pdf`
- Estructura superior (A4, 1:75) → `PLANOS/03_Estructura_Superior.pdf`
- Ensamblaje conjunto (A2, 1:50) → `PLANOS/04_Ensamblaje_Conjunto.pdf`

![Isométrica del ensamble](MULTIMEDIA/renders/isometrica_ensamblaje_conjunto.png)

---

## Fotos / Videos
- Video de la máquina → [https://youtube.com/shorts/TjBbxfzjxcI](https://youtube.com/shorts/TjBbxfzjxcI)
- Vista general → `MULTIMEDIA/fotos/14_vista_general_maquina.jpg`
- Cabezal → `MULTIMEDIA/fotos/17_cabezal_cuarto_eje.jpg`
- Contrapunto → `MULTIMEDIA/fotos/16_contrapunto.jpg`
- Pata del bastidor → `MULTIMEDIA/fotos/05_pata_perfiles_L_sobre_chapa_base.jpg`
- Cremallera → `MULTIMEDIA/fotos/12_cremallera.jpg`

| | |
|---|---|
| ![Cabezal](MULTIMEDIA/fotos/17_cabezal_cuarto_eje.jpg) | ![Contrapunto](MULTIMEDIA/fotos/16_contrapunto.jpg) |
| ![Pata](MULTIMEDIA/fotos/05_pata_perfiles_L_sobre_chapa_base.jpg) | ![Cremallera](MULTIMEDIA/fotos/12_cremallera.jpg) |

---

## Estructura del repositorio
- `CAD/` — Modelos de SolidWorks: `Modelos Nuevos/` (hechos en la PPS) y `06-Straplas-proyecto15m/` (modelos previos de la empresa que usan los ensambles).
- `CODIGO/` — Programa CNC de perforado de postes.
- `MULTIMEDIA/` — Fotos de la máquina y vistas del modelo 3D.
- `PLANOS/` — Planos en PDF.
- `DATASHEET/` — Hojas de datos de la cremallera, los engranajes y el electrohusillo.
- `INFORMES/` — Informe final de la PPS.

---

## Autor
**TORANZO, Lucas Martín**

---

## Licencia
Uso académico. Los modelos de la carpeta `CAD/06-Straplas-proyecto15m/` y el programa CNC pertenecen a Straplas.

---

## About (descripción corta del repositorio)

**PPS — Documentación CNC postes plásticos — FI-UNLZ — 2026 2C — Toranzo**
