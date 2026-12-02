# Estado del proyecto

Tablero corto del avance. El proyecto cumplió sus cuatro objetivos específicos. Se actualiza los viernes en la noche, con el corte de la semana. La bitácora
completa hasta el 24 de octubre de 2026 (lecturas de avance, decisiones, riesgos cerrados y discrepancias)
está en [`Documentos/historial/ESTADO_bitacora.md`](Documentos/historial/ESTADO_bitacora.md), y el
recorrido semana a semana en [`CRONOLOGIA.md`](Documentos/DocumentoFinal/CRONOLOGIA.md).

| | |
|---|---|
| **Semana en curso** | 30 de noviembre al 6 de diciembre de 2026, fuera del cronograma planificado, que llega hasta S32: correcciones de los jurados sobre el documento final |
| **Fecha de corte** | 2026-12-02. Correcciones de los jurados aplicadas en [`main_definitivo.pdf`](Documentos/DocumentoFinal/main_definitivo.pdf) (72 hojas, 57 numeradas), de las marcas a mano de Jaime Vitola sobre el PDF del 27 de noviembre y de las de Vladimir sobre el del 11 de noviembre: justificación, metodología de desarrollo, criterios del protocolo, por qué solo diez pruebas, las dificultades del edificio Gregorio en desarrollo y en discusión, las baterías en las limitaciones de la medición, «Fuente: autores.» en las 35 tablas y figuras, las ecuaciones 2.1 y 2.2 discutidas en el texto, menos negrita, los preliminares fuera del índice y un pase de saltos de página. Las 16 correcciones están en [`CORRECCIONES_2026-11-11.md`](Documentos/DocumentoFinal/CORRECCIONES_2026-11-11.md), §11. Corte anterior, 2026-11-15: correcciones del director del 13 de noviembre. **Sin registro de S32 y S33**, que incluyen la demostración a los jurados del 19 de noviembre. |
| **Último entregable formal** | Semana 29 ([`Entregable_semana_29.tex`](Documentos/Entregables/Entregable_semana_29.tex) y su versión [`.md`](Documentos/Entregables/Entregable_semana_29.md)) |
| **Documento final** | Compila en el portátil, sin errores ([`DocumentoFinal/`](Documentos/DocumentoFinal/)): la versión definitiva es [`main_definitivo.pdf`](Documentos/DocumentoFinal/main_definitivo.pdf), con 57 páginas numeradas y 72 hojas, las dos dedicatorias, las correcciones del director del 11, el 12 y el 13 de noviembre y las de los jurados del 2 de diciembre. El director pidió bajarlo a 60 hojas y todavía está en 72. La versión que se le entregó para revisión está en el commit `8fa9f2a`; `main.pdf`, `main_60.pdf`, `main_propuesta.pdf` y `main_integrada.pdf` son versiones anteriores o alternativas. La revisión de referencias y redacción del 4 de noviembre está en [`REVISION_2026-11-04.md`](Documentos/DocumentoFinal/REVISION_2026-11-04.md). |

## Objetivos específicos

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="sitio/paginas/img/readme_objetivos_oscuro.png">
  <img alt="Los cuatro objetivos específicos cumplidos: arquitectura funcional (10 de 10 requisitos), plataforma robótica (6 de 6), interfaz para el usuario (6 de 6) y evaluación experimental (7 de 7)" src="sitio/paginas/img/readme_objetivos_claro.png">
</picture>

| Objetivo | Evidencia principal |
|---|---|
| OE1 · Arquitectura funcional | Coordinación y relevo en simulación y con los vehículos |
| OE2 · Plataforma con dos vehículos | Locomoción, sensado, odometría y red medidos en campo |
| OE3 · Interfaz web | Confirmación de cambio de piso y cancelación, probadas en teléfono con los vehículos |
| OE4 · Evaluación | 30 misiones en simulación y 9 de 9 con los vehículos ([`S27_campana_rf27.md`](Documentos/Evidencia/S27_campana_rf27.md)) |

Matriz completa en [`REQUISITOS.md`](Documentos/REQUISITOS.md): los 36 requisitos verificados. RNF-03 (operación en condiciones controladas) se cerró el 27 de octubre: en la campaña solo estuvieron en el pasillo los dos autores, que hicieron de usuario.

## Pendiente

1. Documento final: bajarlo de 72 a 60 hojas, como pidió el director. Los candidatos son la matriz de los 36 requisitos (página y media) y la tabla de antecedentes (dos páginas).
2. Documento final: confirmar el título de la secretaria de la facultad y la grafía de los nombres en la hoja de autoridades, que se copiaron de la lista oficial.
3. Presentación de la sustentación (primera semana de diciembre): `Presentacion_proyecto_definitivo.pptx`, 43 diapositivas y notas del orador de 19 min 34 s; falta la revisión de los autores. Queda fuera del repositorio porque pesa 116 MB, más de lo que admite GitHub.
4. Registro de misión: la etapa de cancelación sale como `8` y no como `CANCELANDO`.
5. Imagen `coordinador_jazzy` del portátil: reconstruirla con el agente nuevo.
6. Siete archivos de código copiados en los vehículos citan en comentarios la ruta vieja de planes ya
   movidos a `historial/`; se actualizan en los dos vehículos la próxima vez que estén encendidos.
