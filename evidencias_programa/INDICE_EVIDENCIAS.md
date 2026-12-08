# Índice de Evidencias Visuales y Numéricas (`calc_dirigible`)

Paquete completo de evidencias generado a partir del registro definitivo [`especf_optm_hist/historico_dirigible_2026-11-27_def.json`](../especf_optm_hist/historico_dirigible_2026-11-27_def.json) (`id = f53b37f3b5`, `modelo_version = v2`, *Score 42.01*, `0` alertas de diseño) para ser integrado directamente en `main.tex` (cuerpo principal $\le 8$ páginas + Anexo 4) en un equipo sin el programa instalado.

> **Nota para impresión en PDF / LaTeX:** Todas las gráficas solicitadas cuentan con su versión nativa del programa (tema oscuro en `evidencias_programa/`) **y** su versión vectorial rasterizada de alto contraste sobre **fondo blanco puro** dentro de [`impresion_claro/`](./impresion_claro/) (`2×` retina PNG). Se recomienda usar las versiones de `impresion_claro/` en las figuras de resultados y flujo de `main.tex` cuando se imprima o exporte a PDF.

---

## 1. Inventario de Archivos Solicitados (`solicitud_evidencias_programa.md`)

### A. Gráficas Prioritarias

| Archivo (Tema Oscuro) | Versión Fondo Blanco (Impresión) | Resolución (`px`) | Gráfica / Panel | Ubicación sugerida en `main.tex` |
| :--- | :--- | :---: | :--- | :--- |
| [`g4_capas_cd.png`](./g4_capas_cd.png) | [`impresion_claro/g4_capas_cd_claro.png`](./impresion_claro/g4_capas_cd_claro.png) | `2960 × 1048` | `G4` Paneles C y D (`0/0 → 4/4` capas) | Cuerpo (Sección 3.2) |
| [`g7_dron_vs_dirigible.png`](./g7_dron_vs_dirigible.png) | [`impresion_claro/g7_dron_vs_dirigible_claro.png`](./impresion_claro/g7_dron_vs_dirigible_claro.png) | `2960 × 1570` | `G7` Panel B (Dirigible vs. Dron Puro) | Cuerpo (Sección 3.4) |
| [`g7_t2_optima.png`](./g7_t2_optima.png) | [`impresion_claro/g7_t2_optima_claro.png`](./impresion_claro/g7_t2_optima_claro.png) | `2960 × 1568` | `G7` Panel A ($T_2$ vs. $Q_p, E_{\text{tot}}, V, -10\,\text{K}$) | Cuerpo (Sección 3.4) o Anexo 4 |
| [`g6_silueta_masas.png`](./g6_silueta_masas.png) | [`impresion_claro/g6_silueta_masas_claro.png`](./impresion_claro/g6_silueta_masas_claro.png) | `2960 × 918` | `G6` Panel B (Silueta $L \times D$ y desglose $m_{\text{tot}}$) | Cuerpo (Sección 3.2) o Anexo 4 |
| [`g2_sustentacion.png`](./g2_sustentacion.png) | [`impresion_claro/g2_sustentacion_claro.png`](./impresion_claro/g2_sustentacion_claro.png) | `2960 × 924` | `G2` Panel A (Reparto $88.5\%$ aire / $11.5\%$ rotores + $F_{\text{exc}}$) | Anexo 4 |
| [`g5_balance_termico.png`](./g5_balance_termico.png) | [`impresion_claro/g5_balance_termico_claro.png`](./impresion_claro/g5_balance_termico_claro.png) | `2960 × 1298` | `G5` Panel B (Balance energético $E_m$ y masas $m_{gm}, m_p, m_{\text{bat}}$) | Anexo 4 |

### B. Capturas de Interfaz, Flujo, Ecuaciones y Auditorías

| Archivo | Resolución / Tamaño | Vista capturada | Ubicación sugerida en `main.tex` |
| :--- | :---: | :--- | :--- |
| [`ui_mapa_flujo.png`](./ui_mapa_flujo.png) | `3032 × 4288 px` | `◈ Mapa de flujo global` (`C1 → C13` y 4 cadenas acopladas) | Sección 2.1 o Anexo 4 |
| [`ui_optimo_def.png`](./ui_optimo_def.png) | `3032 × 2574 px` | `📐 Óptimo y Casos Tipo` en el punto exacto `2026-11-27_def` (*Score 42.01*, `0` alertas, $C_{\text{op}} = 2.553\text{ Bs}$, rango `0.7427–1.1000 kg`) | Anexo 4 (ref. Sec. 3.2) |
| [`ui_eq_c1_aerostatica.png`](./ui_eq_c1_aerostatica.png) | `3432 × 6026 px` | Ecuaciones KaTeX 3 columnas de `C1. Gases ideales, aire caliente y flotabilidad` | Anexo 4 (respaldo Sec. 3.1) |
| [`ui_eq_c11_propulsion.png`](./ui_eq_c11_propulsion.png) | `3432 × 7126 px` | Ecuaciones KaTeX 3 columnas de `C11. Capacidad vertical, eficiencia y potencia eléctrica` | Anexo 4 (respaldo Sec. 3.1) |
| [`log_auditorias.txt`](./log_auditorias.txt) | `4,893 bytes` | Salida real de `auditar_modelo.py` (`V2..V9 SUPERADA`, residuo máx. `4.637e-13`) y `auditar_frontend.py` (`E2E 1..5 OK` en Chromium) | Anexo 4 |

### C. Exportaciones Numéricas Directas (`JSON`)

| Archivo | Tamaño | Contenido |
| :--- | :---: | :--- |
| [`estado_def_170vars.json`](./estado_def_170vars.json) | `4,156 bytes` | Las 170 variables resueltas del diseño definitivo `2026-11-27_def`. |
| [`datos_graficas_def.json`](./datos_graficas_def.json) | `117,781 bytes` | Todas las series X/Y completas de las 7 gráficas (`G1`–`G7`) para `def` (listas para reconstrucción opcional en `pgfplots`). |

---

## 2. Evidencias Adicionales Incluidas (Pertinentes para `main.tex`)

| Archivo | Resolución / Tamaño | Aporte al informe |
| :--- | :---: | :--- |
| [`impresion_claro/ui_mapa_flujo_claro.png`](./impresion_claro/ui_mapa_flujo_claro.png) | `3032 × 4288 px` | Versión en fondo blanco del Mapa de Flujo Global (`C1 → C13`) legible al imprimir. |
| [`g4_espesor_ab.png`](./g4_espesor_ab.png) + [`impresion_claro/g4_espesor_ab_claro.png`](./impresion_claro/g4_espesor_ab_claro.png) | `2960 × 952 px` | `G4` Paneles A y B: muestra el espesor de celda $e = 29.1\text{ mm}$ elegido frente al barrido `3–45 mm`. |
| [`ui_eq_c5_aislamiento.png`](./ui_eq_c5_aislamiento.png) | `3432 × 11064 px` | Ecuaciones KaTeX de `C5. Aislamiento Mylar multicapa asimétrico` (respaldo completo de Hollands `Nuc`, `hrad`, `Usup`, `Uinf`, `U` para Sec. 3.1/3.2). |
| [`ui_eq_c13_bateria.png`](./ui_eq_c13_bateria.png) | `3432 × 4702 px` | Ecuaciones KaTeX de `C13. Dimensionamiento y límites de la batería` (`Ptot`, `Ereq`, `mbe`, `mbp`, `mbat`, `mart`). |
| [`ui_historico_def.png`](./ui_historico_def.png) | `3032 × 970 px` | Vista `2. Histórico Manual` con el registro `f53b37f3b5` (`2026-11-27_def`) expandido. |
| [`resumen_tecnico_def.json`](./resumen_tecnico_def.json) | `16,931 bytes` | JSON estructurado con ficha completa, comparativa contra dron puro, barrido multicapa en casco fijo (`0/0 → 4/4`), barrido reoptimizado (`0/0 → 3/2`) y cotas CAD/calentadores. |

---

## 3. Tablas Verificadas Listas para Trasladar a LaTeX

### 3.1 Parámetros Clave del Diseño Definitivo (`id = f53b37f3b5`)

| Grupo | Parámetros y Valores Verificados |
| :--- | :--- |
| **Casco prolado** | $L = 8.083\text{ m}$ ($c_f = 2.829\text{ m}$, $c_r = 5.254\text{ m}$), $D = 2.275\text{ m}$ ($R = 1.137\text{ m}$), $\lambda = 3.55$, $V = 21.90\text{ m}^3$ ($V_{\text{nuc}} = 20.64\text{ m}^3$, $V_{\text{cel}} = 1.25\text{ m}^3$), $S = 46.91\text{ m}^2$, $X_{CB} = 3.738\text{ m}$ |
| **Aislamiento Mylar** | **`1/1` capa simétrica**, $e = 29.1\text{ mm}$, $W = 20\text{ cm}$, manta real `FIRSTIME` ($160\times 210\text{ cm}$, $59\text{ g}$ medidos $\to$ $\sigma = 17.0\text{ g/m}^2$, $e_p = 12\,\mu\text{m}$, $\varepsilon = 0.08$ cara plateada interna), $S_c = 107.45\text{ m}^2$ ($\approx 37$ mantas), $m_c = 1,826.7\text{ g}$ |
| **Térmica y Energía** | $T_1 = 15.0\,^\circ\text{C} \to T_2 = 114.8\,^\circ\text{C}$, $U = 1.379\text{ W/(m}^2\text{·K)}$ (vs. $U_0 = 4.519$), $Q_p = 6,454.6\text{ W}$ ($f_{\text{ais}} = 69.5\%$), $t_c = 44.7\text{ s}$ ($\Delta T_c = 20\text{ K}$), $E_{\text{pre}} = 1,986.8\text{ kJ}$ ($C_{\text{pre}} = 0.477\text{ Bs}$), $m_{gm} = 113.12\text{ g}$ ($m_p = 131.7\text{ g}$, $C_{\text{comb}} = 2.036\text{ Bs}$), $E_{\text{tot}} = 2,997.2\text{ kJ}$ |
| **Masas y Carga** | $m_{\text{flot}} = 4.460\text{ kg}$ ($88.5\%$), $m_{\text{res}} = 0.581\text{ kg}$ ($11.5\%$), $m_{\text{carga}} = 1.10\text{ kg}$ (rango batería fija: `0.7427–1.1000 kg`; redim.: `0.7808–1.1135 kg`), $m_{\text{tot}} = 5.041\text{ kg}$, $m_{ad} = 1.30\text{ kg}$ |
| **Vuelo y Propulsión** | $v = 7.64\text{ m/s}$ ($v_v = 6.0\text{ m/s}$, $v_g = 1.64\text{ m/s}$), $d_m = 540\text{ m}$ ($2 \times 270\text{ m}$), $t_m = 328.6\text{ s}$, $F_D = 8.16\text{ N}$, $T_{\text{tot}} = 12.91\text{ N}$ ($T_{\text{cruc}} = 9.94\text{ N}$), $\theta = 59.2^\circ / 55.2^\circ$, $F_{\text{exc}} = +13.32\text{ N}$, $P_{\text{elec}} = 637.0\text{ W}$ ($P_{\text{cruc}} = 449.8\text{ W}$, $P_{\text{ad}} = 45.0\text{ W}$), $m_{\text{bat}} = 494.2\text{ g}$, $E_{\text{req}} = 47.04\text{ Wh}$ |
| **Costos y Autonomía** | $C_{\text{op}} = 2.553\text{ Bs}$ (`4.728 Bs/km`), Hot-Swap $= 373\text{ Bs}$ (`2.37 Bs` etanol vs. `370.63 Bs` batería $\Rightarrow 156.4\times$), Autonomía máx. $= 626\text{ m}$ (`2.3` viajes) |

### 3.2 Comparativa Multicapa (`0/0 → 4/4`) con Manta Real (`17.0 g/m²`)

**A. Variación directa de capas sobre el casco fijo `def` (`L = 8.083 m`, `e = 29.1 mm`, `T2 = 114.8 °C`, `Pmax = 640 W`):**

| Capas | $Q_p$ (W) | $f_{\text{ais}}$ (%) | $m_{gm}$ (g) | $m_c$ (g) | $P_{\text{elec}}$ (W) | $m_{\text{bat}}$ (g) | $E_{\text{tot}}$ (kJ) | Estado hardware (`A2212 / 1 kg`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `0/0` | 20,819.8 | 0.0 | 364.87 | 784.4 | 575.7 | 449.8 | 9,283.2 | Excede equipo ($\theta=90.0^\circ>75^\circ$, $m_{\text{res}}\le 0$) |
| `1/0` | 14,231.6 | 32.2 | 249.41 | 1,301.3 | 562.9 | 440.5 | 6,385.1 | Excede equipo ($\theta=89.9^\circ>75^\circ$) |
| **`1/1`** | **6,454.6** | **69.5** | **113.12** | **1,826.7** | **637.0** | **494.2** | **2,997.2** | **Equipo OK (Diseño definitivo)** |
| `2/1` | 4,869.8 | 77.2 | 85.34 | 2,360.1 | 815.1 | 623.2 | 2,358.6 | Excede equipo ($P_{\text{elec}}=815\text{ W} > 640\text{ W}$) |
| `2/2` | 3,897.2 | 81.9 | 68.30 | 2,902.1 | 1,103.3 | 832.1 | 2,024.3 | Excede ($P_{\text{elec}}, T_{\text{tot}}=23.5\text{ N}, F_{\text{exc}}<0$) |
| `3/2` | 3,169.9 | 85.4 | 55.55 | 3,451.8 | 1,508.8 | 1,126.0 | 1,835.4 | Excede ($P_{\text{elec}}, T_{\text{tot}}, m_{\text{bat}}>1\text{ kg}, F_{\text{exc}}<0$) |
| `3/3` | 2,787.5 | 87.2 | 48.85 | 4,010.1 | 2,098.1 | 1,599.3 | 1,856.9 | Excede todos los límites |
| `4/3` | 2,371.6 | 89.2 | 41.56 | 4,575.7 | 2,904.7 | 2,251.5 | 1,933.9 | Excede todos los límites |
| `4/4` | 2,167.6 | 90.2 | 37.99 | 5,149.9 | 4,024.9 | 3,159.3 | 2,205.3 | Excede todos los límites |

**B. Reoptimizando geometría y operación para cada configuración de capas (mismas cotas `T2 <= 115 °C`, `mp <= 300 g`, hardware A2212):**

| Capas fijas | Factible | Score | $L \times D$ (m) | $V$ ($\text{m}^3$) | $e$ (mm) | $m_c$ (g) | $Q_p$ (W) | $P_{\text{elec}}$ (W) | $C_{\text{op}}$ (Bs) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `0/0` | Sí | 38.61 | `7.478 × 2.065` | 16.70 | 30.3 | 669.1 | 18,044.5 | 604.5 | 4.863 |
| `1/0` | Sí | 39.85 | `8.101 × 2.164` | 19.86 | 10.1 | 1,175.3 | 13,442.0 | 611.6 | 4.104 |
| **`1/1`** | **Sí** | **42.04** | **`8.086 × 2.276`** | **21.92** | **30.4** | **1,838.4** | **6,371.8** | **639.7** | **2.527** |
| `2/1` | Sí | 40.38 | `8.224 × 2.360` | 23.98 | 11.7 | 2,254.7 | 6,353.9 | 634.1 | 2.821 |
| `2/2` | Sí | 37.17 | `8.835 × 2.513` | 29.20 | 11.9 | 3,118.7 | 5,542.5 | 638.7 | 3.267 |
| `3/2` | **No** | — | — | — | — | — | — | — | **0 válidas de 1,880** |

### 3.3 Dirigible Híbrido vs. Dron Multirrotor Puro Equivalente (`1.10 kg`, `540 m`, `v_v = 6.0 m/s`)

| Métrica | Dron Puro (`m_est = 0.65 kg`, `CD·A = 0.06 m²`) | Dirigible Híbrido (`def`) | Reducción / Estado |
| :--- | :---: | :---: | :--- |
| Masa total ($m_{\text{tot}}$) | `2.812 kg` | `5.041 kg` (`88.5%` sustentado por aire) | `m_res = 0.581 kg` en rotores |
| Empuje pico ($T_{\text{tot}}$) | `27.67 N` (**Excede `22.0 N`**) | **`12.91 N`** (`9.94 N` crucero) | **$-53.34\%$** (Cumple) |
| Potencia motriz ($P_{\text{elec}}$) | `1,029.1 W` (**Excede `640.0 W`**) | **`637.0 W`** (`449.8 W` crucero) | **$-38.11\%$** (Cumple) |
| Energía requerida ($E_{\text{req}}$) | `96.48 Wh` | **`47.04 Wh`** | **$-51.24\%$** |
| Masa de batería ($m_{\text{bat}}$) | `873.9 g` | **`494.2 g`** | **$-43.45\%$** |
| Factibilidad con hardware 4×A2212 | **Inviable** (`Pelec > 640 W`, `T > 22 N`) | **Viable (0 alertas)** | Único concepto factible sin cambiar hardware |

---

## 4. Resumen de Calentadores y CAD Referencial

- **Macro SolidWorks definitivo:** [`especf_optm_hist/dirigible_solidworks_referencial_2026-11-27_def.bas`](../especf_optm_hist/dirigible_solidworks_referencial_2026-11-27_def.bas) ($L=8.083\text{ m}$, $D=2.274\text{ m}$, $e=29.1\text{ mm}$, $X_{CB}=3.738\text{ m}$, holguras $278.9\text{ mm}$ casco / $273.0\text{ mm}$ góndola).
- **Calentador en tierra (eléctrico):** [`especf_optm_hist/calentador_tierra_solidworks_referencial_v2.bas`](../especf_optm_hist/calentador_tierra_solidworks_referencial_v2.bas) — recirculador eléctrico compacto ($420 \times 220 \times 220\text{ mm}$, 9 resistencias, $\sim 4.5\text{–}6.5\text{ kW}$, precalentamiento $\sim 5\text{–}8\text{ min}$ con 2 válvulas en casco, aire $100\%$ limpio, sin GLP).
- **Calentador aéreo (etanol):** [`especf_optm_hist/calentador_etanol_simple_solidworks_v2.bas`](../especf_optm_hist/calentador_etanol_simple_solidworks_v2.bas) — quemador monotubo simplificado ($\varnothing 212 \times 340\text{ mm}$, ventilador lateral externo, charola integrada de fibra cerámica $\sim 164\text{–}180\text{ mL}$, flujo $25.7\text{ mL/min}$, obturador SG90, sensor NTC $\le 150\,^\circ\text{C}$, difusor cónico).
