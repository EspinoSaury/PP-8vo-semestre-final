# Proyecto Prototípico: ciencia de datos para el riesgo en carteras hipotecarias indexadas a UMA

Versión final y actualizada de todos los entregables (corte: 7 de diciembre de 2026). Todas las cifras salen de una base sintética calibrada con datos públicos del Infonavit; ninguna fila corresponde a una persona real.

## Qué entrega cada materia

| Materia | Avance final (PDF) | Material de respaldo |
|---|---|---|
| Documento final del proyecto | `00_Documento_final/00_Documento_final_proyecto_UMA.pdf` | |
| Visión general | `00_Avance_final_por_materia/00_General_vision_modelos_y_pruebas.pdf` | `00_Avance_final_por_materia/figuras/` |
| Analítica de Negocios | `00_Avance_final_por_materia/01_Analitica_de_Negocios_avance_final.pdf` | `01_Analitica_de_Negocios/` (resolución del incidente, Business Case, código, tablero) |
| Planeación y Gestión de Proyectos | `00_Avance_final_por_materia/02_Planeacion_y_Gestion_avance_final.pdf` | `02_Planeacion_y_Gestion_de_Proyectos/` (plan de recuperación, valor ganado, anexo Gantt/PERT/Kanban, matriz de herramientas) |
| Cómputo Cognitivo | `00_Avance_final_por_materia/03_Computo_Cognitivo_avance_final.pdf` | `03_Computo_Cognitivo/` (asistente con voz, LoRA, sentimientos, seguridad del asistente) |
| Cómputo de Alto Rendimiento | `00_Avance_final_por_materia/04_Computo_de_Alto_Rendimiento_avance_final.pdf` | `04_Computo_de_Alto_Rendimiento/` (informe técnico, código y mediciones) |
| Ciberseguridad | `00_Avance_final_por_materia/05_Ciberseguridad_avance_final.pdf` | `05_Ciberseguridad/` (estrategia, detector, pruebas de ataque, simulacro) |

## Otros productos

- `06_Producto3_Propuesta_de_intervencion/`: propuesta de reestructura y simulador corregido (E046 a E049).
- `07_Dashboard_Producto4/`: tablero ejecutivo (Power BI, datos y guía).
- `08_Modelo_oficial_y_datos/`: modelo oficial, generador y base v5, registro de experimentos y huellas SHA-256. El documento de bases de datos, versiones y glosario está en `00_Avance_final_por_materia/06_Bases_de_datos_versiones_y_glosario.pdf`.
- `09_Presentacion/`: presentación vigente (v4) y guiones.
- `10_Material_complementario/`: video del chatbot e imagen del resumen ejecutivo.

## Reproducibilidad

- La base oficial es la v5 (45 mil créditos sintéticos, 2017 a 2025). Su huella está en `08_Modelo_oficial_y_datos/MANIFEST_SHA256.csv`.
- Cada experimento (E000 a E055) se registra en `08_Modelo_oficial_y_datos/REGISTRO_EXPERIMENTOS.csv`.
- Los experimentos fijan semilla y partición temporal (entrenamiento 2017 a 2020, calibración 2021, prueba 2022 a 2024).

## Qué no se incluye

Versiones anteriores de los PDF, versiones antiguas de la presentación (v1 a v3 y la inicial) y la primera simulación del Producto 3 (`simulacion_v5`, sustituida por la corregida E046).
