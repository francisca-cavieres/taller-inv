# Fuentes focalizadas para fundamentar la brecha (Actividad 3)

El objetivo no es probar una ausencia universal de literatura, sino demostrar la diferencia entre: **(a)** registrar modos normales de operación, **(b)** adaptar detectores a cambios y **(c)** estimar el efecto de mayor cobertura de modos **a igual volumen benigno**, con pruebas compartidas.

| Estudio | Evidencia/alcance documentado | Qué aporta a la nueva pregunta | Límite que debe respetarse |
|---|---|---|---|
| Dadkhah et al. (2022), DOI `10.1109/PST55820.2022.9851966` | Dispositivos observados en etapas powered-on, idle, active e interaction | Antecedente directo para definir y anotar modos | No constituye, por sí mismo, la comparación causal de dos entrenamientos igualados |
| Pasquini et al. (2025), D-IoT, DOI `10.1109/IEEEDATA.2025.3549716` | Dataset con anotación temporal de estados idle e interaction y metadatos | Fundamenta que es posible documentar estados para análisis reproducible | La publicación describe y ofrece datos; no debe atribuirse el mismo experimento ni efecto en falsas alarmas |
| Rocher et al. (2021), DOI `10.3390/s21020527` | Distingue modelos incompletos de comportamiento legítimo y cambios de comportamiento observados | Marco conceptual para separar modos omitidos de concept drift | Estudia efectividad y drift de sistemas IoT; no es evidencia de magnitud de efecto con N fijo |
| Heartfield et al. (2020/2021), DOI `10.1109/TIFS.2020.3042049` | Detector adaptable a condiciones cambiantes de smart homes | Motiva falsas alarmas ante cambio legítimo | Su intervención de adaptación no es una manipulación de cobertura inicial con N constante |
| Xu et al. (2024), DOI `10.1109/TSUSC.2024.3386667` | Detección, interpretación y adaptación al concept drift en anomalías IoT | Sustenta relevancia del cambio de distribución normal | Drift temporal no equivale al contraste planeado de cobertura inicial |
| Iturbe-Araya y Rifà-Pous (2025), DOI `10.1007/s10922-025-09973-6` | Métricas de evaluación y optimización de detección no supervisada en Smart Homes | Fundamenta medir alarmas y detección evitando un único indicador | No atribuirle hallazgos sobre cobertura de modos a N fijo |

**Síntesis defendible:** los trabajos ofrecen evidencia sobre estados benignos, caracterización, adaptación y evaluación; para estas fuentes no se documenta la **misma comparación controlada** entre cantidad fija de tráfico y distinta cobertura de modos con idénticas sesiones de prueba. Esta es una **brecha delimitada en la selección examinada**, no una prueba de que nadie ha investigado un diseño equivalente.

**Fuente adicional verificada:** [D-IoT DOI](https://doi.org/10.1109/IEEEDATA.2025.3549716), [Rocher et al.](https://doi.org/10.3390/s21020527), [Xu et al.](https://doi.org/10.1109/TSUSC.2024.3386667), [Heartfield et al.](https://doi.org/10.1109/TIFS.2020.3042049).
