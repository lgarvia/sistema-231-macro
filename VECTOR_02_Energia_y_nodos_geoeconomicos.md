---
presion: "🔴 CRÍTICA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-12-13T11:48:41+01:00"
ultima_revision: "2026-12-13"
triggers_activos: 1
triggers_parciales: 1
alcance_contadores: "Contadores históricos de condiciones. Contraste W50 en la revisión y las fichas enlazadas."
revision_inventario: "2026-12-13"
decision_inventario: "W50: decisiones A y B aprobadas y aplicadas localmente. TASK_517."
cierre_operativo: "2026-12-13T13:56:09+01:00"
carga_primaria: 52.84
estado_revision_W46: A_B_aplicadas_revision_local
aplicacion_pesos: "2026-11-28T20:37:29+01:00"
carga_primaria_subtotal_conocido: 52.84
eventos_calibracion_pendiente: 0
decision_inventario_W47: "Luis22nov TASK390; C23E0/V04 y C60 observatorio; ninguna baja"
estado_revision_W47: "completa_publicacion_autorizada"
revision_estructural_W47: "Continuidad motivada de presión/tendencia; no medición semanal nueva"
cierre_operativo_W47: "2026-11-22T00:41:56+01:00"
cierre_operativo_antes_rectificacion_2026_11_22: "2026-11-14T23:49:26+01:00"
decision_inventario_antes_rectificacion_2026_11_22: "Luis — A/B W46 aprobadas14nov; JapónP3/altaC55"
aplicacion_pesos_antes_rectificacion_2026_11_22: "2026-11-14T23:13:22+01:00"
rectificacion_documental_W47: "2026-11-22T00:52:17+01:00"
alcance_metadatos_previos: "Los campos con sufijo semanal conservan su corte; los operativos actuales corresponden a W48."
publicacion: "pendiente_W50"
fecha_autorizacion_publicacion: "2026-11-28T22:45:27+01:00"
aplicacion_pesos_W47: "2026-11-22T00:33:37+01:00"
publicacion_W47: "autorizada_por_Luis_2026_11_22"
fecha_autorizacion_publicacion_W47: "2026-11-22T00:58:27+01:00"
estado_revision_W48: "completa_publicacion_autorizada"
corte_factual_previo: "2026-12-05T22:17:52+01:00"
eventos_activos: 3
---

# V02 — Electricidad, gas y corredores

## Revisión W50 · 13-dic-2026

**🔴 Crítica ↑ · carga primaria 52,84 (W49 50,40).**

Grid ↑ por ERCOT y Rowan. Las solicitudes indican exposición a la red. Contrastar MW energizados, despacho real y cortes con sus condiciones operativas. La orden de Centralia mantiene disponibilidad del 12-dic al 11-mar. El gas alemán cuenta con colchón del 45,6 % e importaciones estables en la semana publicada. Ormuz sostiene riesgo operativo y queda pendiente la revalidación M-A en W50. [PJM](https://insidelines.pjm.com/pjm-capacity-auction-for-2029-2030-delivery-year-opens/) · [DOE](https://www.energy.gov/ceser/federal-power-act-section-202c-transalta-order-no-202-26-54) · [JMIC](https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_121_final-10-dec-2026.pdf)

| Ficha | Vector | Estado | P | Peso | Tendencia | Factor | Carga |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [[Evento_E0_2026_07_08_Grid_Stress_IA\|Grid IA]] | V02 | E0 | 4 | 4,80 | ↑ | 1,20 | 23,04 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno\|Gas europeo / invierno]] | V02 | E0 | 3 | 3,80 | → | 1,00 | 11,40 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb\|Ormuz y Bab el-Mandeb]] | V02 | E1 | 4 | 4,60 | → | 1,00 | 18,40 |

[[ACTUALIZACION_SEMANAL_231_2026_12_13]] · [[Radar_Eventos_2026_11]]

### Historial anterior al corte W50


> Precierre W48 · fecha nominal 29-nov-2026 · corte factual 2026-11-28T18:47:15+01:00 · cierre técnico local 2026-11-28T22:36:13+01:00 · TASK_433_ACTUALIZACION_231_W48.

**Carga primaria 50,40**. W47: 52,96. Variación: −2,56.

Clasificación estructural de referencia W47: 🔴 CRÍTICA · ↑ Acelerando. Las tendencias de cada evento se calibran en su ficha.

| Evento | Carga |
| --- | ---: |
| [[Evento_E0_2026_07_08_Grid_Stress_IA\|Grid IA]] | 19,20 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno\|Gas europeo / invierno]] | 12,00 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb\|Riesgo marítimo]] | 19,20 |

## Condiciones propias W48

| ID | Condición canónica | Estado W48 | Cláusulas, alcance y fuentes |
| --- | --- | --- | --- |
| V02-01 | Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito. | NO VERIFICABLE | Incremento de prima, distinto del nivel de M-A (NO VERIFICABLE)<br>Más de 0,5% del valor del buque por tránsito (NO VERIFICABLE)<br>Corredor, periodo y póliza comparables (NO VERIFICABLE)<br>No hay serie homogénea de variación de primas; el número de ataques no la sustituye.<br>[R13](https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_117_26-nov.pdf) · [R14](https://lmalloyds.com/specialist_area/marine/) |
| V02-02 | Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días. | PARCIAL | Tabla de tránsitos de petroleros y resumen de tráfico (PARCIAL)<br>Promedio móvil de catorce días homogéneos (NO VERIFICABLE)<br>Caída superior al 20% en población energética comparable (NO VERIFICABLE)<br>Chokepoint y base de comparación conciliados (NO VERIFICABLE)<br>Hay nueva cobertura parcial; tráfico facilitado y AIS no facilitado usan poblaciones distintas. No se suman ni se extienden cuatro/siete días a catorce.<br>[R13](https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_117_26-nov.pdf) |
| V02-03 | Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd. | NO VERIFICABLE | Daño estructural confirmado en terminal exportadora clave (NO VERIFICABLE)<br>Reducción global superior a un millón de barriles diarios (NO VERIFICABLE)<br>Nexo y duración de pérdida de capacidad (NO VERIFICABLE)<br>Incidentes y declaraciones sobre puertos/refinería no aportan daño terminal confirmado con pérdida global requerida.<br>[R13](https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_117_26-nov.pdf) |
| V02-04 | Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia. | NO VERIFICABLE | Más del 30% del volumen nominal regular (NO VERIFICABLE)<br>Desvío hacia rutas alternativas de larga distancia (NO VERIFICABLE)<br>Denominador, periodo y rutas definidos (NO VERIFICABLE)<br>Congestión y tránsito reducido no identifican volumen nominal desviado ni itinerario alternativo.<br>[R13](https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_117_26-nov.pdf) |
| V02-05 | Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema. | ACTIVO JURÍDICO | Orden 202(c) vinculante (OBSERVADO)<br>Disponibilidad y despacho por fiabilidad fuera de retirada ordinaria (OBSERVADO)<br>Vigencia que incluye el corte (OBSERVADO)<br>Operación efectiva de cada hora, comprobación separada (NO VERIFICABLE)<br>La orden A–H conserva activación jurídica del vector; no se extiende a un corte de CPD ni completa G-C.<br>[R18](https://www.energy.gov/documents/202-26-52-eddystone-order) |

## Observatorio W48

C14 incorpora el RD 1032/2026 y el recurso anunciado por SpainDC el 25 de noviembre. La solicitud de suspensión está pendiente de resolución en el expediente revisado. El 80 % del artículo 8 se lee con sus reglas de cómputo, flexibilidad y almacenamiento. Los MW concedidos requieren prueba específica de entrada en servicio. Buscar acto cautelar, permiso, MW y consecuencia de proyecto. C46 (Irlanda) y C57 (procedimientos de grandes cargas) continúan dentro de Grid. Los disparadores de Loudoun, PJM y ERCOT conservan su ámbito. [BOE](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2026-24439) · [SpainDC](https://spaindc.com/spaindc-recurre-ante-el-tribunal-supremo-el-real-decreto-y-solicita-su-suspension-cautelar/).

| Seguimiento | Prueba pendiente | Destino aplicado |
| --- | --- | --- |
| C14 · Acceso de centros de datos en España | Requisito de acceso a diseño, coste y retraso. Buscar decisión cautelar, permiso/MW y consecuencia de proyecto | Integrar en Grid y observatorio V02. Conservar el objeto español diferenciado de los disparadores estadounidenses |
| C46/C57 · Irlanda y procedimientos de grandes cargas | Código, permiso u orden a ejecución. Verificar vigencia, MW, horas y causa | Integrar en Grid. Evitar una segunda ficha de red por instrumento |
| C32/C52/C54 · Señales marítimas, tasas y exclusiones | Navegación, seguro o coste comercial. Cuantificar cada efecto en la unidad que corresponda | C32 dentro de riesgo marítimo. C52/C54 en Tariff según instrumento y efecto |
| C11/C15/C16/C19 · Riesgos autónomos aplazados | Pérdida crediticia, interrupción o acto soberano según el caso | Aplazar. Recuperables con prueba propia. Evitar duplicar Ormuz |

---

## Historial hasta W47

> Las notas siguientes corresponden a cortes anteriores. Los parámetros vigentes están en el bloque W48.

# V02 — Electricidad, gas y corredores

> Precierre W47 · nominal 22-nov-2026 · corte factual 2026-11-21 18:11:49 Europe/Madrid. Aplicación local 2026-11-22T00:33:37+01:00; TASK390. A y selección de inventario aprobadas por Luis: «Perfecto. Adelante con todo». C23: alta y calibración aprobadas por Luis22nov («Si»); P3/peso4,30/→factor1, carga12,90. Aplicación final 2026-11-22T00:41:56+01:00. No incorpora hechos posteriores al corte. Publicación autorizada por Luis22nov («Perfecto. Publica»); recepción remota verificada por separado.

**🔴 CRÍTICA · ↑ Acelerando · carga52,96.**

Pausa urbanística, reformas y disponibilidad DOE documentadas; no corteCPD demostrado. Almacenamiento alemán bajo convive con suministro estable. OMI acredita incidente/acumulado, sin precio homogéneo de seguro o tránsito14d.

Mantener crítica/↑ estructural por dificultad de sustitución y fricciones de red/rutas; ↑ no prueba nueva aceleración medida. Condiciones energéticas completas y datos físicos pueden justificar propuesta posterior.

## Imputación primaria

| Evento | Carga |
|---|---|
| [[Evento_E0_2026_07_08_Grid_Stress_IA]] | 22,56 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]] | 12,00 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]] | 18,40 |

Transmisiones secundarias no se suman de nuevo.

## Auditoría de condiciones propias

| ID | Condición canónica íntegra | Evaluación W47 | Evidencia / requisito pendiente |
|---|---|---|---|
| V02-01 | Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito. | **NO VERIFICABLE**. No hay serie homogénea de incremento de prima por tránsito; distinta de nivel de M-A. | S33 |
| V02-02 | Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días. | **NO VERIFICABLE**. Falta tráfico de buques energéticos y promedio móvil 14 días por chokepoint. | S33 |
| V02-03 | Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd. | **NO VERIFICABLE**. Daño a buque no acredita terminal ni pérdida de capacidad global >1 Mb/d. | S33 |
| V02-04 | Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia. | **NO VERIFICABLE**. Falta denominador nominal y volumen >30% desviado a rutas largas. | — |
| V02-05 | Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema. | **ACTIVO JURIDICO**. Órdenes vigentes de disponibilidad/despacho por fiabilidad. Operación efectivamente realizada se verifica aparte; no completa G-C. | S29,S30,S31 |

## Observatorio y pequeñas señales W47

Variables, fuentes y condiciones de paso en [[Radar_Eventos_2026_11#Observatorios estructurales]]. Pausa urbanística, reformas y disponibilidad DOE documentadas; no corteCPD demostrado. Almacenamiento alemán bajo convive con suministro estable. OMI acredita incidente/acumulado, sin precio homogéneo de seguro o tránsito14d.

PJM16nov pide orden15ene/efecto16ene para ride-through≥25MW. Son fechas solicitadas, no aprobación ni obligación de corte≥4h; seguimiento de expedienteER27-522. Eddystone52: informe disponibilidad5dic; despacho y operación real separados.

## Fuentes

[S24](https://sheriff.loudoun.gov/Archive/ViewFile/Item/15495), [S25](https://www.pjm.com/-/media/DotCom/documents/ferc/filings/2026/20261116-er27-522-000.pdf), [S26](https://www.ferc.gov/cost-transparency-customer-protection), [S27](https://cdn.misoenergy.org/Fact%20Sheet%20-%20MISO%20Large%20Load%20Filings796428.pdf), [S28](https://www.pjm.com/Home/), [S29](https://www.energy.gov/documents/202-26-52-eddystone-order), [S30](https://www.energy.gov/documents/202-26-25b-wagner), [S31](https://www.energy.gov/ceser/federal-power-act-section-202c-midcontinent-independent-system-operator-miso-order-no-202-2), [S32](https://bundesnetzagentur.de/DE/Gasversorgung/aktuelle_gasversorgung/artikel.html), [S33](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx). Periodos/fechas/alcance en [[ACTUALIZACION_SEMANAL_231_2026_11_22]].

---

<details>
<summary>Estado W46 y memoria anterior conservados — histórico; prevalece el bloque W47 superior</summary>

# VECTOR 02 Energia y nodos geoeconomicos

> Precierre W46 · nominal15nov2026 · corte factual 2026-11-14 21:49:38 Europe/Madrid. Decisiones A R2/B aprobadas por Luis14nov, TASK325; revisión aplicada localmente. Ejecución 2026-11-14T23:49:26+01:00. El corte no observa hechos del domingo15. Publicación autorizada por Luis15nov; recepción remota se verifica por separado.

**🔴 Crítica · ↑ · carga54,16.** Semáforo y tendencia estructural conservados tras contraste, sin deducirlos de la suma.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_07_08_Grid_Stress_IA]] | 22,56 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]] | 13,20 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]] | 18,40 |

## Evidencia, contraevidencia y límites W46

S18modeliza almacenamiento alemán61%al01nov: normal/cálido seguro, frío extremo con faltantes posibles; no racionamiento observado. S17recuperación parcial de oferta/exportaciones petroleras coexiste con daño de flujos, costes y nuevos incidentesS20. No trasladar petróleo diario a GNL o barcos.

S22estima costes de capacidad compartidos, no corte. [N09](https://www.energy.gov/documents/doe-order-no-202-26-40)/[N10](https://www.energy.gov/documents/doe-order-no-202-26-49)/[N18](https://www.energy.gov/ceser/2026-doe-202c-orders)–[N24](https://www.energy.gov/ceser/federal-power-act-section-202c-schahfer-order-no-202-26-46) permiten seguir órdenes de disponibilidad de generación con vigencia propia; Campbell51del13nov se incorpora como señal jurídica y sensor15nov. S21NERC se integra C57/Grid, sin norma aprobada ni cuatro horas de interrupción demostradas.

## Auditoría de condiciones propias

Distintas de las condiciones de evento. Cada fila conserva umbral, periodo, población y causalidad; no verificable no significa inexistente. Los contadores describen esta auditoría y su cobertura.

| ID | Condición íntegra | Resultado W46 |
|---|---|---|
| V02-01 | Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito. | **No verificable.** Sin serie comparable de incremento de prima>0,5%casco por tránsito. S20incidentes no cotizaciones; distinguir de M-A nivel≥1,5%y fuentes. |
| V02-02 | Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días. | **No verificable.** S17exportaciones mensuales delGolfo no tránsito de buques/promedio14d ni prueba de caída>20%. |
| V02-03 | Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd. | **No verificable.** S20daño a buques no terminales de exportación ni capacidadglobal reducida>1Mb/d. |
| V02-04 | Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia. | **No verificable.** Petróleo en tránsitoS17no proporción>30%del volumen nominal desviado ni rutas/población compatibles. |
| V02-05 | Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema. | **Activo jurídico; ejecución separada.** [N09](https://www.energy.gov/documents/doe-order-no-202-26-40)/N10órdenes202(c) de disponibilidad Eddystone/Craig dentro de su vigencia según textos, no despacho diario acreditado. N19Campbell51emitida13nov empieza15nov: futura al corte. No activa G-C/G-D de CPD por sí sola. |

### Definiciones canónicas conservadas

- **Trigger 01 (Prima de Seguro):** Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito.
- **Trigger 02 (Interrupción de Tránsito):** Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días.
- **Trigger 03 (Daño de Infraestructura):** Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd.
- **Trigger 04 (Desvío de Rutas):** Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia.
- **Trigger 05 (Emergencia Física de Red):** Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema.

## Observatorio estructural — W46

Registro de pequeñas señales y sensores por mecanismo; no son altas automáticas ni vigilancia continua. BaseW45 conserva el corte y los identificadores de fuentes de aquel informe.

| ID | Seguimiento | Señal / fuente y alcance | Sensor | Tratamiento aprobado |
|---|---|---|---|---|
| C12 | OPEP+ /V02 | [S17](https://www.iea.org/reports/oil-market-report-november-2026)/[N15](https://www.opec.org/pr-detail/620-1-november-2026.html): oferta observada AIE y fecha OPEP29nov recontrastada al renovar radar; Cuota no producción; resultados futuros no adelantados | Producción/compensación/exportación y próxima decisión con fuente | IntegradoMarítimo/V02; hito29nov recontrastadoN15 en radar |
| C13 | GasUE /V02 | S18INES10nov: Alemania61%al01nov y escenarios; S17contrapeso oferta | Stock/país/gasday/flujo/clima/precio/restricción | MantenerE0/P3/4,40/→; integrarC36 |
| C14 | Agua/permisosCPD /V02 | [F06](https://www.loudoun.gov/m/newsflash/home/detail/10938)/[F07](https://www.ferc.gov/cost-transparency-customer-protection) yS21/[S22](https://www.prnewswire.com/news-releases/market-monitor-finds-pjm-wholesale-electricity-markets-competitive-302938048.html): procedimientos/permisos/costes/registroNERC | Acto/proyecto/MW/horas/causa | IntegrarGrid; mantenerE0/P4/4,70/↑ como propuesta de continuidad |
| C15 | Cables/sabotaje /V02 | BaseW45: Heredado,sin episodio nuevo contrastado; sin nueva revalidación integral de este asunto | Parte operador/capacidad/restauración | Aplazar alta;no atribuir sabotaje |
| C32 | GNSSmarítimo /V02 | BaseW45: Absorción previa;sin consecuencia autónoma nueva; sin nueva revalidación integral de este asunto | Incidente/desvío/tiempo | Mantener integradoMarítimo |
| C36 | Energía/rentaEspaña /V02 | S29IPC energía/vivienda yS18escenario gasista alemán | Factura/componentes/demanda/renta/periodo | IntegrarGas y contextoV05; sin doble carga |
| C46 | IrlandaMPID345 /V02 | MPID34527oct antecedente; sin corte comercial nuevo compatible | Cumplimiento/derogación/MW/horas/población | IntegrarGrid; no alta duplicada |
| C57 | NERC/grandes cargas /V02 | [S21](https://www.govinfo.gov/content/pkg/FR-2026-10-27/pdf/2026-21867.pdf): petición21oct/aviso27oct, comentarios20nov | Texto/ámbito/vigencia/proyecto/MW/horas | IntegrarGrid/observatorio y radar20nov; alta separada aplazada |

Fuente de la base heredada: [[ACTUALIZACION_SEMANAL_231_2026_11_08]]. Nueva señalCampbell13nov y otras órdenes de disponibilidad integradas enV02/Grid por el mecanismo ya autorizado, sin ficha, reclasificación o presión añadidas.

[[ACTUALIZACION_SEMANAL_231_2026_11_15]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_11]].

<details>
<summary>Estado previo conservado íntegro — cortes y calibraciones históricos; prevalece W46 superior</summary>

---
presion: "🔴 CRÍTICA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-11-07 20:22:35 Europe/Madrid"
ultima_revision: 2026-11-14
triggers_activos: 1
triggers_parciales: 2
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W45"
revision_inventario: "2026-11-08"
decision_inventario: "Luis — A07-nov/B08-nov TASK307; cierreC2/altaC22"
cierre_operativo: "2026-11-08T21:16:13+01:00"
carga_primaria: 54.16
estado_revision_W46: A_aplicada_B_pendiente
aplicacion_pesos: "2026-11-14T23:13:22+01:00"
---

# VECTOR 02 Energia y nodos geoeconomicos

**Aplicación parcial local — A W46 aprobada y aplicada.** Pesos decididos por Luis el14nov; B, presión/tendencia, tesis y renovación del radar pendientes. Corte de investigación14nov21:49:38 Madrid; clase/P/factores y evidencia canónica anterior conservan corte07nov20:22:35. No es cierre ni publicación W46.

## Carga local tras A

**🔴 Crítica · ↑ · carga54,16.** Semáforo, tendencia y contadores conservan W45, sin nueva revalidación ni derivación desde la carga.

| Evento primario | Carga local |
|---|---:|
| [[Evento_E0_2026_07_08_Grid_Stress_IA]] | 22,56 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]] | 13,20 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]] | 18,40 |

### Definiciones canónicas conservadas

- **Trigger 01 (Prima de Seguro):** Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito.
- **Trigger 02 (Interrupción de Tránsito):** Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días.
- **Trigger 03 (Daño de Infraestructura):** Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd.
- **Trigger 04 (Desvío de Rutas):** Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia.
- **Trigger 05 (Emergencia Física de Red):** Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema.

La evidencia, auditoría y observatorios W45 se preservan íntegros abajo. Su revisión W46 es posterior; no se dan por resueltos hitos vencidos por esta recalibración.

[[ACTUALIZACION_SEMANAL_231_2026_11_15|Revisión W46 en curso]] · [[ACTUALIZACION_SEMANAL_231_2026_11_08|Último informe completo/publicado W45]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_11|Radar W45 pendiente de renovación]].

<details>
<summary>Estado anterior a la aplicación A W46 — conservado íntegro; no es la calibración local vigente</summary>

---
presion: "🔴 CRÍTICA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-11-07 20:22:35 Europe/Madrid"
ultima_revision: 2026-11-08
triggers_activos: 1
triggers_parciales: 2
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W45"
revision_inventario: "2026-11-08"
decision_inventario: "Luis — A07-nov/B08-nov TASK307; cierreC2/altaC22"
cierre_operativo: "2026-11-08T21:16:13+01:00"
carga_primaria: 53.20
---

# VECTOR 02 Energia y nodos geoeconomicos

> Precierre W45 · nominal 08-nov-2026 · corte factual 2026-11-07 20:22:35 Europe/Madrid. A aprobada por Luis el07-nov y B recomendada el08-nov, TASK_307_ACTUALIZACION_231_W45. Publicación W45 autorizada por Luis el08-nov-2026. La fecha de aplicación no renueva los hechos ni observa el domingo08-nov.

## Estado operativo W45

**🔴 Crítica · ↑ · carga primaria 53,20.** Semáforo y tendencia estructural conservados; no se derivan de la suma ni de un hito futuro.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_07_08_Grid_Stress_IA]] | 21,60 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]] | 13,20 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]] | 18,40 |

## Evidencia y límites

AIE03nov documenta exposición de gas/recarga2027 ([S13](https://www.iea.org/news/low-storage-buffers-in-europe-could-prolong-global-gas-market-tightness-well-into-2027)), con flexibilidad contractual/oferta alternativa como contrapeso. OMI mantiene daño y fallecimientos, pero [S14](https://www.imo.org/en/mediacentre/pressbriefings/pages/imo-council-c138-urges-stronger-protection-of-seafarers-amid-threats-to-global-shipping-.aspx)/B03 discrepan en fecha/contador: no una serie homogénea de aceleración. Loudoun aplaza discusión a17nov ([S16](https://www.loudoun.gov/m/newsflash/home/detail/10938)), MPID345 es FRT ([S18](https://www.eirgrid.ie/grid/grid-codes-and-compliance-overview/grid-code-modifications)), sin moratoria energética o corte comercial demostrados. OPEP01nov conserva niveles requeridos para diciembre y anuncia29nov ([S15](https://www.opec.org/pr-detail/620-1-november-2026.html)), no producción realizada. Solo Grid/Gas/Marítimo aportan carga primaria; C22 es conexión financiera secundaria. Urda continúa excluida de ámbito macro.

## Auditoría de condiciones propias

Contadores previos heredados, sin nueva certificación universal. Condiciones propias separadas de las fichas.

| ID / condición | Resultado W45 |
|---|---|
| V02-01 primacasco>0,5% | No verificable cotizaciones;distinto deM-A1,5%. |
| V02-02 tránsitoenergético−20%media14d | No verificable serie/denominador14d;GNLacumuladoS13 no equivale. |
| V02-03 dañoterminal reducecapacidadglobal>1Mb/d | No verificable terminal/capacidad/causa;ataqueabuque no lo demuestra. |
| V02-04 desvío>30%volumennominal | No verificable corredor/serie/denominador. |
| V02-05 orden202(c)/EEA3equivalente conobligación | Antecedentes heredados;no nueva orden/ejecución equivalente recuperada.[S17](https://ferc.gov/cost-transparency-customer-protection)–18no la sustituyen. |

### Definiciones canónicas conservadas

- **Trigger 01 (Prima de Seguro):** Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito.
- **Trigger 02 (Interrupción de Tránsito):** Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días.
- **Trigger 03 (Daño de Infraestructura):** Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd.
- **Trigger 04 (Desvío de Rutas):** Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia.
- **Trigger 05 (Emergencia Física de Red):** Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema.

## Observatorio estructural — actualización W45

**S17/FERC — precisión08nov:** [Q03](https://ferc.gov/cost-transparency-customer-protection) muestra actualización19oct y seis expedientes. Plazos16/20nov se incorporan como ANUNCIADO en radar; falta lectura íntegra de cartas de prórroga. Presentación/reforma propuesta no obligación final de corte, población/hora activadas ni tarifa ya aprobada. Se observará reparto de costes/garantías de conexión.

### Sensores de continuidad y antecedentes W44

Los siguientes sensores se conservan con sus fuentes y cortes anteriores. No son nuevas observaciones W45; las cifras dinámicas deben leerse con el periodo indicado. La actualización factual W45 está arriba.

**Grid/C14/C46:** fuente operador/regulador; MW/horas de conexión/corte/autogeneración, proyecto ycausa; licencia hídrica/geografía/potencia; cumplimiento/derogaciónMPID345 yMWrealmenteafectados. [L04](https://www.iea.org/reports/powering-artificial-intelligence)antecedenteIEA: colas especulativas/duplicadas; no convertir solicitud en capacidad.

**Gas/C12/C36:** ACER/operadores/estadística; stockTWh/%y gasday porpaís, flujosGNL/unidad/periodo, demanda/clima, coste/factura yrestricciónindustrialreal. OPEPcuota no producción/exportación. **Marítimo/C15/C32:** corredor, dosprimascomparables%casco, denegaciónhoras, volumenyduración, desvíos ybunkering; no atribuir sabotaje sin prueba.

C47 se retira también del seguimiento físico macro deV02; su memoria queda archivada. No se crea otro observatorio ferroviario que sustituya la ficha excluida.

Indicadores con periodo/unidad yfuente primaria; ausencia de datos no equivale a ausencia de riesgo. Revisión semanal, sin vigilancia continua.

Revisión semanal o evidencia primaria autorizada; no vigilancia continua ni alta automática.

[[ACTUALIZACION_SEMANAL_231_2026_11_08]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_11]].

<details>
<summary>W44 y memoria anterior - sustituido08-nov-2026; original integro con su corte</summary>

---
presion: "🔴 CRÍTICA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-10-31 22:25:41 Europe/Madrid"
ultima_revision: 2026-10-31
triggers_activos: 1
triggers_parciales: 2
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W44"
revision_inventario: "2026-11-01"
decision_inventario: "Luis — retirar Urda y absorber DeepSeek;TASK271"
cierre_operativo: "2026-11-01 00:21:48 Europe/Madrid"
---

# VECTOR 02 Energia y nodos geoeconomicos

> Cierre operativo W44 autorizado por Luis el01-nov: marítimo pasa de ↑ a →, factor1; publicación autorizada. Precierre factual: base de seis vectores31-oct22:25:41; comprobación adicional marítimo/OPEP+ hasta01-nov00:21:48, sin barrido exhaustivo de todas las fuentes del intervalo. El resto del domingo no está observado. Los datos conservan sus periodos originales.




## Estado operativo W44

**🔴 Crítica · ↑ · carga primaria 52,68.** Semáforo y tendencia estructural conservados; no derivados mecánicamente de la carga o de una ficha.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_07_08_Grid_Stress_IA]] | 22,08 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]] | 12,60 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]] | 18,00 |

## Evidencia y límites

[ACER27-oct](https://acer.europa.eu/news/eu-gas-storage-75-filled) documenta exposición de gas/costes; MPID345 tiene vigencia sin corte comercial demostrado. El contadorOMI no mide ataquesW44 o barriles. Urda sale deV02 por decisión de ámbito macro, no por normalización del servicio. SoloGrid,Gas yMarítimo suman carga primaria.

## Auditoría de condiciones propias

Contadores previos conservados como heredados; no son recuentos de activaciones revalidadasW44. La retirada de fichas no modifica los umbrales de vector.

| Condición | Prueba / población | Resultado W44 |
|---|---|---|
| V02-01 | primacasco>0,5% | No verificablecotizaciones/corredor; distinto deM-A1,5%. |
| V02-02 | tránsitoenergético−20%media14d | No verificableserie/denominador. |
| V02-03 | dañoterminal reducecapacidadglobal>1Mb/d | No verificablecapacidad/causa; dañosbuques no terminales. |
| V02-04 | desvío>30%volumennominal | No verificablecorredor/serie/denominador. |
| V02-05 | orden202(c)/EEA3equivalente conobligación | Antecedentejurídicoheredado, sin nuevaorden/ejecución recuperada;[S12](https://www.eirgrid.ie/grid/grid-codes-and-compliance-overview/grid-code-modifications)FRT no equivale. |

### Definiciones canónicas conservadas

- **Trigger 01 (Prima de Seguro):** Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito.
- **Trigger 02 (Interrupción de Tránsito):** Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días.
- **Trigger 03 (Daño de Infraestructura):** Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd.
- **Trigger 04 (Desvío de Rutas):** Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia.
- **Trigger 05 (Emergencia Física de Red):** Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema.

## Observatorio estructural — actualización W44

**Grid/C14/C46:** fuente operador/regulador; MW/horas de conexión/corte/autogeneración, proyecto ycausa; licencia hídrica/geografía/potencia; cumplimiento/derogaciónMPID345 yMWrealmenteafectados. [L04](https://www.iea.org/reports/powering-artificial-intelligence)antecedenteIEA: colas especulativas/duplicadas; no convertir solicitud en capacidad.

**Gas/C12/C36:** ACER/operadores/estadística; stockTWh/%y gasday porpaís, flujosGNL/unidad/periodo, demanda/clima, coste/factura yrestricciónindustrialreal. OPEPcuota no producción/exportación. **Marítimo/C15/C32:** corredor, dosprimascomparables%casco, denegaciónhoras, volumenyduración, desvíos ybunkering; no atribuir sabotaje sin prueba.

C47 se retira también del seguimiento físico macro deV02; su memoria queda archivada. No se crea otro observatorio ferroviario que sustituya la ficha excluida.

Indicadores con periodo/unidad yfuente primaria; ausencia de datos no equivale a ausencia de riesgo. Revisión semanal, sin vigilancia continua.

[[ACTUALIZACION_SEMANAL_231_2026_11_01]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_11]].

<details>
<summary>Estado previo al cierre operativo01-nov — histórico; enlaces al radar de octubre reparados</summary>

---
presion: "🔴 CRÍTICA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-10-31 22:25:41 Europe/Madrid"
ultima_revision: 2026-10-31
triggers_activos: 1
triggers_parciales: 2
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W44"
revision_inventario: "2026-11-01"
decision_inventario: "Luis — retirar Urda y absorber DeepSeek;TASK271"
---

# VECTOR 02 Energia y nodos geoeconomicos

> Adenda de inventario 01-nov-2026, decisión expresa de Luis: Urda retirado por falta de transmisión macro autónoma suficiente y DeepSeek archivada por absorción en V04. Corte factual conservado:31-oct22:25:41; no nueva actualidad dominical. Marítimo conserva E1/P4/peso4,5/↑; la propuesta de tendencia estable no se aplica.

> Precierre W44 · nominal 01-nov-2026 · corte factual 2026-10-31 22:25:41 Europe/Madrid. Domingo01-nov no observado. A y B aprobadas por Luis el31-oct, TASK_270_ACTUALIZACION_231_W44. Aplicado localmente; publicación W44 no autorizada.

## Estado operativo W44

**🔴 Crítica · ↑ · carga primaria 56,28.** Semáforo y tendencia estructural conservados; no derivados mecánicamente de la carga o de una ficha.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_07_08_Grid_Stress_IA]] | 22,08 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]] | 12,60 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]] | 21,60 |

## Evidencia y límites

[ACER27-oct](https://acer.europa.eu/news/eu-gas-storage-75-filled) documenta exposición de gas/costes; MPID345 tiene vigencia sin corte comercial demostrado. El contadorOMI no mide ataquesW44 o barriles. Urda sale deV02 por decisión de ámbito macro, no por normalización del servicio. SoloGrid,Gas yMarítimo suman carga primaria.

## Auditoría de condiciones propias

Contadores previos conservados como heredados; no son recuentos de activaciones revalidadasW44. La retirada de fichas no modifica los umbrales de vector.

| Condición | Prueba / población | Resultado W44 |
|---|---|---|
| V02-01 | primacasco>0,5% | No verificablecotizaciones/corredor; distinto deM-A1,5%. |
| V02-02 | tránsitoenergético−20%media14d | No verificableserie/denominador. |
| V02-03 | dañoterminal reducecapacidadglobal>1Mb/d | No verificablecapacidad/causa; dañosbuques no terminales. |
| V02-04 | desvío>30%volumennominal | No verificablecorredor/serie/denominador. |
| V02-05 | orden202(c)/EEA3equivalente conobligación | Antecedentejurídicoheredado, sin nuevaorden/ejecución recuperada;[S12](https://www.eirgrid.ie/grid/grid-codes-and-compliance-overview/grid-code-modifications)FRT no equivale. |

### Definiciones canónicas conservadas

- **Trigger 01 (Prima de Seguro):** Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito.
- **Trigger 02 (Interrupción de Tránsito):** Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días.
- **Trigger 03 (Daño de Infraestructura):** Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd.
- **Trigger 04 (Desvío de Rutas):** Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia.
- **Trigger 05 (Emergencia Física de Red):** Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema.

## Observatorio estructural — actualización W44

**Grid/C14/C46:** fuente operador/regulador; MW/horas de conexión/corte/autogeneración, proyecto ycausa; licencia hídrica/geografía/potencia; cumplimiento/derogaciónMPID345 yMWrealmenteafectados. [L04](https://www.iea.org/reports/powering-artificial-intelligence)antecedenteIEA: colas especulativas/duplicadas; no convertir solicitud en capacidad.

**Gas/C12/C36:** ACER/operadores/estadística; stockTWh/%y gasday porpaís, flujosGNL/unidad/periodo, demanda/clima, coste/factura yrestricciónindustrialreal. OPEPcuota no producción/exportación. **Marítimo/C15/C32:** corredor, dosprimascomparables%casco, denegaciónhoras, volumenyduración, desvíos ybunkering; no atribuir sabotaje sin prueba.

C47 se retira también del seguimiento físico macro deV02; su memoria queda archivada. No se crea otro observatorio ferroviario que sustituya la ficha excluida.

Indicadores con periodo/unidad yfuente primaria; ausencia de datos no equivale a ausencia de riesgo. Revisión semanal, sin vigilancia continua.

[[ACTUALIZACION_SEMANAL_231_2026_11_01]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_10_r1]].

<details>
<summary>Estado anterior a las retiradas autorizadas01-nov2026 — histórico íntegro</summary>

---
presion: "🔴 CRÍTICA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-10-31 22:25:41 Europe/Madrid"
ultima_revision: 2026-10-31
triggers_activos: 1
triggers_parciales: 2
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W44"
---

# VECTOR 02 Energia y nodos geoeconomicos

> Precierre W44 · nominal 01-nov-2026 · corte factual 2026-10-31 22:25:41 Europe/Madrid. Domingo01-nov no observado. A y B aprobadas por Luis el31-oct, TASK_270_ACTUALIZACION_231_W44. Aplicado localmente; publicación W44 no autorizada.

## Estado operativo W44

**🔴 Crítica · ↑ · carga primaria 64,68.** Semáforo y tendencia estructural conservados; no derivados mecánicamente de la carga o de una ficha.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_07_08_Grid_Stress_IA]] | 22,08 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]] | 12,60 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]] | 21,60 |
| [[Evento_E1_2026_10_28_Urda_Interrupcion_Corredor_Madrid_Andalucia]] | 8,40 |

## Evidencia y límites

[S11](https://acer.europa.eu/news/eu-gas-storage-75-filled)ACER27-oct aporta exposición de gas/costes con periodos distintos; [S12](https://www.eirgrid.ie/grid/grid-codes-and-compliance-overview/grid-code-modifications) confirma MPID345efectivo27-oct sin corte comercial demostrado. [S13](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx)OMI acumulado no cantidad de ataquesW44 ni barriles. [R01](https://grupo.renfe.com/es/es/sala-de-prensa/noticias/2026/10/comunicado-renfe-accidente-urda) acredita interrupción ferroviariaUrda: nuevaE1delimitada, sin activar umbrales marítimos/energéticos del vector. Red/gas/rutas y corredor se suman una vez por primario, sin deducir crisis soberana.

## Auditoría de condiciones propias

Contadores previos conservados como heredados; no son recuentos de activaciones revalidadasW44. Urda no modifica los umbrales de vector.

| Condición | Prueba / población | Resultado W44 |
|---|---|---|
| V02-01 | primacasco>0,5% | No verificablecotizaciones/corredor; distinto deM-A1,5%. |
| V02-02 | tránsitoenergético−20%media14d | No verificableserie/denominador. |
| V02-03 | dañoterminal reducecapacidadglobal>1Mb/d | No verificablecapacidad/causa; dañosbuques no terminales. |
| V02-04 | desvío>30%volumennominal | No verificablecorredor/serie/denominador. |
| V02-05 | orden202(c)/EEA3equivalente conobligación | Antecedentejurídicoheredado, sin nuevaorden/ejecución recuperada;[S12](https://www.eirgrid.ie/grid/grid-codes-and-compliance-overview/grid-code-modifications)FRT no equivale. |

### Definiciones canónicas conservadas

- **Trigger 01 (Prima de Seguro):** Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito.
- **Trigger 02 (Interrupción de Tránsito):** Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días.
- **Trigger 03 (Daño de Infraestructura):** Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd.
- **Trigger 04 (Desvío de Rutas):** Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia.
- **Trigger 05 (Emergencia Física de Red):** Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema.

## Observatorio estructural — actualización W44

**Grid/C14/C46:** fuente operador/regulador; MW/horas de conexión/corte/autogeneración, proyecto ycausa; licencia hídrica/geografía/potencia; cumplimiento/derogaciónMPID345 yMWrealmenteafectados. [L04](https://www.iea.org/reports/powering-artificial-intelligence)antecedenteIEA: colas especulativas/duplicadas; no convertir solicitud en capacidad.

**Gas/C12/C36:** ACER/operadores/estadística; stockTWh/%y gasday porpaís, flujosGNL/unidad/periodo, demanda/clima, coste/factura yrestricciónindustrialreal. OPEPcuota no producción/exportación. **Marítimo/C15/C32:** corredor, dosprimascomparables%casco, denegaciónhoras, volumenyduración, desvíos ybunkering; no atribuir sabotaje sin prueba.

**C47Urda:** fuenteRenfe/Adif e investigación cuandoexista; estado de corredor porfecha/hora, trenes/usuariosafectados ydenominador, horas/tiempo/costealternativo/capacidadrestituida. Programaciónhasta03-nov no plazo de reapertura. Medidas/anuncios/pagos/ejecución separados. Observatorio conserva sensores de la ficha; no segunda carga.

Indicadores con periodo/unidad yfuente primaria; ausencia de datos no equivale a ausencia de riesgo. Revisión semanal, sin vigilancia continua.

[[ACTUALIZACION_SEMANAL_231_2026_11_01]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_10_r1]].



<details>
<summary>W43 y memoria anterior — sustituido31-oct-2026; texto histórico íntegro</summary>

---
presion: "🔴 CRÍTICA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-10-24 20:23:28 Europe/Madrid"
ultima_revision: 2026-10-24
triggers_activos: 1
triggers_parciales: 2
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W43"
---

# VECTOR 02 Energia y nodos geoeconomicos

> Precierre W43 · nominal 25-oct-2026 · corte factual 2026-10-24 20:23:28 Europe/Madrid. Domingo25 no observado. A y B aprobadas por Luis, TASK_255_ACTUALIZACION_231_W43. Versión W43 autorizada para publicación por Luis el24-oct2026.

## Estado operativo W43

**🔴 Crítica · ↑ · carga primaria 55,38.** Semáforo y tendencia estructural conservados; no derivados mecánicamente de carga o tendencia de ficha.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_07_08_Grid_Stress_IA]] | 22,08 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]] | 11,70 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]] | 21,60 |

## Evidencia y límites

[PJM22-oct](https://insidelines.pjm.com/pjm-ferc-focus-on-large-load-challenges-at-tech-conference/) aporta mecanismo de demanda continua y mantenimiento, sin corte CPD completo. [OMI22-oct](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx) mantiene recurrencia física; no se deducen primas o barriles paralizados del contador. [GIE, panel24-oct](https://www.gie.eu/) mejora indicativamente inventario: gas day no identificado, sin prueba de racionamiento. MPID345 efectivo27-oct y controles de permisos siguen observación separada, no apagón consumado.

## Auditoría de condiciones propias

Contadores previos conservados como heredados; la cobertura por cláusula es la siguiente, sin convertir faltantes en cero.

| Condición | Prueba / población | Resultado W43 |
|---|---|---|
| V02-01 | Prima adicional >0,5% del casco por tránsito | NO VERIFICABLE: faltan cotizaciones primarias comparables y corredor/base temporal. |
| V02-02 | Tránsito energético −20% en media móvil14d | NO VERIFICABLE: daños OMI no son serie de volumen/tránsito. [S19](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx) |
| V02-03 | Daño a terminales con pérdida global >1Mb/d | NO ACREDITADO completo: no se cuantifica pérdida de capacidad exportadora global. [S19](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx) |
| V02-04 | Desvío >30% del volumen nominal regular | NO VERIFICABLE: faltan denominador, corredor y rutas comparables. |
| V02-05 | Orden202(c), EEA3 o instrucción equivalente con obligación operativa | Antecedente jurídico W42 conservado; no nueva activación completa revalidada. PJM22-oct explica mecanismo; advisory no es EEA3 ni nuevo despacho obligatorio. [S14](https://insidelines.pjm.com/pjm-ferc-focus-on-large-load-challenges-at-tech-conference/)/[S15](https://insidelines.pjm.com/operations-update-pjm-issues-capacity-advisory-for-oct-19/) |

### Definiciones canónicas conservadas
- **Trigger 01 (Prima de Seguro):** Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito.
- **Trigger 02 (Interrupción de Tránsito):** Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días.
- **Trigger 03 (Daño de Infraestructura):** Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd.
- **Trigger 04 (Desvío de Rutas):** Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia.
- **Trigger 05 (Emergencia Física de Red):** Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema.

## Observatorio V02 — C14/C36/C46

Electricidad: MW/horas efectivos de conexión, autogeneración o corte, potencia y causa. Agua: licencia, jurisdicción y capacidad impedida; HEUF no moratoria energética. Irlanda: [MPID345](https://cms.eirgrid.ie/sites/default/files/publications/MPID345-CRU-Approval-271026.pdf), aprobación22-sep/efecto27-oct futuro; permanencia en red no curtailment comercial probado. Marítimo: dos primas comparables %casco/corredor, denegaciones≥48h, volumen/duración física y bunkering. Gas: TWh/%, flujos/GNL, demanda climática y uso industrial. No igualar stock a racionamiento.


[[ACTUALIZACION_SEMANAL_231_2026_10_25]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_10_r1]].


<details>
<summary>Estado W42 y memoria previa — sustituido24-oct2026, preservado íntegro</summary>

---
presion: "🔴 CRÍTICA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-10-17 11:51 Europe/Madrid"
ultima_revision: 2026-10-17
triggers_activos: 1
triggers_parciales: 2
alcance_contadores: "Heredados; no recuento de activaciones revalidadas W42"
---

# VECTOR 02 Energia y nodos geoeconomicos

> Precierre W42 · nominal 18-oct-2026 · corte factual 2026-10-17 11:51 Europe/Madrid. Domingo 18 no observado. A y B aprobadas por Luis, TASK_226. Versión W42 y revisión de tesis aprobadas para publicación por Luis el 17-oct-2026.

## Estado operativo — precierre W42

**🔴 Crítica · ↑ · carga primaria 53,94.** Semáforo y tendencia estructural conservados: no se deducen mecánicamente de una tendencia de evento ni de la suma de cargas.

| Evento primario | Carga |
|---|---|
| [[Evento_E0_2026_07_08_Grid_Stress_IA]] | 20,64 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]] | 21,60 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]] | 11,70 |

## Evidencia W42

[DOE 202-26-50](https://www.energy.gov/ceser/federal-power-act-section-202c-pjm-interconnection-llc-pjm-order-no-202-26-50): emitida 12-oct, vigencia 13–16-oct; autoridad temporal para recursos específicos y permiso de respaldo de centros de datos. Al corte ha vencido la vigencia operativa; obligaciones informativas no desaparecen. [PJM, 13-oct, actualizado 14-oct](https://insidelines.pjm.com/operations-update-extends-maximum-generation-alert-calls-on-demand-response/): gestión de demanda/preemergencia por calor y mantenimiento, sin uso de la autoridad de respaldo de grandes cargas en esa comunicación. [PJM 15-oct](https://insidelines.pjm.com/providing-reliable-electricity-in-a-new-reality/): demanda nueva de centros de datos 24/7 durante todo el año supera incorporación de generación/transmisión y estrecha ventanas de mantenimiento; sigue sin usar respaldo. La recurrencia y restricción estructural fundamentan ↑, conservando E0/P4. [Craig, DOE 49](https://www.energy.gov/documents/doe-order-no-202-26-49): vigente 27-sep–25-dic; informe de disponibilidad exigido el 10-oct no recuperado. Plazo ya vencido: NO VERIFICABLE, sin inferir incumplimiento.

[OMI, actualización 14-oct](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx): registro acumulado 113 incidentes / 24 fallecidos, frente 100/24 al 09-oct. +13 registros no equivale a trece sucesos W42. GFS PRIDE, 13-oct, hundido en Ormuz; daños 11/13-oct documentados. Clase VLCC/GNL, interrupción de 5 Mb/d durante más de 48 h y dos primas comparables no verificados. Se conserva E1/P4/↑ por continuidad del episodio; no se inventa una activación nueva de los umbrales completos.

[GIE, panel con marca 16-oct 06:00 CEST](https://www.gie.eu/): UE 840,80 TWh / 74,22%; Alemania 60,62%, España 77,94%. La marca del panel no se transforma en gas day sin metadatos. Base ENTSOG 01-oct 72%≈811 TWh es antecedente, no variación semanal comparable. Inventario no acredita racionamiento industrial; la reposición es contraevidencia frente a caída ininterrumpida. E0/P3/→, con sensibilidad al frío, GNL y flujos.

## Auditoría de condiciones propias

Contadores heredados **1 activos / 2 parciales**; no recuento de umbrales revalidados W42.

| Trigger | Auditoría W42 |
|---|---|
| 01 | NO VERIFICABLE: falta prima>0,5% del casco por tránsito y comparación completa. |
| 02 | NO VERIFICABLE: falta caída>20% de tránsito energético en media móvil14 días. |
| 03 | PARCIAL: incidentes no prueban terminal exportadora ni pérdida global>1 Mb/d. |
| 04 | NO VERIFICABLE: falta desvío>30% del volumen nominal. |
| 05 | ACTO NORMATIVO: DOE50 fue efectivo13–16oct, ya vencido operativamente; DOE49 sigue vigente. No equivale a CPD>50 MW/4h ni a respaldo realmente utilizado. |

### Definiciones canónicas conservadas

- **Trigger 01 (Prima de Seguro):** Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito.
- **Trigger 02 (Interrupción de Tránsito):** Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días.
- **Trigger 03 (Daño de Infraestructura):** Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd.
- **Trigger 04 (Desvío de Rutas):** Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia.
- **Trigger 05 (Emergencia Física de Red):** Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema.

## 1. VECTOR ESTRUCTURAL

- **Fuerzas:** Control físico, extracción y distribución de recursos energéticos primarios e infraestructura crítica de transporte logístico.
- **Mecanismos:** Control de cuotas de producción, fijación de primas de riesgo marítimo-energético y redireccionamiento de flujos de gas licuado y crudo.
- **Chokepoints:** Estrechos de tránsito estratégico (Ormuz, Malaca, Bab el-Mandeb), canales transoceánicos (Suez, Panamá) e infraestructuras de regasificación.
- **Transmisión:** Impacta en V01 (inflación de oferta y tipos de interés) y V05 (costes basales de producción industrial).

## Observatorio energía y renta — C36

Stock TWh/% por país y gas day si consta, flujos GNL/gasoducto, demanda y curtailment industrial; seguros %casco por corredor/duración, tránsito y fletes. España: factura efectiva, IPC energía y renta disponible; distinguir IPC interanual e IAPC anual proyectado. No ficha adicional ni atribución causal automática.

[[ACTUALIZACION_SEMANAL_231_2026_10_18]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_10_r1]].

<details>
<summary>Historial anterior a la aplicación B del 17-oct-2026 — no es estado vigente</summary>

# VECTOR 02 Energia y nodos geoeconomicos

## Estado operativo — precierre W41

**🔴 Crítica · ↑ · carga primaria 47,46.** Corte 2026-10-10 20:38 Europe/Madrid; decisiones Luis A/B aplicadas TASK_202. Semáforo estructural conservado; V04 tendencia→ coherente con recalibraciónautorizada, sin inferirla deltotal.

- [[Evento_E0_2026_07_08_Grid_Stress_IA]]: 15,60.
- [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]]: 20,16.
- [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]]: 11,70.

## Evidencia W41

[DOE 202-26-49](https://www.energy.gov/documents/doe-order-no-202-26-49), publicado 25-sep, efectivo 27-sep–25-dic: vigencia heredada; **cláusula D exige informe 10-oct, H fija vigencia**. Entrega/publicación no recuperada al corte; jornada estadounidense aún incompleta. No inferir incumplimiento ni despacho. [OMI al 09-oct](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx): 100 incidentes/24 fallecidos, frente 88/24 al 30-sep. +12 en el registro acumulado no significa 12 sucesos durante W41. GHANA PROSPERITY 03-oct, GAS VELA/CAMEROON PROSPERITY/LIPSI 04-oct, ON PEACE 05-oct (12 heridos), ST1 (06-oct): daños registrados. [LMA/JWC](https://lmalloyds.com/specialist_area/marine/): JWLA 035 referenciada, sin prima universal. [ENTSOG, publicado 08-oct](https://www.entsog.eu/sites/default/files/2026-10/SO0072-26_Winter%20Supply%20Outlook%202026-27.pdf): base 01-oct, almacenamiento 72%≈811 TWh frente 83%≈940 TWh un año antes; publicación nueva con base anterior al corte W40. Escenarios 29%/13% de stock final bajo hipótesis GNL no son restricciones industriales observadas.

## Auditoría de condiciones propias

**Contadores estructurales heredados: 1 activos / 2 parciales.** No son un recuento de activaciones verificadas nuevamente en W41. Se conserva su procedencia y se audita la cobertura de cada cláusula.

| Trigger | Auditoría W41 |
|---|---|
| 01 | NO VERIFICABLE: primas de seguro según corredor/fecha/valor de casco no recuperadas para acreditar >0,5%. |
| 02 | NO VERIFICABLE: falta tránsito de buques energéticos y media móvil 14 d que pruebe caída>20%. |
| 03 | NO ACREDITADO COMPLETO: daños registrados OMI no identifican terminalexportadora y reducción global>1 Mb/d. |
| 04 | NO VERIFICABLE: falta volumen nominal desviado>30% del tráfico regular con universo/periodo. |
| 05 | ACTIVACIÓN NORMATIVA HEREDADA: DOE 49 vigente; no nueva activación por plazo 10-oct. Orden no mide despacho, MW de CPD ni corte 4 h de trigger C de Grid. |

### Definiciones canónicas conservadas

- **Trigger 01 (Prima de Seguro):** Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito.
- **Trigger 02 (Interrupción de Tránsito):** Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días.
- **Trigger 03 (Daño de Infraestructura):** Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1 M bpd.
- **Trigger 04 (Desvío de Rutas):** Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia.
- **Trigger 05 (Emergencia Física de Red):** Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema.

## 1. VECTOR ESTRUCTURAL
- **Fuerzas:** Control físico, extracción y distribución de recursos energéticos primarios e infraestructura crítica de transporte logístico.
- **Mecanismos:** Control de cuotas de producción, fijación de primas de riesgo marítimo-energético y redireccionamiento de flujos de gas licuado y crudo.
- **Chokepoints:** Estrechos de tránsito estratégico (Ormuz, Malaca, Bab el-Mandeb), canales transoceánicos (Suez, Panamá) e infraestructuras de regasificación.
- **Transmisión:** Impacta en V01 (inflación de oferta y tipos de interés) y V05 (costes basales de producción industrial).


## Transmisión España — energía, inflación y renta disponible (C36)

[INEavance Sept](https://ine.es/dyngs/Prensa/es/adIPC0926.html): IPC 4,9%YoY, subyacente 3,1%, dato adelantado 29-sept. [Bd E09-oct](https://www.bde.es/wbe/es/publicaciones/analisis-economico-investigacion/proyecciones-macro-informe-trimestral/proyecciones-e-informe-trimestral-de-la-economia-espanola-tercer-trimestre-2026.html): hipótesisgas yprevisiones, no efecto atribuible a elección. Sensores: IPC final/componentes energéticos, facturas, demanda/stock GNL y medidas fiscales vigentes. Separar turismo de energía y IPCYoY de IAPCmedioanual. Integrado en V02/gas, sin carga propia.

[[ACTUALIZACION_SEMANAL_231_2026_10_11]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_10_r1]].


<details>
<summary>Estado anterior W40 y memoria previa; sustituido por W41</summary>

# 📝 Energía y nodos geoeconómicos

## 0. Estado operativo — precierre W40

**🔴 Crítica · ↑ · carga primaria 46,98.** Semáforo y tendencia conservados; carga derivada de las fichas, no señal autónoma. Corte 2026-10-03 02:06 Europe/Madrid; aplicación 03-oct.

[Orden DOE 202-26-49, publicada 25-sep](https://www.energy.gov/documents/doe-order-no-202-26-49): Craig1, vigencia 27-sep–25-dic; exige disponibilidad y despacho cuando necesario, no acredita despacho realizado ni CPD >50 MW obligado ≥4h. Informe de disponibilidad exigido 10-oct. A/B sin moratoria energética o EEA2 por CPD+calor acreditadas; C no cumple condiciones completas; D/E/F sin evidencia suficiente de curtailment, moratoria hídrica o sanción WUE. Menor novedad relativa no prueba resolución del problema. C14 agua se integra aquí.

[IMO, estado 30-sep](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx): 88 incidentes y 24 fallecidos, frente a 85/24 al corte anterior. AL FUNTAS 28-sep, SINBAD y MERSIN PROSPERITY 29-sep, daños sin contaminación descrita. Recurrencia material, pero no acredita daño crítico VLCC/GNL, dos cotizaciones ≥1,5% durante ≥48h, bunkering imposible ni cierre >5 Mb/d durante >48h. [LMA/JWC](https://lmalloyds.com/specialist_area/marine/): JWLA-035 sigue referenciada; las primas se negocian individualmente. E1 conservado, sin nueva activación completa de A–D.

[GIE, instantánea 02-oct 06:00 CEST](https://www.gie.eu/): UE 810,70 TWh/71,64%, Alemania 58,03%, Países Bajos 58,88%. Frente a 26-sep: UE +13,50 TWh/+1,19 pp; Alemania +0,96 pp y Países Bajos +2,05 pp. Alivio marginal observable; no garantiza suministro invernal sin balances de demanda, clima y flujos. P3/→ conservados, peso 3,9.

### Auditoría de condiciones propias

Contadores heredados 1 activo/2 parciales. Trigger05 mantiene continuidad normativa DOE49; no equivale a activar C de Grid. Falta evidencia completa de capacidad/plazos de otras cláusulas, primas marítimas y bloqueo. Gas mejora sin acreditar resolución de vulnerabilidad.

Fuentes consultadas 03-oct salvo calendarios identificados como heredados; detalle [[ACTUALIZACION_SEMANAL_231_2026_10_04]]. Observatorios y calendario [[Radar_Eventos_2026_10_r1]]. Las bases W39 que siguen son antecedentes fechados; prevalece este estado.

<details>
<summary>Estado operativo W39 sustituido; memoria íntegra</summary>

## 0. ESTADO OPERATIVO — precierre W39

**🔴 Crítica · ↑ · carga primaria 47,2.** Semáforo conservado; no nueva activación por ampliar inventario. Corte 2026-09-26 20:48 Europe/Madrid; revisión aplicada 27-sep.

DOE: las órdenes **202-26-46 (Schahfer 17/18, MISO)** y **47 (Culley 2, MISO)** se emitieron el 18-sep y rigen 20-sep–18-dic. La **48 (Duke)** rigió 18–21-sep y contempla respaldo antes/durante EEA3; autorización no acredita despacho efectivo ni obligación CPD >50 MW durante ≥4 horas. La **49 (Craig 1, SPP)** se publicó 25-sep y empieza **27-sep**, todavía futura al corte.

Loudoun: decisión de 15-sep para considerar una resolución el **20-oct**, noticia publicada 17-sep y actualizada 24-sep. La pausa legislativa propuesta no es una moratoria energética ya adoptada ni afecta automáticamente solicitudes administrativas. La Comisión Europea propuso el 21-sep un sistema de clasificación de centros de datos >500 kW sujeto a control institucional; no es sanción por WUE sectorial >0,5 L/kWh.

Fuentes consultadas 27-sep: [DOE46](https://www.energy.gov/documents/doe-order-no-202-26-46), [DOE47](https://www.energy.gov/documents/doe-order-no-202-26-47), [DOE48](https://www.energy.gov/documents/doe-order-no-202-26-48), [DOE49](https://www.energy.gov/documents/doe-order-no-202-26-49), [Loudoun](https://www.loudoun.gov/m/newsflash/home/detail/10874), [Comisión, 21-sep](https://commission.europa.eu/news-and-media/news/making-data-centres-energy-efficient-thanks-new-eu-rating-system-2026-09-21_en). Se conserva P4/→: restricción general persistente, sin acreditar el impedimento específico exigido por A–F.

OMI al **24-sep**: **85 incidentes confirmados y 24 marinos fallecidos**, frente a 80/22 en la base anterior al 16-sep. El incremento acumulado +5/+2 no significa que todos ocurrieran en esta semana. La relación incluye daños a AL MARYAH y LR STEPHANIE el 21-sep y CAPE DAO el 23-sep; no documenta por sí sola hundimiento de VLCC/GNL ni cierre de Ormuz >5 Mb/d durante >48 h.

La circular vigente recuperada sigue siendo JWLA-035. JWC delimita áreas; no fija una prima universal. No se han obtenido las dos cotizaciones independientes exigidas por A. Fuentes consultadas 27-sep: [OMI, relación de incidentes](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx), [LMA/JWC](https://lmalloyds.com/specialist_area/marine/). Se conserva E1/P4/↑ por recurrencia física; la intensidad económica queda incompletamente medida.

Gas incorpora carga 12,0; la instantánea GIE no acredita restricción física.

### Auditoría de triggers propios

- 01 — PARCIAL HEREDADO; NO VERIFICABLE cuantitativamente en W39: falta prima comparable >0,5% del casco por tránsito.
- 02 — PARCIAL HEREDADO; NO VERIFICABLE cuantitativamente: recuento OMI no mide caída de tránsito energético >20% en media móvil de 14 días.
- 03 — NO VERIFICABLE: incidentes no acreditan daño en terminales con reducción global >1 Mb/d.
- 04 — NO VERIFICABLE: sin serie de desvío >30% del volumen nominal.
- 05 — ACTIVO ESTRUCTURAL HEREDADO: órdenes 202(c) preservan generación fuera del régimen ordinario y autorizan respaldo. Las nuevas órdenes confirman continuidad institucional; no prueban despacho realizado ni activan el trigger C del evento Grid.

Contadores de metadatos conservados como estado estructural previo; no equivalen a umbrales revalidados esta semana. Las condiciones canónicas permanecen en §4 y la matriz de límites en [[ACTUALIZACION_SEMANAL_231_2026_09_27]]. Las manifestaciones y series anteriores conservan sus fechas.

</details>

## 1. VECTOR ESTRUCTURAL
- **Fuerzas:** Control físico, extracción y distribución de recursos energéticos primarios e infraestructura crítica de transporte logístico.
- **Mecanismos:** Control de cuotas de producción, fijación de primas de riesgo marítimo-energético y redireccionamiento de flujos de gas licuado y crudo.
- **Chokepoints:** Estrechos de tránsito estratégico (Ormuz, Malaca, Bab el-Mandeb), canales transoceánicos (Suez, Panamá) e infraestructuras de regasificación.
- **Transmisión:** Impacta en V01 (inflación de oferta y tipos de interés) y V05 (costes basales de producción industrial).

## 2. TESIS INTERPRETATIVA — base anterior; lectura W39 en §0
La energía define el suelo de costes del sistema productivo global. El control físico de los chokepoints logísticos y la capacidad de extracción de barriles/gas suplantan la capacidad de los bancos centrales para contener la inflación mediante variables nominales. La dependencia del GNL eleva la vulnerabilidad sistémica al sustituir la seguridad de los gasoductos por la volatilidad de la fricción oceánica y el arbitraje de fletes.

**Tesis asociada:** [[TESIS_04_Multipolaridad_Logistica]]

## 3. ESTADO ESTRUCTURAL

La Orden DOE 202-26-45 documenta tensión general de red y la OMI eleva a 80 los ataques verificados en Ormuz y sus proximidades, con al menos 22 fallecidos. JWLA-035 sustituye 034 y modifica el mar Negro. Se mantiene ↑; ni la circular fija primas ni una orden general activa el trigger CPD. La dominancia activa y los contadores del vector son estado estructural heredado, no tres activaciones nuevas.

Fuentes primarias consultadas 19/09: [doe](https://www.energy.gov/documents/doe-order-no-202-26-45) · [doe44](https://www.energy.gov/ceser/federal-power-act-section-202c-transalta-order-no-202-26-44) · [imo](https://www.imo.org/en/mediacentre/pressbriefings/pages/stop-attacking-ships-and-seafarers-imo-secretary-general.aspx) · [jwc](https://lmalloyds.com/wp-content/uploads/2026/09/JWLA-035-Black-Sea.pdf).

Los antecedentes conservados al final no son cotizaciones ni estados vigentes. La interpretación de régimen permanece falsable; el estado operativo se determina en §0.

## 4. MECANIZACIÓN OPERACIONAL
### Métricas Verificables
- **Prima de Seguro Marítimo:** Variación del coste de seguro de guerra en zonas marítimas de exclusión (Lloyd's).
- **Índice de Fletes Energéticos:** Coste logístico de arrendamiento diario de buques de crudo (VLCC) y gas licuado.
- **Tránsito de Chokepoints:** Volumen diario de barriles y metaneros verificados en estrechos estratégicos.
- **Almacenamiento Estratégico:** Porcentaje de llenado de reservas energéticas de las economías centrales.
- **Adecuación de red para grandes cargas:** Declaraciones EEA, órdenes de emergencia 202(c), capacidad firme disponible, generación de respaldo activada y plazos de interconexión de cargas de gran escala.

### Triggers Objetivos
- **Trigger 01 (Prima de Seguro):** Incremento de las primas de seguro de guerra marítimo > 0.5% del valor del buque por tránsito.
- **Trigger 02 (Interrupción de Tránsito):** Caída en el tránsito de buques energéticos en chokepoints > 20% en promedio móvil de 14 días.
- **Trigger 03 (Daño de Infraestructura):** Daño estructural físico confirmado en terminales clave de exportación que reduzca la capacidad global en > 1M bpd.
- **Trigger 04 (Desvío de Rutas):** Desvío de más del 30% del volumen nominal del tráfico naviero regular hacia rutas alternativas de larga distancia.
- **Trigger 05 (Emergencia Física de Red):** Orden 202(c), EEA 3 o instrucción equivalente que obligue a despachar generación fuera de régimen ordinario, activar respaldo o interrumpir grandes cargas para preservar la fiabilidad del sistema.

### Invalidaciones Parciales (Señales de descompresión)
- Retorno de las primas de seguro marítimo a niveles estándar (< 0.05% del valor del casco).
- Estabilización del coste de fletes (VLCC) dentro de la media móvil de 90 días histórica.
- Restablecimiento del tránsito regular verificado por estrechos bloqueados durante más de 30 días ininterrumpidos.
- Inventarios agregados de gas en economías centrales superando el 90% de su capacidad.

## 5. DOMINANCIA ESTRUCTURAL
- **Condición de Dominancia:** Este vector domina cuando el suministro físico de hidrocarburos se interrumpe materialmente, los costes logísticos bloquean el comercio energético primario o una emergencia de generación/transmisión obliga a activar recursos extraordinarios o limitar cargas críticas.
- **Transmisores Secundarios:** V01 (shock inflacionario importado) y V04 (ruptura de cadenas de suministro).
- **Pérdida de Dominancia:** Cede una vez que la oferta física se reequilibra o las reservas estratégicas absorben el shock inicial, devolviendo la tensión al plano monetario.

## 6. EXCLUSIONES Y RUIDO
- **Ruido:** Amenazas retóricas sin despliegue físico de fuerzas ni alteración en las primas de seguro. Volatilidad del precio spot sin interrupción física documentada.
- **Exclusión:** Inflación originada puramente por expansión monetaria de base o devaluación de divisa.

## 7. EVENTOS ASOCIADOS
- [[Evento_E0_2026_07_08_Grid_Stress_IA]] (08/07/2026): El estrés físico de red y el proceso DOE/FERC permanecen en observación, sin obligación específica a CPDs verificada.
- [[231_Eventos_Cerrados/Evento_E0_2026_06_07_GNSS_Spoofing_Maritimo]]: memoria del observatorio GNSS; vigilancia absorbida por V02.
- [[20 Académico/23 MOC/231 Eventos/archivo/Evento_E0_2026_07_05_OPEC_Meeting]] (05/07/2026): Ajuste controlado de oferta y extensión de compensaciones de producción por el cártel OPEP+.
- [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb]] (15/06/2026): Riesgo marítimo reescalado, sin benchmark oficial de primas ni trigger cuantitativo completo.

## 8. FUENTES ESTRUCTURALES DE SEGUIMIENTO
- Baltic Exchange / Baltic Clean Tanker Index & Baltic Dirty Tanker Index / Seguimiento diario de fletes y logística energética.
- Lloyd's Joint War Committee (JWC) / List of Listed Areas / Control de primas adicionales de guerra en navegación comercial.
- EIA (Energy Information Administration) / Energy flows through strategic chokepoints / Seguimiento de flujos y cuotas de crudo.
- [DOE — Orden 202-26-35 para PJM, 14-jul-2026](https://www.energy.gov/ceser/federal-power-act-section-202c-pjm-interconnection-llc-pjm-order-no-202-26-35).
- [DOE — Orden 202-26-24 para PJM/Eddystone, vigente hasta el 22-ago-2026](https://www.energy.gov/ceser/federal-power-act-section-202c-pjm-interconnection-llc-pjm-order-no-202-26-24).
- [FERC — órdenes sobre integración de grandes cargas, 18-jun-2026](https://www.ferc.gov/news-events/news/ferc-launches-aggressive-targeted-action-speed-large-load-integration).
- [EIA — respuesta de los mercados petroleros a las disrupciones del segundo trimestre](https://www.eia.gov/Todayinenergy/detail.php?id=67865).
- [EIA — Short-Term Energy Outlook de julio de 2026](https://www.eia.gov/outlooks/steo/report/global_oil.php/).
- [OMI — incidentes confirmados en Oriente Medio, actualización del 21-jul-2026](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx).
- [OMI — nuevos ataques en el mar Rojo, 23-jul-2026](https://www.imo.org/en/mediacentre/pressbriefings/pages/statement-on-recent-attacks-in-the-red-sea.aspx).
- [DOE — relación de órdenes 202(c) de 2026 y Orden 202-26-37](https://www.energy.gov/ceser/2026-doe-202c-orders).
- [DOE — Orden 202-26-39 para MISO/J.H. Campbell, vigente hasta el 14-nov-2026](https://www.energy.gov/ceser/2026-doe-202c-orders).
- [DOE — extensión de Wagner mediante Orden 202-26-25A, 19-ago-2026](https://www.energy.gov/articles/energy-secretary-acts-protect-mid-atlantic-grid).
- [FERC — expediente PJM EL26-67, suspensión de 90 días, 14-ago-2026](https://elibrary.ferc.gov/eLibrary/filelist?accession_number=20260814-3059).
- [OMI — incidentes confirmados en Oriente Medio, actualización del 21-ago-2026](https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx).
- [Lloyd's Market Association — Listed Areas; JWLA-034 vigente](https://lmalloyds.com/specialist-areas/underwriting/listed-areas/).
- [DOE — Orden 202-26-40 para PJM/Eddystone, vigente hasta el 20-nov-2026](https://www.energy.gov/documents/doe-order-no-202-26-40).
- [OMI — declaración sobre la crisis de Ormuz, 28-ago-2026](https://www.imo.org/en/mediacentre/pressbriefings/pages/statement-on-the-ongoing-crisis-in-the-strait-of-hormuz.aspx).

## Rectificación y reconciliación — 06/09/2026 (TASK_090)

Revisión de consistencia con eventos y radar: se conserva el estado operativo y la fecha del contraste factual anterior. Las futuras ventanas se consultan en [[Radar_Eventos_2026_10_r1]]; no se añade carga por calendario ni se certifican de nuevo todas las fuentes estructurales.

## Revisión W37 — 12/09/2026 (TASK_099)

Presión crítica y tendencia al alza, sin cambio de dominancia. Lloyd’s continúa E1 · P4 · ↑ y Grid E0 · P4 · →. TESIS_04 permanece en soporte moderado-alto y TESIS_06 en alto: aumentan la recurrencia física y la demanda de infraestructura, pero no se completan sus nexos de coste, flujo o causalidad.

## Revisión W38 — TASK_116

La Orden DOE 202-26-45 documenta tensión general de red y la OMI eleva a 80 los ataques verificados en Ormuz y sus proximidades, con al menos 22 fallecidos. JWLA-035 sustituye 034 y modifica el mar Negro. Se mantiene ↑; ni la circular fija primas ni una orden general activa el trigger CPD. La dominancia activa y los contadores del vector son estado estructural heredado, no tres activaciones nuevas.

[[ACTUALIZACION_SEMANAL_231_2026_09_20]] documenta fuentes, imputación primaria y límites. No se suman transmisiones secundarias a la carga.

<details>
<summary>Estado anterior sustituido — memoria de calibración W37</summary>

### Estado operativo anterior
- **Presión actual:** 🔴 Crítica
- **Tendencia:** ↑ Acelerando
- **Triggers completos:** 1 (Trigger 05 - Emergencia física de red eléctrica)
- **Triggers parciales:** 2 (Trigger 01 - Primas de seguro de guerra y Trigger 02 - Tránsito de chokepoints navales)
- **Condición de dominancia:** Activa
- **Restricción dominante actual:** Adecuación de generación y transmisión eléctrica para atender grandes cargas, combinada con una recaída de la inseguridad física en Ormuz, Golfo de Adén y mar Rojo.
- **Razón del semáforo:** Las órdenes federales DOE vigentes mantienen generación de respaldo en PJM y MISO; la 202-26-41 añade un episodio temporal de fiabilidad entre el 01 y el 08-sep, sin demostrar causalidad exclusiva de centros de datos. En el plano marítimo, JWLA-034 sigue vigente y la OMI eleva el balance a 75 incidentes y 22 fallecidos. La recurrencia física no demuestra por sí sola prima cuantificada, retirada de cobertura, desvío atribuible o cierre material de Ormuz.


### Contexto estructural anterior
El centro de gravedad de la presión energética se reparte entre la capacidad de red eléctrica y la cronificación de la fricción marítima. La Orden DOE 202-26-39 obliga a MISO a mantener disponible J.H. Campbell hasta el 14-nov, la 202-26-25A mantiene Wagner hasta el 17-nov y la 202-26-40 mantiene disponibles las unidades 3 y 4 de Eddystone en PJM hasta el 20-nov. La unidad Stanton en Florida superó su plazo el 01-sep sin desestabilizar la red regional. El 14-ago, FERC concedió 90 días de suspensión a los seis expedientes EL26-67 a EL26-72: la consulta sobre tarifas e interconexión de centros de datos sigue abierta sin resoluciones mandatorias de desconexión. Las órdenes federales vigentes mantienen el Trigger 05 completo y la dominancia activa al forzar despacho fuera de mercado.

En hidrocarburos y logística marítima, la circular JWLA-034 del Joint War Committee de Lloyd's continúa rigiendo las coberturas de guerra, obligando a negociaciones individuales de primas adicionales. La OMI constata la continuidad de más de 70 incidentes y 19 marinos fallecidos en el corredor Ormuz/Bab el-Mandeb, consolidando el desvío permanente del tráfico comercial por el Cabo de Buena Esperanza. La situación mantiene activos los Triggers parciales 01 y 02, sin que se hayan documentado daños estructurales en terminales (>1M bpd) o un bloqueo físico del estrecho de Ormuz que active los Triggers 03 o 04.


</details>



<details>
<summary>Adenda inicial sustituida; calibración final y carga vigentes en §0</summary>

## Adenda inicial de inventario — 27/09/2026, sustituida por cierre W39 en §0

Alta E0 autorizada [[Evento_E0_2026_09_26_Gas_Europeo_Invierno]], con calibración pendiente. ND no es cero: la carga de este vector sigue siendo parcial. Evidencia y condiciones de revisión en la ficha; sin nuevo trigger estructural ni cambio automático de semáforo/tesis por añadirla. Corte de nueva evidencia 26-sep 20:48; el histórico conserva sus fechas.

</details>

<details>
<summary>Estado operativo W38 sustituido; conservado como antecedente</summary>

## 0. ESTADO OPERATIVO
- **Presión actual:** 🔴 Crítica
- **Tendencia:** ↑ Acelerando
- **Triggers completos:** 1 (Trigger 05 - Emergencia física de red eléctrica)
- **Triggers parciales:** 2 (Trigger 01 - Primas de seguro de guerra y Trigger 02 - Tránsito de chokepoints navales)
- **Condición de dominancia:** Activa
- **Restricción dominante actual:** Adecuación de generación y transmisión eléctrica para atender grandes cargas, combinada con una recaída de la inseguridad física en Ormuz, Golfo de Adén y mar Rojo.
- **Razón del semáforo:** La Orden DOE 202-26-45 documenta tensión general de red y la OMI eleva a 80 los ataques verificados en Ormuz y sus proximidades, con al menos 22 fallecidos. JWLA-035 sustituye 034 y modifica el mar Negro. Se mantiene ↑; ni la circular fija primas ni una orden general activa el trigger CPD. La dominancia activa y los contadores del vector son estado estructural heredado, no tres activaciones nuevas.


- **Corte de esta revisión:** 2026-09-19 05:29 Europe/Madrid; precierre W38. Detalle y lagunas: [[ACTUALIZACION_SEMANAL_231_2026_09_20]].
- **Contadores estructurales:** se conserva la calibración anterior; no equivalen a verificación nueva de todas las series históricas.

</details>

</details>

</details>

</details>

</details>

</details>

</details>

</details>


</details>


</details>


</details>
