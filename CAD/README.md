# CAD

## Modelos Nuevos/

Modelos de SolidWorks hechos durante la PPS.

| Archivo | Tipo | Descripción |
|---|---|---|
| Ensamblaje Conjunto.SLDASM | Ensamble | Máquina completa |
| Ensamblaje Conjunto.SLDDRW | Dibujo | Plano del ensamble completo |
| EnsamEjeX.SLDASM | Ensamble | Eje X (carro, guías y cremallera) |
| EnsamEjeZ.SLDASM | Ensamble | Eje Z (cabezal de perforado) |
| Ensamblaje Soporte Superior.SLDASM | Ensamble | Estructura superior con sus soportes |
| Estructura_Principal_Solid.SLDPRT | Pieza | Bastidor (bancada) |
| Bastidor.SLDDRW | Dibujo | Plano del bastidor |
| Estructura_Superior.SLDPRT | Pieza | Viga reticulada superior |
| Estructura Superior.SLDDRW | Dibujo | Plano de la estructura superior |
| Riel_Estirado.SLDPRT | Pieza | Riel guía HGR35 en su longitud de montaje |
| Planchuela_Riel_50x5mm.SLDPRT | Pieza | Planchuela de apoyo del riel |
| Cremallera_Nueva.SLDPRT | Pieza | Cremallera del eje X |
| Cremallera_Nueva_fin.SLDPRT | Pieza | Tramo final de la cremallera |
| BandejaPortaCadena.SLDPRT | Pieza | Bandeja portacables plegada |
| PataFundicionRedonda.SLDPRT | Pieza | Pata de fundición |
| Motor0.5HP_90S_RIGHT.SLDPRT | Pieza | Motor de 0,5 HP (modelo de catálogo) |
| Preliminar Conjunto - Corregir perfiles y acabados.SLDDRW | Dibujo | Plano del prototipo preliminar |

## 06-Straplas-proyecto15m/

Modelos que la empresa ya tenía antes de la PPS. Se incluyen solo los que usan los ensambles y dibujos de `Modelos Nuevos/`, más algunos relacionados directamente con la estructura relevada:

| Grupo | Archivos |
|---|---|
| Ensambles de la máquina | EnsamMaquina, EnsamBastidor, EnsamEjeX, EnsamEjeZ, EnsamCobertorMotores, Ensam-BrazoPortacadena |
| Estructura | Tubos 100 × 100 (TuboExtruc100_100 y variantes), planchuelas, Poste500 |
| Eje X | CremalleraMod3, engranajes módulo 3, escuadra y bridas del motor X (`EscuadraMx/`) |
| Eje Z | Tractor-EjeZ, placas del eje Z, electrohusillos, escuadra y bridas del motor Z (`EscuadraMz/`) |
| Cuarto eje | Ensamblaje del cajón del 4.º eje y sus tapas (`05-Cajon4eje/`) |
| Accionamientos | Conjunto servo y reductor planetario HIWIN (`HIWIN_20250312_161434/`) |
| Componentes comerciales | Guías HGR35, patín HGW35, soportes BK15 y BF15 (`00-Elementos_Instables/01-HIWIN/`) |
| Portacables y cobertores | Bandeja, cadena, brazo y tapas portacadena, cobertores de motores |
| Planos de la empresa | `Planos/EnsamBastidor.SLDDRW`, `01-PlanosLaser/PDFplanos/BandejaPortaCadenaPlegado.pdf` |

Las dos carpetas conservan sus nombres y su ubicación relativa originales a propósito: los ensambles de `Modelos Nuevos/` buscan estas piezas por ruta relativa. Si se renombra o se mueve alguna carpeta, SolidWorks no las encuentra.
