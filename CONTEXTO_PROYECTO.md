# Contexto Maestro del Proyecto — Dirigible Híbrido de Entrega de Paquetería (IMT353)

> **Propósito de este documento:** Documento maestro único que consolida el diseño definitivo de ingeniería, el modelo físico-matemático (`v2`), el análisis multicapa, la arquitectura térmica dual, los modelos CAD 3D en SolidWorks, la síntesis de auditorías (`V1–V10`), el estado del informe LaTeX en la laptop y los próximos pasos experimentales.  
> **Documentos complementarios del repositorio:** [README.md](README.md) (arquitectura del software `calc_dirigible`) · [PRESUPUESTO_Y_PESO_FABRICACION.md](PRESUPUESTO_Y_PESO_FABRICACION.md) (desglose detallado de `mad` y compras en Bolivia) · [evidencias_programa/INDICE_EVIDENCIAS.md](evidencias_programa/INDICE_EVIDENCIAS.md) (catálogo de capturas y JSONs).

---

## 1. Identificación y Misión de Diseño

- **Título:** *Dirigible híbrido pequeño de entrega de paquetería en una zona urbana de la ciudad de La Paz - Bolivia*
- **Autor:** Jorge Fernando Salgueiro Vargas
- **Asignatura / Entregable:** IMT353 — Informe de avance preliminar (compilado en la laptop: `main.pdf`, 27/11/2026) y continuación hacia la fase final / experimental.
- **Condiciones operativas (Zona Sur de La Paz, $\sim 3,350\text{ m s.n.m.}$):**
  - $P_1 = 67.12\text{ kPa}$, $T_1 = 15.0\,^\circ\text{C}$, $\rho_1 = 0.8115\text{ kg/m}^3$ (**~34 % menos densidad** que a nivel del mar), $g = 9.775\text{ m/s}^2$, viento frontal sostenido $v_v = 6.0\text{ m/s}$ (`21.6 km/h`).
- **Misión y normativa:**
  - Carga útil $m_{\text{carga}} = 1.10\text{ kg}$ (supera mínimo de `1.0 kg`) en $n_v = 2$ viajes de $d_1 = 270\text{ m}$ ($d_m = 540\text{ m}$, supera mínimo de `240 m`), cumpliendo $\text{MTOW} < 35\text{ kg}$ bajo normativa DGAC BR-108-2026.
- **Hardware fijo acotado (`4 × A2212/13T 1000KV` + hélices `1045/1045R`):**
  - Tope eléctrico continuo: **$P_{\max} = 640\text{ W}$** (`4 × 160 W`).
  - Empuje máximo total: **$N \cdot T_{\max,1} = 22.0\text{ N}$** (`4 × 5.5 N`).
  - Límite de batería e inclinación: **$m_{b,\max} = 1,000\text{ g}$**, **$\theta_{\max} = 75^\circ$**.

---

## 2. Diseño Definitivo del Dirigible (`def`) y Ventaja Frente a Dron Puro

Fuente exacta: [`especf_optm_hist/historico_dirigible_2026-11-27_def.json`](especf_optm_hist/historico_dirigible_2026-11-27_def.json) (`id = f53b37f3b5`, `modelo_version = v2`, **Score `42.01`**, **`0` alertas**).

### 2.1 Especificaciones Técnicas Verificadas (`def`)

| Subsistema | Parámetros y Valores Verificados |
| :--- | :--- |
| **Casco prolado (`1/1`)** | Capa simétrica `1/1`, $L = 8.083\text{ m}$ ($c_f = 2.829\text{ m}$, $c_r = 5.254\text{ m}$), $D = 2.275\text{ m}$ ($R = 1.137\text{ m}$), $\lambda = 3.55$, $V = 21.90\text{ m}^3$ ($V_{\text{nuc}} = 20.64\text{ m}^3$, $V_{\text{cel}} = 1.25\text{ m}^3$), $S = 46.91\text{ m}^2$, $X_{CB} = 3.738\text{ m}$, $e = 29.1\text{ mm}$, $W = 0.20\text{ m}$. |
| **Envolvente real (*FIRSTIME*) y uniones** | Manta comercial medida en balanza: $160 \times 210\text{ cm}$ (`3.36 m²`), **`59 g` reales** (`17.56 g/m²` bruta, espesor $e_p = 12\,\mu\text{m}$); modelada con $\sigma = 17.0\text{ g/m}^2$ y cara plateada hacia el interior ($\varepsilon = 0.08$). Película total $S_c = 107.45\text{ m}^2$ ($\approx 37$ mantas con 15 % de merma), $m_c = 1,826.7\text{ g}$. **Unión oficial:** combinación de **cinta de poliéster térmico (`180–200 °C`) + cinta Kapton (`220–260 °C`)** contabilizada aparte dentro de $m_{ad} = 1.30\text{ kg}$ (se descartó la soldadura térmica directa sobre esta película de $12\,\mu\text{m}$). |
| **Térmica y combustible** | $T_1 = 15.0\,^\circ\text{C} \to T_2 = 114.8\,^\circ\text{C}$ (techo seguro $T_2 \le 115\,^\circ\text{C}$), $U = 1.379\text{ W/(m}^2\cdot\text{K)}$ (vs. $U_0 = 4.519$), $Q_p = 6,454.6\text{ W}$ ($f_{\text{ais}} = 69.5\%$), $Q = 1,291.4\text{ kJ}$, enfriamiento pasivo $t_c = 44.7\text{ s}$ ($\Delta T_c = 20\text{ K}$), $E_{\text{pre}} = 1,986.8\text{ kJ}$ ($C_{\text{pre}} = 0.477\text{ Bs}$), etanol consumido en vuelo $m_{gm} = 113.12\text{ g}$ (carga a bordo $m_p = 131.7\text{ g}$, $C_{\text{comb}} = 2.036\text{ Bs}$), energía total de misión $E_{\text{tot}} = 2,997.2\text{ kJ}$. |
| **Reparto híbrido y masas** | $m_{\text{tot}} = 5.041\text{ kg}$: **$88.5\%$ aerostático** ($m_{\text{flot}} = 4.460\text{ kg}$, $F = 43.59\text{ N}$) + **$11.5\%$ empuje vectorial** ($m_{\text{res}} = 0.581\text{ kg}$). Carga útil $m_{\text{carga}} = 1.10\text{ kg}$ (rango batería fija: `0.7427–1.1000 kg`; redim.: `0.7808–1.1135 kg`), $m_{\text{ad}} = 1.30\text{ kg}$ (`1,194 g` optimizado / `1,554 g` estándar en [PRESUPUESTO_Y_PESO_FABRICACION.md](PRESUPUESTO_Y_PESO_FABRICACION.md)), $m_{\text{bat}} = 494.2\text{ g}$. |
| **Vuelo y propulsión** | $d_m = 540\text{ m}$ ($2 \times 270\text{ m}$), $v = 7.643\text{ m/s}$, $v_g = 1.643\text{ m/s}$, $t_m = 328.6\text{ s}$ (`5.48 min`), $F_D = 8.16\text{ N}$, $T_{\text{tot}} = 12.91\text{ N}$ pico / $9.94\text{ N}$ crucero, $\theta = 59.2^\circ$ pico / $55.2^\circ$ crucero, $F_{\text{exc}} = +13.32\text{ N}$, $P_{\text{elec}} = 637.0\text{ W}$ pico / $449.8\text{ W}$ crucero ($P_{\text{ad}} = 45.0\text{ W}$ cubriendo `~20–34 W` reales estimados), $E_{\text{req}} = 47.04\text{ Wh}$, autonomía máx. $626\text{ m}$ (`2.3` viajes). |
| **Costos y *Hot-Swap*** | $C_{\text{op}} = 2.553\text{ Bs/misión}$ (`1.276 Bs/viaje`, `4.728 Bs/km`: `0.477 Bs` tierra + `2.036 Bs` etanol + `0.040 Bs` recarga LiPo). **Recambio rápido (*Hot-Swap*, `373.00 Bs`):** rellenar `131.7 g` de etanol cuesta **`2.37 Bs` (`0.6 %`)** frente a **`370.63 Bs` (`99.4 %`)** por otra batería LiPo (`494.2 g` a `750 Bs/kg`) $\Rightarrow$ **`156.4×`** menor capital en energía térmica. |

### 2.2 Comparación en Altura (`3,350 m s.n.m.`): Dirigible Híbrido vs. Dron Puro Equivalente

Misma carga útil (`1.10 kg`), misión (`540 m` con `vv = 6.0 m/s`) y hardware (`4 × A2212`, `Pmax = 640 W`, `Tmax = 22.0 N`):

| Magnitud | Dron Puro Equivalente (`m_est = 0.65 kg`, `CD·A = 0.06 m²`) | Dirigible Híbrido Definitivo (`def`) | Variación / Estado |
| :--- | :---: | :---: | :--- |
| **Peso en rotores** | `100 %` (`m_tot = 2.812 kg`) | $m_{\text{res}} = 0.581\text{ kg}$ (`88.5 %` en aire caliente) | Alivio estático de `4.460 kg` |
| **Empuje requerido ($T_{\text{tot}}$)** | `27.67 N` pico / `27.52 N` crucero | **`12.91 N`** pico / `9.94 N` crucero | **$-53.34\%$** (Dron excede `22 N`) |
| **Potencia motriz ($P_{\text{elec}}$)** | `1,029.1 W` pico / `1,009.9 W` crucero | **`637.0 W`** pico / `449.8 W` crucero | **$-38.11\%$** (Dron excede `640 W`) |
| **Energía y batería ($m_{\text{bat}}$)** | `96.48 Wh` $\rightarrow$ `873.9 g` | **`47.04 Wh` $\rightarrow$ `494.2 g`** | **$-43.45\%$** de batería |
| **Factibilidad con 4 × A2212** | **Inviable** | **Viable (`0` alertas)** | Único concepto factible |

---

## 3. Justificación Técnica de `1/1` Capa Celular (Análisis `G4`: `0/0 → 4/4`)

Con el gramaje real medido de la manta comercial ($\sigma = 17.0\text{ g/m}^2$, más del doble de `8.4 g/m²` del Mylar de `6 µm`), cada capa extra penaliza la masa más rápido de lo que ahorra térmicamente:

### A. Barrido directo sobre el casco fijo `def` (`V = 21.90 m³`, `mflot = 4.460 kg`, `e = 29.1 mm`, `T2 = 114.8 °C`)

| Capas (`ncapS/ncapI`) | $Q_p$ (W) | Ahorro $f_{\text{ais}}$ | Etanol $m_{gm}$ (g) | Película $m_c$ (g) | $P_{\text{elec}}$ (W) | $m_{\text{bat}}$ (g) | Diagnóstico hardware (`A2212 / 1 kg`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`0 / 0`** | `20,819.8` | `0.0 %` | `364.87` | `784.4` | `575.7` | `449.8` | Excede ($\theta = 90.0^\circ > 75^\circ$, $m_{\text{res}} \le 0$) |
| **`1 / 0`** | `14,231.6` | `32.2 %` | `249.41` | `1,301.3` | `562.9` | `440.5` | Excede ($\theta = 89.9^\circ > 75^\circ$) |
| **`1 / 1`** | **`6,454.6`** | **`69.5 %`** | **`113.12`** | **`1,826.7`** | **`637.0`** | **`494.2`** | **Equipo OK (Diseño definitivo)** |
| **`2 / 1`** | `4,869.8` | `77.2 %` | `85.34` | `2,360.1` (`+533 g`) | `815.1` | `623.2` | Excede ($P_{\text{elec}} = 815\text{ W} > 640\text{ W}$) |
| **`2 / 2`** | `3,897.2` | `81.9 %` | `68.30` | `2,902.1` | `1,103.3` | `832.1` | Excede ($P_{\text{elec}} > 640\text{ W}$, $T_{\text{tot}} = 23.5\text{ N} > 22\text{ N}$, $F_{\text{exc}} < 0$) |
| **`3 / 2 → 4 / 4`** | `3,170 → 2,168` | `85.4 → 90.2 %` | `55.6 → 38.0` | `3,452 → 5,150` | `1,509 → 4,025` | `1,126 → 3,159` | Excede todos los límites físicos |

### B. Reoptimizando geometría y operación (`λ, v, mflot, e, T2, mp`) por cada par de capas (`17.0 g/m²`)

| Capas fijas | Score | $L \times D$ (`V`) | $e$ (mm) | $m_c$ (g) | $Q_p$ (W) | $P_{\text{elec}}$ (W) / $m_{\text{bat}}$ | $C_{\text{op}}$ (Bs) | Observación |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`0 / 0`** | `38.61` | `7.478 × 2.065 m` (`16.70 m³`) | `30.3` | `669.1` | `18,044.5` | `604.5 W` / `470.6 g` | `4.863` | Consumo extremo (`t_c = 12.5 s`). |
| **`1 / 0`** | `39.85` | `8.101 × 2.164 m` (`19.86 m³`) | `10.1` | `1,175.3` | `13,442.0` | `611.6 W` / `475.8 g` | `4.104` | Mitad inferior sin celdas fuga calor. |
| **`1 / 1`** | **`42.04`** | **`8.086 × 2.276 m` (`21.92 m³`)** | **`30.4`** | **`1,838.4`** | **`6,371.8`** | **`639.7 W` / `496.2 g`** | **`2.527`** | **Óptimo global (en `def`: `42.01`, `L=8.083`, `Cop=2.553`).** |
| **`2 / 1`** | `40.38` | `8.224 × 2.360 m` (`23.98 m³`) | `11.7` | `2,254.7` | `6,353.9` | `634.1 W` / `492.1 g` | `2.821` | Infla casco y acorta `e`; empeora score y costo. |
| **`2 / 2`** | `37.17` | `8.835 × 2.513 m` (`29.20 m³`) | `11.9` | `3,118.7` | `5,542.5` | `638.7 W` / `573.2 g` | `3.267` | Casco gigante (`mtot = 6.42 kg`) con peor desempeño. |
| **`3 / 2+`** | **—** | **Sin solución factible** | — | — | — | — | — | **`0` diseños válidos de `1,880` evaluados.** |

**Conclusión:** la primera capa (`0/0 → 1/1`) captura **`69.5 %`** de ahorro térmico; añadir `2/1+` solo volvería a ser conveniente si se consigue película ultraligera de **`6–8 µm` (`8.4–11 g/m²`)**.

---

## 4. Arquitectura Térmica Dual Consolidada y Macros CAD 3D (SolidWorks)

### 4.1 Calentador Eléctrico en Tierra (Recirculación Cerrada, `0 g` en vuelo)
- **Macro CAD:** [`especf_optm_hist/calentador_tierra_solidworks_referencial_v2.bas`](especf_optm_hist/calentador_tierra_solidworks_referencial_v2.bas) (`CalentadorTierraRef`). Ocultando `1_Pared_Lateral_Visor` se inspecciona todo el interior.
- **Diseño:** caja portátil de **`420 × 220 × 220 mm`** con **9 resistencias eléctricas**, ventilador axial interno con tabique divisor, rejilla difusora, compuerta trasera de aire fresco, dos bocas/mangas/válvulas (`Ø 11–13 cm` hacia el casco), sonda de temperatura y panel eléctrico. Sin GLP ni combustión (`100 %` aire limpio).
- **Ciclo operativo de 2 etapas desde casco desinflado (`~4.5–6.5 kW`, `~5–8 min`, `Epre = 1,986.8 kJ`, `Cpre = 0.477 Bs`):**
  1. **Inflado inicial:** se abre la compuerta trasera de aire fresco para succionar aire ambiente, calentarlo en el banco de resistencias e impulsarlo por la **válvula de entrada** hasta llenar los `21.90 m³`.
  2. **Recirculación en lazo cerrado:** la **segunda válvula (retorno)** devuelve aire tibio del casco al calentador, donde se mezcla y recircula por las resistencias de forma controlada hasta alcanzar `T2 = 114.8 °C` (`Vnuc`) y `64.9 °C` (`Vcel`), evitando choques térmicos sobre la película de `12 µm`.

### 4.2 Calentador Aéreo Auxiliar de Etanol (Monotubo Simplificado)
Por la baja inercia térmica del aire ($t_c = 44.7\text{ s}$ para caer `20 K` vs. $t_m = 328.6\text{ s}$), un quemador ligero en vuelo repone **$Q_p = 6,454.6\text{ W}$ netos** ($\sim 8.61\text{ kW}$ brutos con $\eta_{\text{cal}} = 0.75$, $f_{\text{cal}} = 1.275$).
- **Macro CAD elegida:** [`especf_optm_hist/calentador_etanol_simple_solidworks_v2.bas`](especf_optm_hist/calentador_etanol_simple_solidworks_v2.bas) (`CalentadorEtanolSimple`; respaldo de 3 etapas en [`calentador_etanol_solidworks_referencial.bas`](especf_optm_hist/calentador_etanol_solidworks_referencial.bas)).
- **Arquitectura integrada (`Ø 212 × 340 mm`, `211–254 g` en aluminio `0.12–0.15 mm`):**
  1. **Monotubo de aluminio con base cerrada** y collar ignífugo hacia el casco.
  2. **Ventilador externo lateral** (alimentado dentro de `Pad = 45 W`): suministra oxígeno y crea una cortina anular fría (`~29 mm`, caudal total de dilución `~139–166 L/s`) que refrigera las paredes y diluye la mezcla a **`<= 150 °C`**.
  3. **Bandeja-depósito integrada (`Ø 150 mm`) con esponja de fibra cerámica:** retiene por capilaridad **`~164–180 mL` (`mp = 131.7 g`)** de etanol 96 % sin tanque remoto, mangueras ni bomba (`25.7 mL/min`, consumo en misión `113.12 g`).
  4. **Seguridad y reparto:** anillo cortaviento, tapa corrediza con microservo **`SG90`**, malla apagachispas inoxidable, sonda **`NTC <= 150 °C`** y **difusor cónico con plato deflector de 3 anillos**.

### 4.3 Resumen de Macros CAD SolidWorks Disponibles
| Modelo | Generador Python | Macro VBA (`.bas`) | Módulo VBA / Cotas clave |
|---|---|---|---|
| **Dirigible completo (`def`)** | [`generar_cad_solidworks.py`](generar_cad_solidworks.py) | [`dirigible_solidworks_referencial_2026-11-27_def.bas`](especf_optm_hist/dirigible_solidworks_referencial_2026-11-27_def.bas) | `DirigibleReferencial` · $L=8.083\text{ m}$, $D=2.274\text{ m}$, $e=29.1\text{ mm}$, $X_{CB}=3.738\text{ m}$, góndola `600×300×250 mm` (`gap=135 mm`), bastidor H (`±Z=550 mm`, `X=[3318,4158] mm`, holguras **`278.9 mm`** casco / **`273.0 mm`** góndola) |
| **Calentador tierra (eléctrico)** | *(macro directa)* | [`calentador_tierra_solidworks_referencial_v2.bas`](especf_optm_hist/calentador_tierra_solidworks_referencial_v2.bas) | `CalentadorTierraRef` · `420×220×220 mm`, 9 resistencias, 2 bocas/válvulas |
| **Calentador aéreo (elegido)** | [`generar_cad_calentador_simple_solidworks.py`](generar_cad_calentador_simple_solidworks.py) | [`calentador_etanol_simple_solidworks_v2.bas`](especf_optm_hist/calentador_etanol_simple_solidworks_v2.bas) | `CalentadorEtanolSimple` · `CORTE_EXPOSITIVO = True` (`270°`; `--completo` para `360°`) |
| **Calentador 3 etapas (respaldo)** | [`generar_cad_calentador_solidworks.py`](generar_cad_calentador_solidworks.py) | [`calentador_etanol_solidworks_referencial.bas`](especf_optm_hist/calentador_etanol_solidworks_referencial.bas) | `CalentadorEtanol3Etapas` · Respaldo de doble camisa física |

*Procedimiento en SolidWorks:* abrir Pieza vacía $\to$ *Herramientas → Macro → Nuevo* $\to$ en editor VBA *Archivo → Importar archivo...* (`.bas`) $\to$ abrir módulo y ejecutar `Sub main()` con `F5`.

---

## 5. Plataforma de Software (`calc_dirigible`) y Cierre de Auditorías (`V1–V10`)

- **Arquitectura modular:** `170` variables, `62` entradas iniciales y `108` ecuaciones en [`modelo.py`](modelo.py), evaluador *tearing* en `float` puro `< 1 ms` en [`evaluador.py`](evaluador.py), optimizador multi-criterio e histórico en [`diseno.py`](diseno.py), KaTeX/notación de ingeniería en [`formateo.py`](formateo.py), grafos/notas en [`flujo.py`](flujo.py), 7 gráficas en [`graficas.py`](graficas.py), API REST en [`app.py`](app.py) + frontend en [`frontend/`](frontend/index.html) y CLI en [`calc.py`](calc.py).
- **Síntesis de las auditorías `V1–V10` (ciclo cerrado en `v2`):**
  - **V1–V6 (Impacto físico/funcional alto):** corrección exacta de área prolada ($+\pi R^2$), piel exterior en $S_c$, modelo térmico regional `Vnuc/Vcel/rhocel` (incluyendo $Q$ e Hipótesis B de enfriamiento logarítmico `tc`), separación maniobra vs. crucero (`Tcruc`, `Pcruc`, `thcruc`), inercia del gas `map`, eliminación de singularidades `0/0`..`0/1`, bloqueo del sentido de restricciones de hardware, intervalos exactos `mcarga` con `brent_1d`, preservación de históricos `v1` e inmutabilidad en guardado UI.
  - **V7–V9 (Dominios y coherencia):** `T2 <= 130 °C` editable por defecto (`140 °C` techo de búsqueda), inclusión de `dm_aut` y `c_recambio` en rangos de carga útil, distancia submétrica `< 1 m`, rechazo explícito de `e <= 0` y `vg <= 0`, y cálculo de `Fexc` con empuje instalado `N·Tmax1`.
  - **V10 (Casos límite sintéticos):** evaluados y aceptados sin cambios para no complicar esquinas artificiales (`nv = 1.5` en banda `±1 kJ`, umbral `vg > 0.35 m/s` optimizando solo `dTc`).
- **Verificación vigente ([`evidencias_programa/log_auditorias.txt`](evidencias_programa/log_auditorias.txt)):** `auditar_modelo.py` (`V2..V9 SUPERADA`, `[G4 Multicapa OK]`, residuo máximo **`4.637e-13`**) y `auditar_frontend.py` (`AUDITORIA FRONTEND PLAYWRIGHT SUPERADA`, `E2E 1..5 OK` en Chromium).

---

## 6. Estado del Informe LaTeX en la Laptop (`avance_preliminar`)

- **Repositorio GitHub:** <https://github.com/Yorch222acad/calc_dirigible.git>
- **Diseños CAD (`.SLDPRT` en Google Drive):** <https://drive.google.com/drive/folders/1nTsBT5ttRoy6wSCx8CzoNRdcuJvapXgO?usp=sharing>
- **Presentación del video de avance (Google Slides):** <https://docs.google.com/presentation/d/1Nc3TfIJyhhmhxiTtD53IC3MUzwr375Mj1B6ihOTSICs/edit?usp=sharing>

**Estado de `main.tex` y `main.pdf` en el workspace Windows de la laptop (`27/11/2026 23:38:16`):**
- **Cuerpo principal (pp. 1–8, cumple límite $\le 8$ páginas de `IMT353___Plantilla_resultados_preliminares (1).pdf`):** Secciones 1 (Introducción), 2 (Desarrollo: 4 fases, Tabla 1, arquitectura térmica dual), 3 (Resultados: Tabla 2 trazabilidad, `G6`, Tabla 3 especificaciones, `G4` multicapa, 3 CAD + material comprado, `G7` vs. dron puro y Tabla 4 estado del arte) y 4 (Discusión: vinculación al perfil, Tabla 5 avance por objetivos, coherencia, 4 riesgos críticos y próximos pasos).
- **Bibliografía (p. 9):** `IEEEtran`, 16 referencias en `references.bib`.
- **Anexos 1–5 (pp. 10–18):** Anexo 1 (cotización y proyección en Bolivia), Anexo 2 (vistas CAD + enlace Drive), Anexo 3 (fotos lote inicial comprado: `494.00 Bs` en 4× A2212, 4× hélices `1045`, 1 manta *FIRSTIME*), Anexo 4 (evidencias completas de `calc_dirigible` desde [`evidencias_programa/`](evidencias_programa/)) y Anexo 5 (enlace de presentación del video).

### Reglas y Preferencias para Trabajar el Documento LaTeX en la Laptop
1. **Idioma y rigor:** redactar siempre en **español**, distinguiendo lo **verificado/medido** (residuo `< 4.64e-13`, manta `59 g`, holguras CAD `278.9 / 273.0 mm`) de lo **calculado pendiente de ensayo** (`U` con uniones reales, empuje real `1045` a `3,350 m s.n.m.`, `ηcal = 0.75` con dilución y respuesta a ráfagas).
2. **Compilación Windows (MiKTeX):** `pdflatex` falla en sandbox por registro (`RegOpenKeyExW` Result 5); compilar con `BypassSandbox: true` (`pdflatex` $\to$ `bibtex` $\to$ `pdflatex` $\times 2$).
3. **Avance por objetivos (Tabla 5 de `main.tex`):** Obj. 1 (`100 %`), Obj. 2 (`20 %`), Obj. 3–6 (`0 %`), global estimado `~20 %` *(preferencia: no inventar fórmulas rebuscadas para justificar los porcentajes)*.
4. **Criterio oficial de presupuesto/pesos y uniones para la nueva fase:** usar [PRESUPUESTO_Y_PESO_FABRICACION.md](PRESUPUESTO_Y_PESO_FABRICACION.md) (`mad`: `1,194 g` optimizado / `1,554 g` estándar frente a meta `1,300 g`; total proyecto `5,010–5,935 Bs` con `494 Bs` ya pagados) y uniones oficiales con **cinta de poliéster térmico + cinta Kapton** (`Pad` real estimado `~20–34 W`, margen `45 W`).

---

## 7. Riesgos Técnicos y Próximos Pasos (Fase Experimental)

1. **Margen estrecho en potencia pico (`637.0 W / 640 W`):** mitigado por crucero `449.8 W` y margen conservador en `Pad = 45 W` (`~20–34 W` reales) y en la opción optimizada de `mad` (`1,194 g < 1,300 g`); pesar cada subcomponente antes del montaje.
2. **Integridad térmica de la película (`12 µm`, `T2 <= 115 °C`) y uniones:** ensayar en banco tramos unidos con **cinta de poliéster térmico + cinta Kapton** bajo carga mecánica y temperatura hasta `115 °C`, verificando que la cinta en todo el casco (`107.45 m²`) no supere `~85–110 g`.
3. **Banco estático de subsistemas térmicos y propulsivos antes de armar todo el casco:**
   - Probar el **calentador aéreo monotubo** (`165 mL` etanol, consumo `~25.7 mL/min`, estabilidad de llama con ventilador lateral externo, `NTC <= 150 °C` sobre difusor y apagado con `SG90`).
   - Probar el **calentador eléctrico en tierra** (`~4.5–6.5 kW`, ciclo objetivo `5–8 min` en lazo cerrado con 2 válvulas).
   - Medir en banco el empuje y consumo real de `A2212 + 1045` en La Paz.
4. **Adquisición de materiales e integración:** comprar el lote de `36` mantas *FIRSTIME*, LiPo (`~494 g`, $\ge 20\text{C}$), ESCs, aviónica/FPV/LoRa y varillas de carbono/balsa según [PRESUPUESTO_Y_PESO_FABRICACION.md](PRESUPUESTO_Y_PESO_FABRICACION.md); fabricar casco `1/1` con aletas estabilizadoras de cola, bastidor en H y góndola para pruebas cautivas (Objetivo 2) y posterior validación VLOS con mecanismo de entrega (Objetivos 3–6).
