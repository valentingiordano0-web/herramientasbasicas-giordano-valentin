# Trabajo Práctico Final — Distribución de petróleo (2026)

**Autor:** Valentín Giordano (trabajo grupal junto a Yanina Alejandra Abella)  
**Curso:** Herramientas básicas para el análisis de datos — UTN.BA Centro de e-Learning  
**Cohorte:** 2026

## Objetivo
Analizar la distribución de petróleo y existencias correspondientes al corte 2026 mediante un análisis exploratorio en Python y un tablero de visualización en Power BI, identificando destinos, provincias y empresas con mayor volumen.

## Enlaces y archivos
- **Dataset fuente:** [distribucion_de_petroleo.csv](./distribucion_de_petroleo.csv)
- **Notebook (EDA):** [TP_final.ipynb](./TP_final.ipynb) (también consultable en [nbviewer](https://nbviewer.org/) pegando la URL del repositorio)
- **Tablero (Power BI):** [Distribucion_Petroleo_2026.pbix](./Distribucion_Petroleo_2026.pbix) y [dashboard_pagina1.png](./dashboard_pagina1.png)

## Pasos realizados
1. Carga del archivo de distribución de petróleo y revisión inicial de columnas y tipos.
2. Separación del flujo activo frente a existencias (`Stock`) y revisión de registros rectificados o negativos.
3. Cálculo de concentraciones por destino, provincia y empresa, junto con visualizaciones en Python.
4. Construcción del tablero en Power BI (`.pbix`) y exportación de capturas de respaldo (`.png`).

## Fuentes bibliográficas e imágenes
- Fuente de datos: Datos Abiertos de Energía / Secretaría de Energía de la Nación — *Distribución de petróleo y existencias a fin de mes* (corte 2026), archivo `distribucion_de_petroleo.csv` ([Portal oficial](https://datos.gob.ar/dataset/distribucion-de-petroleo)).
- Capturas y gráficos del tablero: elaboración propia a partir del dataset indicado ([dashboard_pagina1.png](./dashboard_pagina1.png)).
- Documentación de referencia: [GitHub Docs](https://docs.github.com/) y [nbviewer](https://nbviewer.org/).
