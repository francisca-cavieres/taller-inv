# Bitácora de cambios — Actividad 2 experimental → Actividad 3

| Operación | Ubicación | Cambio realizado | Razón / criterio de la pauta |
|---|---|---|---|
| **Se conserva** | Título, pregunta, hipótesis y objetivo experimental del último manuscrito | Mismo contraste a N benigno fijo y resultados conjuntos: alarmas y detección | Respetar acuerdo con el profesor, coherencia de diseño 20 % |
| **Se refuerza** | Introduction y Literature Review | Agregadas referencias a anotación temporal de modos D-IoT y a modelos incompletos de conducta legítima (Rocher et al.) | Validar motivación de modos omitidos y diferenciarla de drift; evitar claims universales de novedad |
| **Se reemplaza y amplía** | Sección III. Research Methodology | Protocolo con unidad de observación (ventana) e inferencia (sesión/dispositivo), definición de seis etapas y entradas/salidas | Materiales y procedimiento 25 % |
| **Se agrega** | Step 1 | Esquema de sesiones, modos externos, datos autorizados, exclusiones y privacidad | Fuente, versión, acceso, restricciones de uso |
| **Se agrega** | Step 2 | Dos brazos L/H con N igual, transparencia de asignación, manifiesto de muestreo | Aislar cobertura de cantidad y dejar visible el trade-off de proporciones |
| **Se concreta** | Steps 3–4 | Isolation Forest fijo, escalado solo en train, calibración independiente compartida por regla del percentil 95 | Evitar leakage y comparadores ambiguos |
| **Se concreta** | Step 5 | Misma prueba en ambos brazos, FPR ventana, falsas alarmas episódicas/hora y TPR ataque | Evaluación y análisis 30 % |
| **Se concreta** | Step 6 | Diferencias pareadas y remuestreo a nivel de sesión, umbral de no inferioridad 5 pp para TPR, criterios direccionales | Unidades, variabilidad y criterio de interpretación antes de ver datos reales |
| **Se sustituye** | Figura metodológica | Seis cajas enlazadas con títulos iguales a notebook | Correspondencia manuscrito/código y lectura a tamaño final |
| **Se agrega** | `notebooks/Mode_Coverage_Protocol.ipynb` | Cuaderno con datos sintéticos generados, ejecución guardada, manifiestos, tabla LaTeX, gráfico PDF y auditoría | Entrega central Jupyter y ruta reproducible al resultado |
| **Se agrega** | Results: Synthetic Pipeline Check | Tabla y figura exportadas por notebook, marcadas explícitamente como demostración artificial | La pauta requiere maqueta o piloto; evitar atribuir resultados a laboratorio |
| **Se reemplaza** | Matriz de coherencia del anexo | Cada objetivo vinculado a paso del notebook y archivo concreto con regla de interpretación | Matriz exigida en Actividad 3 |
| **Se fusiona** | Anexo previo de cambios y pendientes | Único anexo de evolución metodológica, sin lista de pendientes ni datos ficticios | Integración del manuscrito y pedido de que pendientes solo aparezcan en el chat |
| **Se mantiene delimitado** | Limitaciones | Solo un dispositivo, sesiones independientes, controles y posibles confusiones por distribución | Validez y viabilidad 15 % |
| **No se inventa** | GitHub | No se agrega URL inexistente ni se afirma acceso a repositorio privado | El enlace es requisito explícito; el usuario debe crear/autorizar el repositorio y suministrar URL |

**Nota de transparencia:** los parámetros del chequeo artificial (N=240, ventana de 10 s, tres modos sintéticos, semilla 20261204) no definen las condiciones finales del laboratorio. El margen TPR de cinco puntos porcentuales es una tolerancia operacional explicitada para el protocolo, no evidencia empírica ni un estándar universal. El resultado sintético visible es desfavorable a la reducción de falsas alarmas: se conserva porque demuestra que el cálculo no presupone un efecto favorable.
