---
presion: "🟠 ELEVADA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-12-13T11:48:41+01:00"
ultima_revision: "2026-12-13"
triggers_activos: 0
triggers_parciales: 0
alcance_contadores: "Contadores históricos de condiciones. Contraste W50 en la revisión y las fichas enlazadas."
revision_inventario: "2026-12-13"
decision_inventario: "W50: decisiones A y B aprobadas y aplicadas localmente. TASK_517."
cierre_operativo: "2026-12-13T13:56:09+01:00"
carga_primaria: 49.38
estado_revision_W46: A_B_aplicadas_revision_local
aplicacion_pesos: "2026-11-28T20:37:29+01:00"
carga_primaria_subtotal_conocido: 49.38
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
eventos_activos: 4
---

# V01 — Liquidez y financiación

## Revisión W50 · 13-dic-2026

**🟠 Elevada ↑ · carga primaria 49,38 (W49 48,10).**

La Fed elevó el rango 25 pb, a 4,00–4,25 %. El SEP recoge proyecciones. Los flujos japoneses siguen debajo de la prueba de persistencia institucional y diferencial cubierto de J-A. C22 registra fricción de financiación por proyecto con vías de crédito aún abiertas para emisores concretos. Seguir garantías y caja desembolsada. C35 conserva Cortes e investidura y el aplazamiento europeo como señal, con fecha concreta pendiente. C58 conserva por separado elegibilidad DLT, euro digital y uso efectivo de colateral. [Fed](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm) · [MOF](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/)

| Ficha | Vector | Estado | P | Peso | Tendencia | Factor | Carga |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre\|Japón / liquidez]] | V01 | E0 | 3 | 4,30 | → | 1,00 | 12,90 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea\|Deuda francesa]] | V01 | E0 | 3 | 4,20 | → | 1,00 | 12,60 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal\|C35 · Gobernabilidad fiscal española]] | V01 | E0 | 2 | 3,30 | → | 1,00 | 6,60 |
| [[Evento_E1_2026_11_05_Ajuste_Valoraciones_IA_y_Transmision_Financiera\|C22 · Financiación de IA]] | V01 | E1 | 3 | 4,80 | ↑ | 1,20 | 17,28 |

[[ACTUALIZACION_SEMANAL_231_2026_12_13]] · [[Radar_Eventos_2026_11]]

### Historial anterior al corte W50


> Precierre W48 · fecha nominal 29-nov-2026 · corte factual 2026-11-28T18:47:15+01:00 · cierre técnico local 2026-11-28T22:36:13+01:00 · TASK_433_ACTUALIZACION_231_W48.

**Carga primaria 48,10**. W47: 47,50. Variación: +0,60.

Clasificación estructural de referencia W47: 🟠 ELEVADA · ↑ Acelerando. Las tendencias de cada evento se calibran en su ficha.

| Evento | Carga |
| --- | ---: |
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre\|Japón / liquidez]] | 13,80 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea\|Deuda francesa]] | 12,90 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal\|España / gobernabilidad fiscal]] | 7,00 |
| [[Evento_E1_2026_11_05_Ajuste_Valoraciones_IA_y_Transmision_Financiera\|Valoraciones IA / transmisión financiera]] | 14,40 |

## Condiciones propias W48

| ID | Condición canónica | Estado W48 | Cláusulas, alcance y fuentes |
| --- | --- | --- | --- |
| V01-01 | Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos. | NO ACTIVADO EN COBERTURA | Proxy SOFR−IORB explícito; otros spreads sin auditar (PARCIAL)<br>Diferencial superior a quince puntos básicos en lo recuperado (NO CUMPLE EN COBERTURA)<br>Cinco días hábiles consecutivos para todo el universo (NO VERIFICABLE)<br>Los cuatro diferenciales observados son inferiores. El resultado se limita al proxy y fechas; no afirma normalidad interbancaria general.<br>[F2:S06](https://alfred.stlouisfed.org/series?seid=SOFR) · [F2:S07](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a1.htm) |
| V01-02 | Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles. | NO VERIFICABLE | Universo de facilidades repo de emergencia (NO VERIFICABLE)<br>Uso superior a 50.000 millones USD (NO VERIFICABLE)<br>Más de cinco días hábiles sostenidos (NO VERIFICABLE)<br>Serie diaria completa del periodo (NO VERIFICABLE)<br>H.4.1 semanal y cuatro días retrospectivos no reconstruyen la secuencia requerida de más de cinco días.<br>[F2:S05](https://www.federalreserve.gov/releases/h41/20261127/) · [R06](https://alfred.stlouisfed.org/release?rd=2026-09-25&rid=379) · [R07](https://alfred.stlouisfed.org/release?rd=2026-09-28&rid=379) · [R08](https://alfred.stlouisfed.org/release?rd=2026-09-29&rid=379) · [R09](https://alfred.stlouisfed.org/release?rd=2026-09-30&rid=379) |
| V01-03 | Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas. | NO VERIFICABLE EN W48; ANTECEDENTE NO ACTIVA | Dos subastas elegibles UST 10Y/30Y en el antecedente (PARCIAL)<br>Nueva reapertura íntegra de resultados oficiales (NO VERIFICABLE)<br>Dos emisiones sucesivas con cobertura inferior a 2,3 (NO VERIFICABLE)<br>El antecedente W47 registra coberturas 2,46 y 2,36, ambas por encima de 2,3. En W48 quedó incompleta la recuperación de la serie; la laguna es de evidencia. No se presentan como comprobación primaria nueva ni se incluyen 3Y/20Y para completar la pareja.<br>[X02](https://www.treasurydirect.gov/instit/annceresult/press/preanre/2026/R_20261110_1.pdf) · [X03](https://www.treasurydirect.gov/instit/annceresult/press/preanre/2026/R_20261112_4.pdf) · H47:S57 · H47:S58 |
| V01-04 | Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación. | NO ACTIVADO EN COBERTURA | UST 10Y y TEC10 francés identificados (OBSERVADO)<br>UST 10Y superior al 5% en las últimas cuatro observaciones (NO CUMPLE EN COBERTURA)<br>TEC10 francés superior al 5% esta semana (NO CUMPLE EN COBERTURA)<br>Todo soberano o activación histórica fuera de la cobertura (NO VERIFICABLE)<br>UST 20/23/24/25 nov: 4,92/4,92/4,91/4,85%. Se interrumpe la secuencia actual sobre 5%; no se extrapola a todo país o episodio previo de más de diez sesiones.<br>[R11](https://fred.stlouisfed.org/series/DGS10) · [R20](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-11-27) |

## Observatorio W48

C58 incorpora la ampliación de elegibilidad anunciada por el BCE, con aplicación prevista en junio de 2027. Usos, costes y colateral movilizado siguen pendientes. [BCE](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr261123~76b6f57b74.en.html).

| Seguimiento | Prueba pendiente | Destino aplicado |
| --- | --- | --- |
| C35 · Gobernabilidad y ejecución fiscal española | Resultado y acuerdos hacia presupuesto y financiación. Falta prueba posterior al corte | Conservar ficha conjunta a 3,50. Opción de redefinir más adelante si aparece mecanismo fiscal autónomo |
| C58 · Tokenización y colateral | Elegibilidad a uso, coste y colateral movilizado. Faltan operaciones, datos y requisitos finales | Observatorio V01. Evaluación T05 en fase 6 y horizonte del radar respetado |
| C5/C26 · Pensiones y movilidad | Prestaciones, cotizaciones, renta y movilidad. Contrastar periodos y hogares comparables | Observatorio existente. Aplazar alta sobre déficit o renta inferidos |
| C7/C29/C39/C56 · Capital, garantías y crédito | Caja, garantías y financiación por contraparte. Confirmar ejecución y origen de fondos | Integrar señales de IA en C22. Mantener crédito privado general en observatorio |
| C8/C9/C31/C49 · Liquidez y gobernanza monetaria | Tipo, colateral y balance. Exigir resolución y efecto medible | Observatorio y radar cuando exista fecha. Continuidad de C9 dentro del canal de financiación de Japón |
| C11/C15/C16/C19 · Riesgos autónomos aplazados | Pérdida crediticia, interrupción o acto soberano según el caso | Aplazar. Recuperables con prueba propia. Evitar duplicar Ormuz |
| C28/C30 · Alta automática por publicación o conferencia | Requiere transmisión demostrable o condición concreta | Descartar el automatismo. Seguir fuentes útiles dentro de su ficha o radar |

## Seguimiento de financiación francesa

La subasta opcional de diciembre no se celebrará. El diferencial soberano homogéneo y la financiación bancaria son las pruebas próximas, junto con ejecución fiscal y la siguiente colocación confirmada. [AFT, aviso del 27-nov](https://www.aft.gouv.fr/fr/publications/communiques-presse/27112026-mise-jour-calendrier-dadjudication).

---

## Historial hasta W47

> Las notas siguientes corresponden a cortes anteriores. Los parámetros vigentes están en el bloque W48.

# V01 — Liquidez y financiación

> Precierre W47 · nominal 22-nov-2026 · corte factual 2026-11-21 18:11:49 Europe/Madrid. Aplicación local 2026-11-22T00:33:37+01:00; TASK390. A y selección de inventario aprobadas por Luis: «Perfecto. Adelante con todo». C23: alta y calibración aprobadas por Luis22nov («Si»); P3/peso4,30/→factor1, carga12,90. Aplicación final 2026-11-22T00:41:56+01:00. No incorpora hechos posteriores al corte. Publicación autorizada por Luis22nov («Perfecto. Publica»); recepción remota verificada por separado.

**🟠 ELEVADA · ↑ Acelerando · carga47,50.**

Repo contenido en muestra, reservas promedio recuperadas y subastas UST con cobertura2,46/2,36 limitan inferir crisis inmediata. Duración, deuda francesa y financiación de infraestructura siguen conectadas; una semana MOF/TIC no completa J-A.

Mantener semáforo elevada/↑ estructural por canal soberano/colateral y obligaciones financieras, sin derivarlo del subtotal ni afirmar nueva aceleración semanal. Comparar emisiones, diferenciales cubiertos y caja/garantía ejecutada.

## Imputación primaria

| Evento | Carga |
|---|---|
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]] | 13,80 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]] | 12,90 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]] | 6,40 |
| [[Evento_E1_2026_11_05_Ajuste_Valoraciones_IA_y_Transmision_Financiera]] | 14,40 |

Transmisiones secundarias no se suman de nuevo.

## Auditoría de condiciones propias

| ID | Condición canónica íntegra | Evaluación W47 | Evidencia / requisito pendiente |
|---|---|---|---|
| V01-01 | Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos. | **NO ACTIVADO EN COBERTURA**. El proxy SOFR−IORB recuperado permanece bajo umbral; otros spreads no auditados. | S01,S02 |
| V01-02 | Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles. | **NO VERIFICABLE**. Repo semanal muy bajo no sustituye la serie diaria completa de facilidades de emergencia >5 días. | S04 |
| V01-03 | Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas. | **NO ACTIVADO EN MUESTRA**. Las dos subastas UST elegibles recuperadas no bajan de 2,3; 3Y no es elegible. No certifica todo soberano/emisión. | S57,S58,S59 |
| V01-04 | Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación. | **PARCIAL**. UST10Y supera 5% en las cinco sesiones visibles; Francia no. Falta demostrar >10 sesiones consecutivas. | S07,S60 |

## Observatorio y pequeñas señales W47

Variables, fuentes y condiciones de paso en [[Radar_Eventos_2026_11#Observatorios estructurales]]. Repo contenido en muestra, reservas promedio recuperadas y subastas UST con cobertura2,46/2,36 limitan inferir crisis inmediata. Duración, deuda francesa y financiación de infraestructura siguen conectadas; una semana MOF/TIC no completa J-A.

## Fuentes

[S01](https://fred.stlouisfed.org/series/SOFR), [S02](https://fred.stlouisfed.org/series/IORB), [S04](https://www.federalreserve.gov/releases/h41/Current/), [S05](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/week.pdf), [S06](https://home.treasury.gov/news/press-releases/sb0693), [S07](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-11-20), [S08](https://www.aft.gouv.fr/fr/publications/communiques-presse/19-novembre-2026-emission-oat), [S09](https://fred.stlouisfed.org/series/NASDAQCOM), [S10](https://www.ecb.europa.eu/press/financial-stability-publications/fsr/html/ecb.fsr202611~e03b919d36.es.html), [S11](https://www.federalreserve.gov/newsevents/speech/barr20261116a.htm), [S14](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000088/q3fy27cfocommentary.htm), [S16](https://www.anthropic.com/news/ipo-close), [S55](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr260921~e754847a7b.en.html), [S56](https://finance.ec.europa.eu/news/eu-seeks-nominations-stakeholder-group-tokenisation-standards-finance-2026-11-09_en), [S57](https://www.treasurydirect.gov/instit/annceresult/press/preanre/2026/R_20261110_1.pdf), [S58](https://www.treasurydirect.gov/instit/annceresult/press/preanre/2026/R_20261112_4.pdf), [S60](https://fred.stlouisfed.org/series/DGS10). Periodos/fechas/alcance en [[ACTUALIZACION_SEMANAL_231_2026_11_22]].

---

<details>
<summary>Estado W46 y memoria anterior conservados — histórico; prevalece el bloque W47 superior</summary>

# VECTOR 01 Arquitectura monetaria global

> Precierre W46 · nominal15nov2026 · corte factual 2026-11-14 21:49:38 Europe/Madrid. Decisiones A R2/B aprobadas por Luis14nov, TASK325; revisión aplicada localmente. Ejecución 2026-11-14T23:49:26+01:00. El corte no observa hechos del domingo15. Publicación autorizada por Luis15nov; recepción remota se verifica por separado.

**🟠 Elevada · ↑ · carga47,20.** Semáforo y tendencia estructural conservados tras contraste, sin deducirlos de la suma.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]] | 13,80 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]] | 12,00 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]] | 7,00 |
| [[Evento_E1_2026_11_05_Ajuste_Valoraciones_IA_y_Transmision_Financiera]] | 14,40 |

## Evidencia, contraevidencia y límites W46

[S01](https://fred.stlouisfed.org/series/SOFR)–[S10](https://fred.stlouisfed.org/series/DGS10) contrastan financiación: repo contenido y reservas promedio recuperándose, con TGA menor; flujosJapón por frecuencia/inversor mixtos. TEC10Francia+12,9pb hasta13nov y UST10Y+24pb hasta12nov; no sumar medias semanales con posiciones instantáneas. JapónP3 aprobado no normalización total.

S11rebote Nasdaq parcial limita caída continua. [F01](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-Third-Quarter-2026-Results/default.aspx)/[S12](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000465/crwv-20260930.htm)/[S14](https://www.sec.gov/Archives/edgar/data/2130357/000162828026072484/anthropicpbc-sx1ax2.htm) aportan caja, garantías y compromisos por emisor, sin crisis de crédito generalizada. C56 se integra C22; C58ETSG/[S32](https://finance.ec.europa.eu/news/eu-seeks-nominations-stakeholder-group-tokenisation-standards-finance-2026-11-09_en) institucional, sin liquidación recurrente o demanda neta demostradas.

## Auditoría de condiciones propias

Distintas de las condiciones de evento. Cada fila conserva umbral, periodo, población y causalidad; no verificable no significa inexistente. Los contadores describen esta auditoría y su cobertura.

| ID | Condición íntegra | Resultado W46 |
|---|---|---|
| V01-01 | Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos. | **No activado en serie recuperada.** [S01](https://fred.stlouisfed.org/series/SOFR)–[S03](https://fred.stlouisfed.org/series/IORB):SOFR−IORB−1/−2/−1/0pb en06/09/10/12nov, no>15pb5d. No generalizar mediana aGCp99 u otros spreads. |
| V01-02 | Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles. | **No verificable.** Sin serie completa SRF que permita comprobar>50BUSD y>5d hábiles. No confundir con J-D>20B/>2d en septiembre. |
| V01-03 | Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas. | **No verificable completo.** Tres resultadosTreasury09/10/12nov no recuperados; anuncioS40no adjudicación. Una cobertura francesa2,27 del05nov no completa dos emisiones sucesivas<2,3. |
| V01-04 | Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación. | **Parcial; duración no completada.** [S09](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-11-13):Francia09–13nov<5%; [S10](https://fred.stlouisfed.org/series/DGS10):UST10Y5,10%12nov, comparador06nov4,86%. No completa>10sesiones>5%; no afirmar regla global de todos los soberanos. |

### Definiciones canónicas conservadas

- **Trigger 01 (Presión de Colateral):** Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos.
- **Trigger 02 (Uso de SRF):** Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles.
- **Trigger 03 (Demanda de Subastas):** Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas.
- **Trigger 04 (Rendimiento Crítico):** Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación.

## Observatorio estructural — W46

Registro de pequeñas señales y sensores por mecanismo; no son altas automáticas ni vigilancia continua. BaseW45 conserva el corte y los identificadores de fuentes de aquel informe.

| ID | Seguimiento | Señal / fuente y alcance | Sensor | Tratamiento aprobado |
|---|---|---|---|---|
| C7 | Crédito privado /V01 | [S12](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000465/crwv-20260930.htm)/[S14](https://www.sec.gov/Archives/edgar/data/2130357/000162828026072484/anthropicpbc-sx1ax2.htm) concretan financiaciónIA, sin expediente nuevo de fondo privado | Fondo/reembolsos/mora/activo/pérdida | Observatorio; no nueva ficha genérica |
| C8 | Stablecoins/depósitos /V01 | BaseW45: Heredado;sin ruptura nueva identificada; sin nueva revalidación integral de este asunto | Reserva,redención,depósito por periodo | Observatorio |
| C9 | Treasury/repo /V01 | [S01](https://fred.stlouisfed.org/series/SOFR)–[S10](https://fred.stlouisfed.org/series/DGS10): repo/flujos/reservas; resultados primariosTreasury09/10/12no recuperados | Series diarias/resultado de adjudicación/conjunciónJapón | Integrar Japón/V01; resolver hitos vencidos como no verificables con esta cobertura |
| C10 | Francia /V01 | S09TEC10+12,9pb hasta13nov; HCFP/AFT antecedentes W45 | Curva/spread/cobertura/ejecución | MantenerE0/P3/4,00/→ |
| C11 | InmobiliarioChina /V01 | BaseW45: Heredado;sin expediente nuevo delimitado; sin nueva revalidación integral de este asunto | Filing,vencimiento,pérdida | Aplazar ficha |
| C22 | AjusteIA/financiación /V01 | S11reboteparcialNasdaq; [F01](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-Third-Quarter-2026-Results/default.aspx)/S12CoreWeave; S14Anthropic | Precio/spread/emisión/garantía/cobro/pago/cancelación por contraparte | MantenerE1/P3/4,80/→; integrarC29/C39/C56; no alta nuevaC22 |
| C28 | CadaCPI/NFP /V01 | F05CPI10nov/S16PPI13nov, datos publicados | Sorpresa/transmisión/condición de ficha | Descartar alta automática; integrar series y radar según contrato |
| C29 | IPO/rondaIALab /V01 | [S14](https://www.sec.gov/Archives/edgar/data/2130357/000162828026072484/anthropicpbc-sx1ax2.htm)/S15AnthropicS-1/A-2 yFWP10nov; oferta propuesta/colocación condicionada | Filing/precio/cierre/uso de fondos/contratos financiados | IntegrarC22; sin fichaIPOduplicada ni fecha inventada |
| C31 | Cada reuniónBC /V01 | BaseW45: R10/S07decisiones publicadas; sin nueva revalidación integral de este asunto | Acto/implementación/transmisión | Integrar;descartar automatismo de ficha |
| C35 | España/fiscal /V01 | S39calendario legal13–27nov/29nov/23dic | Acto/acuerdo/ley/financiación/ejecución | MantenerE0/P2/3,50/→; sin reabrirUrda |
| C39 | Hedgefundleverage /V01 | S11repricing/rebote yS12garantías pactadas; sin venta forzosa concreta acreditada | Fondo/garantía/financiación/venta/contraparte | ObservatorioV01; enlaceC22/C56, sin otra carga |
| C40 | Ciberdependencia financiera /V01 | BaseW45: Heredado;sin incidente nuevo documentado; sin nueva revalidación integral de este asunto | Parte operador/transacciones | Observatorio;sin autoría supuesta |
| C49 | SucesiónBCE /V01 | BaseW45: Anuncio heredado,sin recontraste nuevo; sin nueva revalidación integral de este asunto | Nombramiento/mandato/decisión | Observatorio;salidafebfuera60d |
| C56 | Garantías eléctricas/financiación /V01→V02 | [S12](https://www.sec.gov/Archives/edgar/data/1769628/000176962826000465/crwv-20260930.htm): fianzas/colateral y obligaciones eléctricas a4años | Contraparte/garantía exigida/ejecutada/caja/causa | IntegrarC22; Gridsolo mecanismo físico; alta propia aplazada |
| C58 | ETSG/tokenización /V01 | S32convocatoria09nov/plazo27nov | Operación/activo/elegibilidad/volumen/coste/origen fondos | ObservatorioV01+radar27nov; alta propia aplazada |

Base heredada y decisiones previas: [[ACTUALIZACION_SEMANAL_231_2026_11_08]].

[[ACTUALIZACION_SEMANAL_231_2026_11_15]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_11]].

<details>
<summary>Estado previo conservado íntegro — cortes y calibraciones históricos; prevalece W46 superior</summary>

---
presion: "🟠 ELEVADA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-11-07 20:22:35 Europe/Madrid"
ultima_revision: 2026-11-14
triggers_activos: 0
triggers_parciales: 0
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W45"
revision_inventario: "2026-11-08"
decision_inventario: "Luis — A07-nov/B08-nov TASK307; cierreC2/altaC22"
cierre_operativo: "2026-11-08T21:16:13+01:00"
carga_primaria: 51.80
estado_revision_W46: A_aplicada_B_pendiente
aplicacion_pesos: "2026-11-14T23:13:22+01:00"
---

# VECTOR 01 Arquitectura monetaria global

**Aplicación parcial local — A W46 aprobada y aplicada.** Pesos decididos por Luis el14nov; B, presión/tendencia, tesis y renovación del radar pendientes. Corte de investigación14nov21:49:38 Madrid; clase/P/factores y evidencia canónica anterior conservan corte07nov20:22:35. No es cierre ni publicación W46.

## Carga local tras A

**🟠 Elevada · ↑ · carga51,80.** Semáforo, tendencia y contadores conservan W45, sin nueva revalidación ni derivación desde la carga.

| Evento primario | Carga local |
|---|---:|
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]] | 18,40 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]] | 12,00 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]] | 7,00 |
| [[Evento_E1_2026_11_05_Ajuste_Valoraciones_IA_y_Transmision_Financiera]] | 14,40 |

### Definiciones canónicas conservadas

- **Trigger 01 (Presión de Colateral):** Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos.
- **Trigger 02 (Uso de SRF):** Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles.
- **Trigger 03 (Demanda de Subastas):** Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas.
- **Trigger 04 (Rendimiento Crítico):** Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación.

La evidencia, auditoría y observatorios W45 se preservan íntegros abajo. Su revisión W46 es posterior; no se dan por resueltos hitos vencidos por esta recalibración.

[[ACTUALIZACION_SEMANAL_231_2026_11_15|Revisión W46 en curso]] · [[ACTUALIZACION_SEMANAL_231_2026_11_08|Último informe completo/publicado W45]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_11|Radar W45 pendiente de renovación]].

<details>
<summary>Estado anterior a la aplicación A W46 — conservado íntegro; no es la calibración local vigente</summary>

---
presion: "🟠 ELEVADA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-11-07 20:22:35 Europe/Madrid"
ultima_revision: 2026-11-08
triggers_activos: 0
triggers_parciales: 0
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W45"
revision_inventario: "2026-11-08"
decision_inventario: "Luis — A07-nov/B08-nov TASK307; cierreC2/altaC22"
cierre_operativo: "2026-11-08T21:16:13+01:00"
carga_primaria: 51.2
---

# VECTOR 01 Arquitectura monetaria global

> Precierre W45 · nominal 08-nov-2026 · corte factual 2026-11-07 20:22:35 Europe/Madrid. A aprobada por Luis el07-nov y B recomendada el08-nov, TASK_307_ACTUALIZACION_231_W45. Publicación W45 autorizada por Luis el08-nov-2026. La fecha de aplicación no renueva los hechos ni observa el domingo08-nov.

## Estado operativo W45

**🟠 Elevada · ↑ · carga primaria 51,20.** Semáforo y tendencia estructural conservados; no se derivan de la suma ni de un hito futuro.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]] | 18,40 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]] | 12,00 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]] | 7,00 |
| [[Evento_E1_2026_11_05_Ajuste_Valoraciones_IA_y_Transmision_Financiera]] | 13,80 |

## Evidencia y límites

[S01](https://home.treasury.gov/news/press-releases/sb0675)–[S02](https://home.treasury.gov/news/press-releases/sb0678): necesidades/planes del Tesoro y próximas subastas, no absorción ya observada. [S03](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/week.pdf) registra compras semanales japonesas y [S05](https://fred.stlouisfed.org/series/SOFR)–[S09](https://fred.stlouisfed.org/series/WTREGEN) diferenciales/reservas/TGA con periodos propios; alivian una lectura uniforme de retirada. Francia combina −17,1pb TEC10 y colocación de deuda ([S10](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-11-06)–[S11](https://www.aft.gouv.fr/fr/dernieres-adjudications)) con riesgo fiscal HCFP ([R08](https://www.hcfp.fr/node/302)–[R09](https://www.hcfp.fr/sites/default/files/2026-11/Avis%20HCFP-2026-6%20-%20PLFG%202026.pdf)). C22 incorpora repricing05nov y vulnerabilidad de financiación por empresa ([R01](https://fred.stlouisfed.org/series/NASDAQCOM)–[R07](https://ir.aboutamazon.com/news-release/news-release-details/2026/Amazon-com-Announces-Third-Quarter-Results/default.aspx)/S12); rebote06nov y Microsoft delimitan la intensidad. No se demuestra crédito bloqueado generalizado ni dominancia monetaria fiscal. La carga sube por alta calibrada, sin nueva activación automática del vector.

## Auditoría de condiciones propias

Contadores previos heredados, sin nueva certificación universal. Condiciones propias separadas de las fichas.

| ID / condición | Resultado W45 |
|---|---|
| V01-01 spreadinterbancario>15pb5d | No verificablebenchmark completo;SOFR−IORB es una referencia distinta. |
| V01-02 repoemergencia>50BUSD>5d | No verificable serie/agregado;reservas promedio no usoSRF. |
| V01-03 cobertura10/30Y<2,3dos emisiones | [S11](https://www.aft.gouv.fr/fr/dernieres-adjudications) da2,27enunaOAT y2,62enlarga; no completa dos emisiones requeridas. Cobertura global de subastas no auditada. |
| V01-04 soberano10Y>5%>10sesiones | Francia02–06nov<5% no cumple secuencia actual; no extrapolar a todos los soberanos. |

### Definiciones canónicas conservadas

- **Trigger 01 (Presión de Colateral):** Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos.
- **Trigger 02 (Uso de SRF):** Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles.
- **Trigger 03 (Demanda de Subastas):** Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas.
- **Trigger 04 (Rendimiento Crítico):** Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación.

## Observatorio estructural — actualización W45

**C22 activo / C29 y C39 integrados:** [[Evento_E1_2026_11_05_Ajuste_Valoraciones_IA_y_Transmision_Financiera]] es referencia canónica. Emisor/periodo, caja/PPE/deuda, compromisos exigibles/condicionados, emisiones/garantías y operaciones canceladas; comparadores de valoración/retorno y persistencia. Hipótesis electoral de Luis atribuida; no se toma intención como hecho. C7 crédito privado, C8 stablecoins y C9/Treasury conservan seguimiento diferenciado; sin evento genérico adicional.

### Sensores de continuidad y antecedentes W44

Los siguientes sensores se conservan con sus fuentes y cortes anteriores. No son nuevas observaciones W45; las cifras dinámicas deben leerse con el periodo indicado. La actualización factual W45 está arriba.

**C7/C8/C9/C39/C40; C22 trasladado a ficha activa arriba:** fuente regulatoria/emisor/operador concreta; reembolsos pedidos/atendidos y pérdidas porperiodo; depósitos/redenciones/reservas poractivo; repo/SRF/USD porfecha ybenchmark; caja/deuda/PPE/obligaciones deoperadores con trimestre fiscal yguía previa/nueva compatibles. [S15](https://www.microsoft.com/en-us/Investor/earnings/FY-2027-Q1/press-release-webcast)/S16/R06 son emisores distintos, no agregadoCAPEX homogéneo. No sumar gasto con ysinarrendamientos o guías/calendarios distintos.

**C49 sucesiónBCE:** [S29](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr261029~abbb6dc64b.en.html)anuncia salida07-feb2027, fuera de60d; observar nombramiento/mandato y decisiones, sin calendario inventado del sucesor. Brasil/V06 tiene enlace financiero secundario: distinguir deudaFMI/autoridades, curva/moneda/periodo, stock de capital/flujo/pérdida [[L01](https://www.bcb.gov.br/content/publications/directinvestmentreport/2024/DIR_2025.pdf)–[L02](https://www.elibrary.imf.org/view/journals/002/2026/191/article-A001-en.xml)]. PensionesV05 transmite aEspaña solo si presupuesto/ejecución lo acredita.

**T05:** elegibilidad jurídica → operaciones efectivamente liquidadas → volumen recurrente, coste/plazo y origen de fondos. [R13](https://www.ipsos.com/en-us/only-one-five-americans-say-us-financial-system-secure)encuesta de uso/interés no liquidez ni colateralnuevo. Una ruptura identificable genera propuesta aLuis; no alta automática.

Indicadores con periodo/unidad yfuente primaria; ausencia de datos no equivale a ausencia de riesgo. Revisión semanal, sin vigilancia continua.

Revisión semanal o evidencia primaria autorizada; no vigilancia continua ni alta automática.

## Próxima comprobación C22 — repaso08nov

CoreWeave10nov [Q01](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Announces-Date-of-Third-Quarter-2026-Financial-Results-and-Conference-Call/default.aspx): caja/deuda, compromisos, concentración y condiciones de financiación. Caso contractual Core Scientific [Q04](https://investors.corescientific.com/sec-filings/all-sec-filings/content/0001839341-26-000030/core-20260930.htm) integrado en [[Evento_E1_2026_11_05_Ajuste_Valoraciones_IA_y_Transmision_Financiera]], sin ficha adicional ni impago supuesto. No cambiar la carga por incorporar un sensor.

[[ACTUALIZACION_SEMANAL_231_2026_11_08]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_11]].

<details>
<summary>W44 y memoria anterior - sustituido08-nov-2026; original integro con su corte</summary>

---
presion: "🟠 ELEVADA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-10-31 22:25:41 Europe/Madrid"
ultima_revision: 2026-10-31
triggers_activos: 0
triggers_parciales: 0
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W44"
revision_inventario: "2026-11-01"
decision_inventario: "Luis — retirar Urda y absorber DeepSeek;TASK271"
cierre_operativo: "2026-11-01 00:21:48 Europe/Madrid"
---

# VECTOR 01 Arquitectura monetaria global

> Cierre operativo W44 autorizado por Luis el01-nov: marítimo pasa de ↑ a →, factor1; publicación autorizada. Precierre factual: base de seis vectores31-oct22:25:41; comprobación adicional marítimo/OPEP+ hasta01-nov00:21:48, sin barrido exhaustivo de todas las fuentes del intervalo. El resto del domingo no está observado. Los datos conservan sus periodos originales.




## Estado operativo W44

**🟠 Elevada · ↑ · carga primaria 40,80.** Semáforo y tendencia estructural conservados; no derivados mecánicamente de la carga o de una ficha.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]] | 18,00 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]] | 13,80 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]] | 9,00 |

## Evidencia y límites

[S01](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a.htm)/S03/S04:Fed/BCE/BoJ mantienen tipos en28–30oct; no demuestra subordinación fiscal. [S05](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/week.pdf)–08 registran flujos japoneses, reservas yTGA, con lagunas institucionales/diarias. FranciaTEC10revierte11,8pb23→30oct [[S09](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-30)–[S10](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-23)], contraevidencia a aceleración semanal; no normalización fiscal ni bancaria. Presión elevada/tendencia estructural↑se conservan por conjunto de financiación/restricción, separadas deFrancia→y de carga40,80.

## Auditoría de condiciones propias

Contadores previos conservados como heredados; no son recuentos de activaciones revalidadasW44. La retirada de fichas no modifica los umbrales de vector.

| Condición | Prueba / población | Resultado W44 |
|---|---|---|
| V01-01 | spreadinterbancario>15pb5d | No verificablebenchmarkcompleto;SOFR−IORB2–5pb no representa todos los spreads. |
| V01-02 | repodeemergencia>50BUSD>5d | No verificableagregado/serie diaria/duración. Reservassemanales no son utilizaciónSRF. |
| V01-03 | BTC10/30Y<2,3dos emisiones | No verificable: no recuperados dos resultados de emisiones homogéneas. |
| V01-04 | soberano10Y>5%>10sesiones | Secuencia actual francesa interrumpida26–30oct<5% [[S09](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-30)]. No generalizar a todo soberano ni ventana histórica. |

### Definiciones canónicas conservadas

- **Trigger 01 (Presión de Colateral):** Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos.
- **Trigger 02 (Uso de SRF):** Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles.
- **Trigger 03 (Demanda de Subastas):** Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas.
- **Trigger 04 (Rendimiento Crítico):** Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación.

## Observatorio estructural — actualización W44

**C7/C8/C9/C22/C39/C40:** fuente regulatoria/emisor/operador concreta; reembolsos pedidos/atendidos y pérdidas porperiodo; depósitos/redenciones/reservas poractivo; repo/SRF/USD porfecha ybenchmark; caja/deuda/PPE/obligaciones deoperadores con trimestre fiscal yguía previa/nueva compatibles. [S15](https://www.microsoft.com/en-us/Investor/earnings/FY-2027-Q1/press-release-webcast)/S16/R06 son emisores distintos, no agregadoCAPEX homogéneo. No sumar gasto con ysinarrendamientos o guías/calendarios distintos.

**C49 sucesiónBCE:** [S29](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr261029~abbb6dc64b.en.html)anuncia salida07-feb2027, fuera de60d; observar nombramiento/mandato y decisiones, sin calendario inventado del sucesor. Brasil/V06 tiene enlace financiero secundario: distinguir deudaFMI/autoridades, curva/moneda/periodo, stock de capital/flujo/pérdida [[L01](https://www.bcb.gov.br/content/publications/directinvestmentreport/2024/DIR_2025.pdf)–[L02](https://www.elibrary.imf.org/view/journals/002/2026/191/article-A001-en.xml)]. PensionesV05 transmite aEspaña solo si presupuesto/ejecución lo acredita.

**T05:** elegibilidad jurídica → operaciones efectivamente liquidadas → volumen recurrente, coste/plazo y origen de fondos. [R13](https://www.ipsos.com/en-us/only-one-five-americans-say-us-financial-system-secure)encuesta de uso/interés no liquidez ni colateralnuevo. Una ruptura identificable genera propuesta aLuis; no alta automática.

Indicadores con periodo/unidad yfuente primaria; ausencia de datos no equivale a ausencia de riesgo. Revisión semanal, sin vigilancia continua.

[[ACTUALIZACION_SEMANAL_231_2026_11_01]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_11]].

Urda/C47 queda fuera del inventario macro por decisión de Luis el01-nov. Solo se conserva como posible contexto electoral en [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]]/V01: hipótesis de transmisión política por comprobar, sin causalidad demostrada, nueva ficha, aumento de presión o carga adicional.

<details>
<summary>Estado previo al cierre operativo01-nov — histórico; enlaces al radar de octubre reparados</summary>

---
presion: "🟠 ELEVADA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-10-31 22:25:41 Europe/Madrid"
ultima_revision: 2026-10-31
triggers_activos: 0
triggers_parciales: 0
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W44"
revision_inventario: "2026-11-01"
decision_inventario: "Luis — retirar Urda y absorber DeepSeek;TASK271"
---

# VECTOR 01 Arquitectura monetaria global

> Adenda de inventario 01-nov-2026, decisión expresa de Luis: Urda retirado por falta de transmisión macro autónoma suficiente y DeepSeek archivada por absorción en V04. Corte factual conservado:31-oct22:25:41; no nueva actualidad dominical. Marítimo conserva E1/P4/peso4,5/↑; la propuesta de tendencia estable no se aplica.

> Precierre W44 · nominal 01-nov-2026 · corte factual 2026-10-31 22:25:41 Europe/Madrid. Domingo01-nov no observado. A y B aprobadas por Luis el31-oct, TASK_270_ACTUALIZACION_231_W44. Aplicado localmente; publicación W44 no autorizada.

## Estado operativo W44

**🟠 Elevada · ↑ · carga primaria 40,80.** Semáforo y tendencia estructural conservados; no derivados mecánicamente de la carga o de una ficha.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]] | 18,00 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]] | 13,80 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]] | 9,00 |

## Evidencia y límites

[S01](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a.htm)/S03/S04:Fed/BCE/BoJ mantienen tipos en28–30oct; no demuestra subordinación fiscal. [S05](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/week.pdf)–08 registran flujos japoneses, reservas yTGA, con lagunas institucionales/diarias. FranciaTEC10revierte11,8pb23→30oct [[S09](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-30)–[S10](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-23)], contraevidencia a aceleración semanal; no normalización fiscal ni bancaria. Presión elevada/tendencia estructural↑se conservan por conjunto de financiación/restricción, separadas deFrancia→y de carga40,80.

## Auditoría de condiciones propias

Contadores previos conservados como heredados; no son recuentos de activaciones revalidadasW44. La retirada de fichas no modifica los umbrales de vector.

| Condición | Prueba / población | Resultado W44 |
|---|---|---|
| V01-01 | spreadinterbancario>15pb5d | No verificablebenchmarkcompleto;SOFR−IORB2–5pb no representa todos los spreads. |
| V01-02 | repodeemergencia>50BUSD>5d | No verificableagregado/serie diaria/duración. Reservassemanales no son utilizaciónSRF. |
| V01-03 | BTC10/30Y<2,3dos emisiones | No verificable: no recuperados dos resultados de emisiones homogéneas. |
| V01-04 | soberano10Y>5%>10sesiones | Secuencia actual francesa interrumpida26–30oct<5% [[S09](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-30)]. No generalizar a todo soberano ni ventana histórica. |

### Definiciones canónicas conservadas

- **Trigger 01 (Presión de Colateral):** Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos.
- **Trigger 02 (Uso de SRF):** Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles.
- **Trigger 03 (Demanda de Subastas):** Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas.
- **Trigger 04 (Rendimiento Crítico):** Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación.

## Observatorio estructural — actualización W44

**C7/C8/C9/C22/C39/C40:** fuente regulatoria/emisor/operador concreta; reembolsos pedidos/atendidos y pérdidas porperiodo; depósitos/redenciones/reservas poractivo; repo/SRF/USD porfecha ybenchmark; caja/deuda/PPE/obligaciones deoperadores con trimestre fiscal yguía previa/nueva compatibles. [S15](https://www.microsoft.com/en-us/Investor/earnings/FY-2027-Q1/press-release-webcast)/S16/R06 son emisores distintos, no agregadoCAPEX homogéneo. No sumar gasto con ysinarrendamientos o guías/calendarios distintos.

**C49 sucesiónBCE:** [S29](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr261029~abbb6dc64b.en.html)anuncia salida07-feb2027, fuera de60d; observar nombramiento/mandato y decisiones, sin calendario inventado del sucesor. Brasil/V06 tiene enlace financiero secundario: distinguir deudaFMI/autoridades, curva/moneda/periodo, stock de capital/flujo/pérdida [[L01](https://www.bcb.gov.br/content/publications/directinvestmentreport/2024/DIR_2025.pdf)–[L02](https://www.elibrary.imf.org/view/journals/002/2026/191/article-A001-en.xml)]. PensionesV05 transmite aEspaña solo si presupuesto/ejecución lo acredita.

**T05:** elegibilidad jurídica → operaciones efectivamente liquidadas → volumen recurrente, coste/plazo y origen de fondos. [R13](https://www.ipsos.com/en-us/only-one-five-americans-say-us-financial-system-secure)encuesta de uso/interés no liquidez ni colateralnuevo. Una ruptura identificable genera propuesta aLuis; no alta automática.

Indicadores con periodo/unidad yfuente primaria; ausencia de datos no equivale a ausencia de riesgo. Revisión semanal, sin vigilancia continua.

[[ACTUALIZACION_SEMANAL_231_2026_11_01]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_10_r1]].

Urda/C47 queda fuera del inventario macro por decisión de Luis el01-nov. Solo se conserva como posible contexto electoral en [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]]/V01: hipótesis de transmisión política por comprobar, sin causalidad demostrada, nueva ficha, aumento de presión o carga adicional.

<details>
<summary>Estado anterior a las retiradas autorizadas01-nov2026 — histórico íntegro</summary>

---
presion: "🟠 ELEVADA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-10-31 22:25:41 Europe/Madrid"
ultima_revision: 2026-10-31
triggers_activos: 0
triggers_parciales: 0
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W44"
---

# VECTOR 01 Arquitectura monetaria global

> Precierre W44 · nominal 01-nov-2026 · corte factual 2026-10-31 22:25:41 Europe/Madrid. Domingo01-nov no observado. A y B aprobadas por Luis el31-oct, TASK_270_ACTUALIZACION_231_W44. Aplicado localmente; publicación W44 no autorizada.

## Estado operativo W44

**🟠 Elevada · ↑ · carga primaria 40,80.** Semáforo y tendencia estructural conservados; no derivados mecánicamente de la carga o de una ficha.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]] | 18,00 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]] | 13,80 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]] | 9,00 |

## Evidencia y límites

[S01](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a.htm)/S03/S04:Fed/BCE/BoJ mantienen tipos en28–30oct; no demuestra subordinación fiscal. [S05](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/week.pdf)–08 registran flujos japoneses, reservas yTGA, con lagunas institucionales/diarias. FranciaTEC10revierte11,8pb23→30oct [[S09](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-30)–[S10](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-23)], contraevidencia a aceleración semanal; no normalización fiscal ni bancaria. Presión elevada/tendencia estructural↑se conservan por conjunto de financiación/restricción, separadas deFrancia→y de carga40,80.

## Auditoría de condiciones propias

Contadores previos conservados como heredados; no son recuentos de activaciones revalidadasW44. Urda no modifica los umbrales de vector.

| Condición | Prueba / población | Resultado W44 |
|---|---|---|
| V01-01 | spreadinterbancario>15pb5d | No verificablebenchmarkcompleto;SOFR−IORB2–5pb no representa todos los spreads. |
| V01-02 | repodeemergencia>50BUSD>5d | No verificableagregado/serie diaria/duración. Reservassemanales no son utilizaciónSRF. |
| V01-03 | BTC10/30Y<2,3dos emisiones | No verificable: no recuperados dos resultados de emisiones homogéneas. |
| V01-04 | soberano10Y>5%>10sesiones | Secuencia actual francesa interrumpida26–30oct<5% [[S09](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-30)]. No generalizar a todo soberano ni ventana histórica. |

### Definiciones canónicas conservadas

- **Trigger 01 (Presión de Colateral):** Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos.
- **Trigger 02 (Uso de SRF):** Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles.
- **Trigger 03 (Demanda de Subastas):** Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas.
- **Trigger 04 (Rendimiento Crítico):** Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación.

## Observatorio estructural — actualización W44

**C7/C8/C9/C22/C39/C40:** fuente regulatoria/emisor/operador concreta; reembolsos pedidos/atendidos y pérdidas porperiodo; depósitos/redenciones/reservas poractivo; repo/SRF/USD porfecha ybenchmark; caja/deuda/PPE/obligaciones deoperadores con trimestre fiscal yguía previa/nueva compatibles. [S15](https://www.microsoft.com/en-us/Investor/earnings/FY-2027-Q1/press-release-webcast)/S16/R06 son emisores distintos, no agregadoCAPEX homogéneo. No sumar gasto con ysinarrendamientos o guías/calendarios distintos.

**C49 sucesiónBCE:** [S29](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr261029~abbb6dc64b.en.html)anuncia salida07-feb2027, fuera de60d; observar nombramiento/mandato y decisiones, sin calendario inventado del sucesor. Brasil/V06 tiene enlace financiero secundario: distinguir deudaFMI/autoridades, curva/moneda/periodo, stock de capital/flujo/pérdida [[L01](https://www.bcb.gov.br/content/publications/directinvestmentreport/2024/DIR_2025.pdf)–[L02](https://www.elibrary.imf.org/view/journals/002/2026/191/article-A001-en.xml)]. PensionesV05 transmite aEspaña solo si presupuesto/ejecución lo acredita.

**T05:** elegibilidad jurídica → operaciones efectivamente liquidadas → volumen recurrente, coste/plazo y origen de fondos. [R13](https://www.ipsos.com/en-us/only-one-five-americans-say-us-financial-system-secure)encuesta de uso/interés no liquidez ni colateralnuevo. Una ruptura identificable genera propuesta aLuis; no alta automática.

Indicadores con periodo/unidad yfuente primaria; ausencia de datos no equivale a ausencia de riesgo. Revisión semanal, sin vigilancia continua.

[[ACTUALIZACION_SEMANAL_231_2026_11_01]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_10_r1]].



<details>
<summary>W43 y memoria anterior — sustituido31-oct-2026; texto histórico íntegro</summary>

---
presion: "🟠 ELEVADA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-10-24 20:23:28 Europe/Madrid"
ultima_revision: 2026-10-24
triggers_activos: 0
triggers_parciales: 0
alcance_contadores: "Contadores heredados; no equivalen a activaciones revalidadas W43"
---

# VECTOR 01 Arquitectura monetaria global

> Precierre W43 · nominal 25-oct-2026 · corte factual 2026-10-24 20:23:28 Europe/Madrid. Domingo25 no observado. A y B aprobadas por Luis, TASK_255_ACTUALIZACION_231_W43. Versión W43 autorizada para publicación por Luis el24-oct2026.

## Estado operativo W43

**🟠 Elevada · ↑ · carga primaria 42,96.** Semáforo y tendencia estructural conservados; no derivados mecánicamente de carga o tendencia de ficha.

| Evento primario | Carga |
|---|---:|
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]] | 18,00 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]] | 16,56 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]] | 8,40 |

## Evidencia y límites

Francia presenta deterioro semanal medido y pasa a ↑ por decisión B; no se acredita contagio bancario. [TEC10 23-oct](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-23). Japón mantiene ventas exteriores semanales, sin completar diferencial cubierto e institucional. [MOF22-oct](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/week.pdf). [H.4.1 22-oct](https://www.federalreserve.gov/releases/H41/Current/) y [SOFR](https://fred.stlouisfed.org/series/SOFR) separan drenaje de reservas y precio repo contenido. España conserva continuidad institucional parcial y calendario futuro ([BOE20-oct](https://www.boe.es/buscar/doc.php?id=BOE-A-2026-21788)).

## Auditoría de condiciones propias

Contadores previos conservados como heredados; la cobertura por cláusula es la siguiente, sin convertir faltantes en cero.

| Condición | Prueba / población | Resultado W43 |
|---|---|---|
| V01-01 | Spread interbancario >15 pb durante5 días hábiles | NO VERIFICABLE completo: SOFR contenido16–22 oct no representa todos los diferenciales interbancarios; falta benchmark inequívoco. [S04](https://fred.stlouisfed.org/series/SOFR)/[S05](https://fred.stlouisfed.org/series/IORB) |
| V01-02 | Facilidades repo >50 BUSD durante >5 días hábiles | NO VERIFICABLE agregado/duración: Treasury overnight no sustituye totalSRF ni todos los días exigidos. [S06](https://fred.stlouisfed.org/series/RPONTSYD) |
| V01-03 | BTC10Y/30Y <2,3 en dos emisiones sucesivas | NO VERIFICABLE: resultados primarios US7–8oct no recuperados completos. BTF de Francia no cumple universo. |
| V01-04 | Soberano10Y >5% durante >10 sesiones | No se acredita secuencia actual completa: UST10Y4,96%22-oct interrumpe su secuencia; Francia solo22–23 supera5% en la semana. Benchmark debe identificarse. [S08](https://www.banque-france.fr/fr/statistiques/taux-et-cours/indices-obligataires-2026-10-23)/[S44](https://www.federalreserve.gov/releases/h15/) |

### Definiciones canónicas conservadas
- **Trigger 01 (Presión de Colateral):** Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos.
- **Trigger 02 (Uso de SRF):** Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles.
- **Trigger 03 (Demanda de Subastas):** Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas.
- **Trigger 04 (Rendimiento Crítico):** Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación.

## Observatorio V01 — C7/C8/C9/C22/C39/C40

Seguir reembolsos solicitados/atendidos y mora por fondo; reservas/redenciones de stablecoins y depósitos; CAPEX/caja/deuda/compromisos de operadores IA; márgenes/ventas forzosas por fondo y cortes de infraestructura de pagos (horas/volumen). [GFSR octubre](https://www.imf.org/en/Publications/GFSR/Issues/2026/10/13/global-financial-stability-report-october-2026) identifica riesgos, no episodios nuevos. Cada registro conservará periodo, unidad, actor y primario. SOFR mediano no sustituye GCp99 ni SRF diario agregado.


[[ACTUALIZACION_SEMANAL_231_2026_10_25]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_10_r1]].


<details>
<summary>Estado W42 y memoria previa — sustituido24-oct2026, preservado íntegro</summary>

---
presion: "🟠 ELEVADA"
tendencia: "↑ Acelerando"
tipo: vector
corte_factual: "2026-10-17 11:51 Europe/Madrid"
ultima_revision: 2026-10-17
triggers_activos: 0
triggers_parciales: 0
alcance_contadores: "Heredados; no recuento de activaciones revalidadas W42"
---

# VECTOR 01 Arquitectura monetaria global

> Precierre W42 · nominal 18-oct-2026 · corte factual 2026-10-17 11:51 Europe/Madrid. Domingo 18 no observado. A y B aprobadas por Luis, TASK_226. Versión W42 y revisión de tesis aprobadas para publicación por Luis el 17-oct-2026.

## Estado operativo — precierre W42

**🟠 Elevada · ↑ · carga primaria 39,30.** Semáforo y tendencia estructural conservados: no se deducen mecánicamente de una tendencia de evento ni de la suma de cargas.

| Evento primario | Carga |
|---|---|
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]] | 18,00 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]] | 12,90 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]] | 8,40 |

## Evidencia W42

[MOF, publicación 16-oct](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/week.pdf): semana 04–10-oct, deuda exterior larga neta −339,7 miles de millones JPY; cartera total −1,030 billones JPY. La semana 27-sep–03-oct se revisa a −345,7 BJPY frente −347,6 previos; cartera +826,9 frente +821,0 BJPY. Unidad original: 100 MJPY. No identifica destino Treasury ni completa comparación institucional. [H.4.1 15-oct](https://www.federalreserve.gov/releases/h41/current/default.htm): media semanal al 14-oct reservas 3.022.140 MUSD (−7.519), TGA 883.373 MUSD (+3.120); miércoles 3.030.854 y 885.823 MUSD, sin mezclar frecuencias. [SOFR](https://fred.stlouisfed.org/series/SOFR): 09/13/14/15-oct = 3,87/3,89/3,88/3,89%; 12-oct sin observación. IORB 15-oct 3,90%, diferencial −1 pb ese día. [TIC, 16-oct, agosto](https://home.treasury.gov/news/press-releases/sb0662/): entrada neta total 199,8 BUSD y compras extranjeras netas largas 300,7 BUSD; no son flujos de octubre ni japoneses. Japón→ es una decisión de continuidad sin nueva aceleración suficientemente acreditada; no prueba reversión del riesgo.

[Banco de Francia, catálogo TEC10](https://webstat.banque-france.fr/en/catalog/fm/): valor indexado 16-oct 4,794%, frente antecedente 09-oct 4,795%. Serie HTML sin observaciones completas recuperadas; cobertura parcial, no comparación homogénea OAT–Bund ni prueba de ruptura de absorción. Se conserva E0/P3/→; necesita curva, spread y subastas compatibles, no una variación aislada del índice.

[RD 806/2026](https://www.boe.es/buscar/doc.php?id=BOE-A-2026-20742&lang=es): disposición 05-oct, publicada y efectiva 06-oct; elección 29-nov, campaña 13–27-nov, Cortes 23-dic fuera del horizonte actual. [INE definitivo 14-oct, septiembre](https://www.ine.es/dyngs/Prensa/IPC0926.htm): IPC 4,9% interanual, 0,3% mensual, subyacente 3,1%, IAPC 5,0%; confirma el avance, no un nuevo mes de aceleración. No acredita crisis fiscal ni reacción electoral de spreads. Gobernabilidad → presupuesto/ejecución → financiación/inversión sigue hipótesis observacional. E0/P2/→.

## Auditoría de condiciones propias

Contadores heredados **0 activos / 0 parciales**; no recuento de umbrales revalidados W42.

| Trigger | Auditoría W42 |
|---|---|
| 01 | NO VERIFICABLE completo: spread interbancario>15 pb durante5 días hábiles no auditado; SOFR puntual no todo el mercado. |
| 02 | NO VERIFICABLE: falta uso diario SRF >50 BUSD durante >5 días hábiles; H41 no sustituye serie. |
| 03 | NO VERIFICABLE: dos subastas sucesivas10Y/30Y BTC<2,3 no recuperadas completas. |
| 04 | NO VERIFICABLE: falta benchmark10Y>5% durante>10 sesiones homogéneas. |

### Definiciones canónicas conservadas

- **Trigger 01 (Presión de Colateral):** Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos.
- **Trigger 02 (Uso de SRF):** Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles.
- **Trigger 03 (Demanda de Subastas):** Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas.
- **Trigger 04 (Rendimiento Crítico):** Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación.

## 1. VECTOR ESTRUCTURAL

- **Fuerzas:** Transición de un sistema regido por tipos de interés a uno regido por la gestión de la liquidez sistémica interbancaria y soberana.
- **Mecanismos:** Emisión de deuda pública masiva, uso de facilidades de repo (ON RRP, SRF) y absorción de liquidez global.
- **Chokepoints:** Mercado de deuda soberana de referencia global, mercado repo y cámaras de compensación, infraestructuras de pagos y liquidación.
- **Transmisión:** Impacta primariamente en V02 (precio de materias primas vía fortaleza de divisa de reserva) y V04 (flujos de capital y balanzas de pago).

## Seguimiento aprobado W42 — C7/C8/C22/C39/C40

Crédito privado: reembolsos solicitados/atendidos (% y periodo), mora, pérdidas y refinanciación por fondo. CAPEX IA: caja, deuda, vencimientos, anticipos, utilización y retorno por empresa; distinguir anunciado, cerrado y ejecutado. Stablecoins: reservas auditadas, composición y redenciones (USD/periodo). C39: apalancamiento bruto/neto de hedge funds, base Treasury y márgenes por universo; C40: incidentes verificables, interrupción y restauración de pagos/liquidación, pérdidas y horas. [GFSR 13-oct](https://www.imf.org/en/Publications/GFSR/Issues/2026/10/13/global-financial-stability-report-october-2026) identifica vulnerabilidades; es evaluación, no prueba de quiebra, venta forzosa o ciberataque concreto. No nuevas fichas ni carga por el informe. Mantener unidades, muestra y comparabilidad; no seguimiento continuo.

[[ACTUALIZACION_SEMANAL_231_2026_10_18]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_10_r1]].

<details>
<summary>Historial anterior a la aplicación B del 17-oct-2026 — no es estado vigente</summary>

# VECTOR 01 Arquitectura monetaria global

## Estado operativo — precierre W41

**🟠 Elevada · ↑ · carga primaria 44,34.** Corte 2026-10-10 20:38 Europe/Madrid; decisiones Luis A/B aplicadas TASK_202. Semáforo estructural conservado; V04 tendencia→ coherente con recalibraciónautorizada, sin inferirla deltotal.

- [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]]: 23,04.
- [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]]: 12,90.
- [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal]]: 8,40.

## Evidencia W41

[MOF, publicado 08-oct](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/monthEng.pdf): septiembre 2026, deuda exterior larga neta −14.260 unidades de 100 MJPY = **−1,426 billones JPY**; cartera total −219,7 miles de millones JPY. [MOF semanal 08-oct](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/week.pdf): 27-sep–03-oct, deuda larga −347,6 BJPY y cartera total +821,0 BJPY. Las poblaciones/comparaciones institucionales y destinos exigen auditoría; stock TIC no es flujo. [Fed H.4.1 08-oct](https://www.federalreserve.gov/releases/h41/20261008/): media semanal al 07-oct, reservas 3.029.659 MUSD (+81.569), TGA 880.253 MUSD (−68.421); miércoles reservas 3.022.066/TGA 885.783 MUSD. [NYFed SOFR](https://www.newyorkfed.org/markets/reference-rates/sofr): 01/02/05/06/07-oct 3,87/3,88/3,89/3,90/3,88%, IORB 3,90%; diferencial −3/−2/−1/0/−2 pb. Recuperación de reservas no demuestra desaparición de la cuestión japonesa.

## Auditoría de condiciones propias

**Contadores estructurales heredados: 0 activos / 0 parciales.** No son un recuento de activaciones verificadas nuevamente en W41. Se conserva su procedencia y se audita la cobertura de cada cláusula.

| Trigger | Auditoría W41 |
|---|---|
| 01 | NO VERIFICABLE completo: spread interbancario >15 pb durante 5 d no auditado; SOFR≤IORB en 5 observaciones recuperadas no equivale a todo el mercado interbancario. |
| 02 | NO VERIFICABLE: falta uso diario de facilidades >50 BUSD durante más de 5 d hábiles; H41 repo no SRFdiario. |
| 03 | NO VERIFICABLE: resultados primarios 10 Y/30 Y 07–08 oct no recuperados, sin dos BTC<2,3 x verificables. |
| 04 | NO VERIFICABLE: sin serie homogénea de benchmark 10 Y>5% durante más de 10 d de negociación. |

### Definiciones canónicas conservadas

- **Trigger 01 (Presión de Colateral):** Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos.
- **Trigger 02 (Uso de SRF):** Uso de facilidades de repo de emergencia > $50 B sostenido por más de 5 días hábiles.
- **Trigger 03 (Demanda de Subastas):** Ratio de cobertura (bid-to-cover) en subastas de deuda a 10 Y/30 Y < 2.3 en dos emisiones sucesivas.
- **Trigger 04 (Rendimiento Crítico):** Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación.

## 1. VECTOR ESTRUCTURAL
- **Fuerzas:** Transición de un sistema regido por tipos de interés a uno regido por la gestión de la liquidez sistémica interbancaria y soberana.
- **Mecanismos:** Emisión de deuda pública masiva, uso de facilidades de repo (ON RRP, SRF) y absorción de liquidez global.
- **Chokepoints:** Mercado de deuda soberana de referencia global, mercado repo y cámaras de compensación, infraestructuras de pagos y liquidación.
- **Transmisión:** Impacta primariamente en V02 (precio de materias primas vía fortaleza de divisa de reserva) y V04 (flujos de capital y balanzas de pago).


## Seguimiento aprobado W41 — C7/C8/C22

Crédito privado: solicitado/atendido (%unidades, periodo), mora/pérdidas yrefinanciación por fondo. Stablecoins: reservas auditadas/composición/redenciones (USD yperiodo). CAPEXIA: caja, deuda, vencimientos, anticipos, utilización/retorno por empresa; distinguir inversiónanunciada/cerrada/ejecutada. Prioridadhumana elevada para proyectos, sin nueva ficha/carga. Mantener registro previo en memoria; no agregado nuevo comparable recuperado W41.

[BOE, RD 806/2026](https://www.boe.es/buscar/doc.php?id=BOE-A-2026-20742&lang=es): disposición 05-oct/publicación y vigencia 06-oct; disolución de Cortes, elección 29-nov, campaña 13–27 nov y constitución Cortes 23-dic (fuera del radar 09-dic). Resultado, investidura y política fiscal futuros. Peso 4,2 aprobado por exposición España y utilidad del sistema para Luis, no equivalencia de alcance mundial con EEUU. [Banco de España 09-oct](https://www.bde.es/wbe/es/publicaciones/analisis-economico-investigacion/proyecciones-macro-informe-trimestral/proyecciones-e-informe-trimestral-de-la-economia-espanola-tercer-trimestre-2026.html): proyecciones cerradas 02-oct, crecimiento 2026 2,6%/2027 2,2%; IAPCmedio previsto 3,9%/3,7%; deuda prevista 98,5%/96,2%PIB. Fortalezas proyectadas son contraevidencia frente a crisis presumida. Supuestos 21-mayo–24-sept: gas+52%, rentabilidad España 10 Y+55 pb; preceden convocatoria, no reacción electoral ni cambio W41. [INE avance 29-sept](https://ine.es/dyngs/Prensa/es/adIPC0926.html): IPCsept 4,9%YoY frente 4,3%agosto, subyacente 3,1%, combustibles y turismo influyen; antecedente, avance pendiente de definitivo. No equiparar IPCmensual YoY y proyección IAPCmediaanual.
[[ACTUALIZACION_SEMANAL_231_2026_10_11]] · [[VECTOR_00_Indice]] · [[TESIS_00_Indice]] · [[Radar_Eventos_2026_10_r1]].


<details>
<summary>Estado anterior W40 y memoria previa; sustituido por W41</summary>

# 📝 Arquitectura monetaria global

## 0. Estado operativo — precierre W40

**🟠 Elevada · ↑ · carga primaria 37,80.** Semáforo y tendencia conservados; carga derivada de las fichas, no señal autónoma. Corte 2026-10-03 02:06 Europe/Madrid; aplicación 03-oct.

[H.4.1, publicado 01-oct](https://www.federalreserve.gov/releases/h41/current/): al 30-sep TGA 984.046 M USD (+36.729 frente a 23-sep) y reservas 2.881.686 M USD (−88.236); media semanal de reservas 2.948.090 M USD (+17.897), distinta del saldo puntual. [SOFR](https://fred.stlouisfed.org/series/SOFR) 25/28/29/30-sep y 01-oct: 3,90/3,90/3,88/3,90/3,87%, frente a [IORB](https://fred.stlouisfed.org/series/IORB) 3,90%: 0/0/−2/0/−3 pb. No activa la rama SOFR (>8 pb durante tres días). SRF diario y GC p99 no verificables; el repo en balance de 1.200 M USD no es volumen diario SRF. SOFR 02-oct se publica fuera del corte. [MOF, publicado 01-oct](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/week.pdf): ventas netas de deuda exterior larga de 1.904,9 y 684,5 miles de millones JPY en 13–19 y 20–26-sep. Revisión 06–12-sep: +1.082,9 → +1.091,0 (+8,1). Dos semanas no cumplen dos meses; falta diferencial 30Y cubierto >15 días hábiles. B parcial por saldos y causalidad incompleta; D, ventana vencida, NO VERIFICABLE sin SRF diario. Peso baja dos décimas por menor incidencia tras el cierre, manteniendo relevancia alta.

[AFT TEC10](https://www.aft.gouv.fr/fr/tec-10-du-jour): 4,90% al 01 y 02-oct frente a 4,63% al 25-sep (+27 pb). [Bundesbank, PDF fechado 01-oct](https://www.bundesbank.de/resource/blob/772218/c2957e9a34b596c0c5bb11811de0ff9e/472B63F073F071307366337C94F8C870/rendbund-data.pdf): 10Y 3,60% al 01-oct. Proxy TEC10−Bund =130 pb al 01-oct frente a105 al25-sep (+25 pb); no serie oficial homogénea OAT–Bund. No se compara Francia 02-oct con Alemania 01-oct como observación sincronizada. Tensión de financiación observada, contagio bancario/fragmentación/dominancia no demostrados.

[BLS publicado 02-oct 08:30 ET](https://www.bls.gov/news.release/empsit.nr0.htm): septiembre +29.000 empleos y paro 4,2%; revisiones julio +21.000 → −10.000 y agosto +162.000 → +133.000. No prueba causalidad de IA. [BEA publicado 30-sep](https://www.bea.gov/news/2026/personal-income-and-outlays-august-2026): PCE agosto general +0,3% mensual/+3,4% anual; subyacente +0,2%/+3,0%. Julio subyacente revisado +0,1% mensual: no es caída mensual en agosto; sorpresa frente a consenso no contrastada. Datos consultados 03-oct; no anticipan Fed.

### Auditoría de condiciones propias

Contadores estructurales heredados 0 activos/0 parciales, no revalidación integral. SOFR no satisface >15 pb durante cinco días; SRF diario, subastas comparables, diferencial cubierto y 10Y>5% no verificables completos. No dominancia fiscal activada.

Fuentes consultadas 03-oct salvo calendarios identificados como heredados; detalle [[ACTUALIZACION_SEMANAL_231_2026_10_04]]. Observatorios y calendario [[Radar_Eventos_2026_10_r1]]. Las bases W39 que siguen son antecedentes fechados; prevalece este estado.

<details>
<summary>Estado operativo W39 sustituido; memoria íntegra</summary>

## 0. ESTADO OPERATIVO — precierre W39

**🟠 Elevada · ↑ · carga primaria 38,4.** Semáforo conservado; no nueva activación por ampliar inventario. Corte 2026-09-26 20:48 Europe/Madrid; revisión aplicada 27-sep.

BoJ: objetivo 1,25% vigente desde 24-sep, conforme a la decisión publicada el 18-sep. H.4.1 publicado 24-sep: al 23-sep TGA **947.317 M$** y reservas **2.969.922 M$**, frente a 991.708 y 2.921.536 M$ al 16-sep: −44.391 y +48.386 M$. La media semanal de reservas, 2.930.193 M$, cae 83.601 M$: distinguir saldo puntual de promedio. La recuperación puntual es contraevidencia de drenaje continuo.

SOFR 18/21/22/23/24-sep: **3,85/3,85/3,87/3,87/3,88%** frente a IORB 3,90% (−5/−5/−3/−3/−2 pb). El SOFR del 25-sep no estaba publicado al corte; su publicación corresponde al 28-sep. No se recuperó la serie diaria SRF reciente: no se imputa cero. MOF conserva como último dato recuperado +1.082,9 miles de millones de yenes, semana 06–12-sep. Su calendario fija para **1-oct** las semanas 13–19 y 20–26-sep; el retraso no prueba retirada de capital. Aún falta la serie del diferencial 30Y cubierto.

Fuentes consultadas 26–27-sep, publicaciones dentro del corte: [BoJ 18-sep](https://www.boj.or.jp/en/mopo/mpmdeci/mpr_2026/k260918a.pdf), [H.4.1 24-sep](https://www.federalreserve.gov/releases/h41/current/), [SOFR](https://fred.stlouisfed.org/series/SOFR), [IORB](https://fred.stlouisfed.org/series/IORB), [MOF calendario](https://www.mof.go.jp/english/policy/international_policy/reference/itn_transactions_in_securities/schedule.htm). Se conserva ↑ aprobado: describe presión acumulada; no una nueva aceleración probada por esta semana.

Francia añade 14,4 y C22 financiación CAPEX IA permanece como observatorio sin carga.

### Auditoría de triggers propios

- 01 — NO VERIFICABLE: spread interbancario >15 pb por cinco días requiere definir serie; SOFR–IORB negativo es sensor, no sustituto universal.
- 02 — NO VERIFICABLE: no se recuperó SRF diaria >50 B$ durante más de cinco días; umbral distinto del evento Japón.
- 03 — NO VERIFICABLE: falta secuencia comparable de dos emisiones 10Y/30Y con cobertura <2,3; la subasta JGB 30Y de 3-sep no la sustituye.
- 04 — NO ACREDITADO COMPLETO: TEC10 francés 4,63% al 25-sep no supera 5%; sin serie completa del benchmark y duración >10 sesiones.

Contadores de metadatos conservados como estado estructural previo; no equivalen a umbrales revalidados esta semana. Las condiciones canónicas permanecen en §4 y la matriz de límites en [[ACTUALIZACION_SEMANAL_231_2026_09_27]]. Las manifestaciones y series anteriores conservan sus fechas.

</details>

## 1. VECTOR ESTRUCTURAL
- **Fuerzas:** Transición de un sistema regido por tipos de interés a uno regido por la gestión de la liquidez sistémica interbancaria y soberana.
- **Mecanismos:** Emisión de deuda pública masiva, uso de facilidades de repo (ON RRP, SRF) y absorción de liquidez global.
- **Chokepoints:** Mercado de deuda soberana de referencia global, mercado repo y cámaras de compensación, infraestructuras de pagos y liquidación.
- **Transmisión:** Impacta primariamente en V02 (precio de materias primas vía fortaleza de divisa de reserva) y V04 (flujos de capital y balanzas de pago).

## 2. TESIS INTERPRETATIVA — base anterior; lectura W39 en §0
La dominancia fiscal interviene el sistema operativo monetario. Los tipos de interés pierden eficacia frente a la necesidad ineludible de refinanciación estatal y déficits estructurales. La política monetaria real recae sobre la modulación en tiempo real de la liquidez (mercado repo) para evitar fallos sistémicos en los mercados de deuda soberana, absorbiendo colateral por canales institucionales alternativos.

**Tesis asociada:** [[TESIS_01_Dominancia_Fiscal]] / [[TESIS_05_Tokenizacion_del_Colateral]]

## 3. ESTADO ESTRUCTURAL

TGA 991,708 B$ y reservas 2.921,536 B$ al 16/09 acreditan menor holgura dentro de la quincena fiscal. La contribución de impuestos no prueba toda la causalidad del Trigger B de Japón. Fed y BoJ elevan 25 pb sus tipos, con vigencias distintas; SOFR–IORB sigue negativo y SRF diaria ≤254 M$. V01 pasa a ↑, sin dominancia fiscal acreditada ni trigger completo del vector nuevo.

Fuentes primarias consultadas 19/09: [fed](https://www.federalreserve.gov/newsevents/pressreleases/monetary20260916a.htm) · [impl](https://www.federalreserve.gov/newsevents/pressreleases/monetary20260916a1.htm) · [boj](https://www.boj.or.jp/en/mopo/mpmdeci/mpr_2026/k260918a.pdf) · [h41](https://www.federalreserve.gov/releases/h41/Current/) · [dts](https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/dts/operating_cash_balance?filter=record_date:gte:2026-09-14,record_date:lte:2026-09-17&page[size]=100) · [sofr](https://markets.newyorkfed.org/api/rates/secured/sofr/search.json?startDate=2026-09-12&endDate=2026-09-18&type=rate) · [srf](https://markets.newyorkfed.org/api/rp/results/search.json?startDate=2026-09-14&endDate=2026-09-18&operationTypes=Repo) · [tic](https://home.treasury.gov/news/press-releases/sb0631/).

Los antecedentes conservados al final no son cotizaciones ni estados vigentes. La interpretación de régimen permanece falsable; el estado operativo se determina en §0.

## 4. MECANIZACIÓN OPERACIONAL
### Métricas Verificables
- **Spread de Liquidez Interbancaria:** Diferencial entre tipo garantizado y tipo de referencia objetivo.
- **Uso de Facilidades de Emergencia:** Volumen agregado de facilidades de repo activas y colateral depositado.
- **Volumen de la facilidad ON RRP:** Nivel del saldo de repos inversos diarios como colchón de liquidez de money markets, tendiendo a mínimos históricos.
- **Pendiente de la Curva Soberana:** Diferencial de rentabilidad entre tramos a 2 y 10 años.
- **Presión Cambiaria de Reserva:** Evolución del cruce de las divisas de reserva globales.

### Triggers Objetivos
- **Trigger 01 (Presión de Colateral):** Spread de liquidez interbancaria > 15 bps durante 5 días hábiles consecutivos.
- **Trigger 02 (Uso de SRF):** Uso de facilidades de repo de emergencia > $50B sostenido por más de 5 días hábiles.
- **Trigger 03 (Demanda de Subastas):** Ratio de cobertura (bid-to-cover) en subastas de deuda a 10Y/30Y < 2.3 en dos emisiones sucesivas.
- **Trigger 04 (Rendimiento Crítico):** Rendimiento del bono soberano de referencia a 10 años > 5% sostenido por más de 10 días de negociación.

### Invalidaciones Parciales (Señales de descompresión)
- Normalización sostenida del exceso de liquidez bancaria por encima de $500B.
- Inactividad completa de facilidades de liquidez de emergencia durante un trimestre.
- Ratio de cobertura en subastas de deuda soberana > 2.5 de forma recurrente.
- Retorno de la curva de tipos a pendiente positiva de forma estable.

## 5. DOMINANCIA ESTRUCTURAL
- **Condición de Dominancia:** Este vector domina cuando la volatilidad transversal de los activos globales es liderada por el spread de liquidez soberana o la rentabilidad de la deuda, forzando intervenciones del prestamista de última instancia.
- **Transmisores Secundarios:** V04 (flujos comerciales) y V06 (geopolítica financiera/sanciones).
- **Pérdida de Dominancia:** Cede cuando la liquidez interbancaria se estabiliza y el origen del shock se traslada a disrupciones físicas de la oferta o bloqueos cinéticos.

## 6. EXCLUSIONES Y RUIDO
- **Ruido:** Declaraciones retóricas de banqueros centrales sin impacto medible en la curva soberana.
- **Exclusión:** Shocks de inflación de oferta causados puramente por cortes físicos de logística o materias primas.

## 7. EVENTOS ASOCIADOS
- [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]] (16/08/2026): sensor P4 de repatriación japonesa y liquidez de septiembre; señal TIC parcial, sin estrés repo/SRF confirmado.
- [[20 Académico/23 MOC/231 Eventos/231_Eventos_Cerrados/Evento_E0_2026_07_02_US_NFP]] (02/07/2026; cerrado 18/07): el NFP de junio ejecutó su trigger y queda asimilado como memoria del vector.
- [[20 Académico/23 MOC/231 Eventos/231_Eventos_Cerrados/Evento_E0_2026_06_20_Stress_Colateral_SOFR]] (20/06/2026; cerrado 18/07): los triggers de estrés no se materializaron; la liquidez vuelve a monitorización basal y RADAR.
- [[20 Académico/23 MOC/231 Eventos/archivo/Evento_E0_2026_04_29_US_Treasury_Quarterly_Refunding]] (29/04/2026): Los anuncios de emisión de deuda pública y el calendario de subastas regulan la absorción de colateral.

## 8. FUENTES ESTRUCTURALES DE SEGUIMIENTO
- Federal Reserve Bank of New York / Daily SOFR & ON RRP / Monitoreo diario de las condiciones de liquidez, tipos y saldos de repos.
- FRED (St. Louis Fed) / RRPONTSYD (Overnight Reverse Repurchase Agreements) / Control de la liquidación de reservas excedentes soberanas.
- BIS / Global Liquidity Indicators / Seguimiento de las facilidades de financiación global y deuda cruzada.
- [Federal Reserve — decisión e implementación del FOMC de junio de 2026](https://www.federalreserve.gov/newsevents/pressreleases/monetary20260617a.htm).
- [New York Fed — compras para mantener reservas amplias](https://tellerwindow.newyorkfed.org/2026/03/31/the-implementation-of-reserve-management-purchases-to-maintain-ample-reserves/).
- [New York Fed — operaciones de reverse repo](https://www.newyorkfed.org/markets/desk-operations/reverse-repo).
- [U.S. Treasury — Quarterly Refunding de mayo-julio de 2026](https://home.treasury.gov/news/press-releases/sb0489).
- [BCE — decisión de política monetaria del 23-jul-2026](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.mp260723~29f24d99bc.en.html).
- [BCE — Bank Lending Survey de Q2 2026](https://www.ecb.europa.eu/stats/ecb_surveys/bank_lending_survey/html/ecb.blssurvey2026q2~baa6b60429.en.html).
- [BCE — SAFE, acceso de las empresas a financiación](https://www.ecb.europa.eu/press/pr/date/2026/html/ecb.pr260720~cafc3874a7.fr.html).
- [Eurostat — deuda pública de Q1 2026](https://ec.europa.eu/eurostat/web/products-euro-indicators/w/2-21072026-ap).
- [Reserva Federal — decisión del FOMC del 29-jul-2026](https://www.federalreserve.gov/newsevents/pressreleases/monetary20260729a.htm).
- [BEA — PIB de Q2 2026, estimación avanzada](https://www.bea.gov/news/2026/gdp-advance-estimate-2nd-quarter-2026).
- [BEA — Personal Income and Outlays, junio de 2026](https://www.bea.gov/news/2026/personal-income-and-outlays-june-2026).
- [Banco de Inglaterra — decisión de julio de 2026](https://www.bankofengland.co.uk/monetary-policy-summary-and-minutes/2026/july-2026).
- [Banco de Japón — decisión del 31-jul-2026](https://www.boj.or.jp/en/mopo/mpmdeci/mpr_2026/k260731a.pdf).
- [Banco de Japón — Outlook de julio de 2026](https://www.boj.or.jp/en/mopo/outlook/gor2607a.pdf).
- [U.S. Treasury FiscalData — Debt to the Penny](https://fiscaldata.treasury.gov/datasets/debt-to-the-penny/).
- [U.S. Treasury — Treasury increases liquidity support buyback operation sizes, 19-ago-2026](https://home.treasury.gov/news/press-releases/sb0607).
- [U.S. Treasury — TIC de junio de 2026, 18-ago-2026](https://home.treasury.gov/news/press-releases/sb0606/).
- [Federal Reserve — H.4.1, 20-ago-2026](https://www.federalreserve.gov/releases/h41/current/h41.htm).
- [Federal Reserve — actas del FOMC del 28-29-jul-2026](https://www.federalreserve.gov/monetarypolicy/fomcminutes20260729.htm).
- [BEA — Personal Income and Outlays, julio de 2026](https://www.bea.gov/news/2026/personal-income-and-outlays-july-2026).
- [Federal Reserve — Kevin Warsh en Jackson Hole, 28-ago-2026](https://www.federalreserve.gov/newsevents/speech/warsh20260828a.htm).
- [Federal Reserve — H.4.1 publicado el 27-ago-2026](https://www.federalreserve.gov/releases/h41/current/).
- [Federal Reserve — H.4.1 publicado el 03-sep-2026](https://www.federalreserve.gov/releases/h41/20260903/).
- [U.S. Treasury FiscalData — Debt to the Penny al 03-sep-2026](https://fiscaldata.treasury.gov/datasets/debt-to-the-penny/).
- [MOF Japón — Resultados de la subasta JGB 30Y, 03-sep-2026](https://www.mof.go.jp/english/policy/jgbs/auction/past_results/2026/index.html).
- [New York Fed — operaciones repo y SRF](https://www.newyorkfed.org/markets/desk-operations/repo).

## Rectificación y reconciliación — 06/09/2026 (TASK_090)

**Reconciliación semanal:** la tendencia operativa pasa de ↑ a → para reflejar la decisión W36 ya documentada en [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre]]. Presión, triggers y condiciones de dominancia se conservan; persistencia de una restricción no implica aceleración semanal. No se usa un hito futuro como evidencia. Los antecedentes numéricos mantienen sus fechas; este ajuste no certifica de nuevo todas sus fuentes.

## Revisión W37 — 12/09/2026 (TASK_099)

Presión elevada y tendencia estable. La ficha Japón permanece E0 · P4 · → y TESIS_01 conserva soporte moderado; TESIS_05 sigue en validación · moderado porque ninguna señal W37 aporta nexo tokenizado. Próximos tests: TGA 15/09, TIC/FOMC 16/09, BoJ 17–18/09 y cierre trimestral 30/09.

## Revisión W38 — TASK_116

TGA 991,708 B$ y reservas 2.921,536 B$ al 16/09 acreditan menor holgura dentro de la quincena fiscal. La contribución de impuestos no prueba toda la causalidad del Trigger B de Japón. Fed y BoJ elevan 25 pb sus tipos, con vigencias distintas; SOFR–IORB sigue negativo y SRF diaria ≤254 M$. V01 pasa a ↑, sin dominancia fiscal acreditada ni trigger completo del vector nuevo.

[[ACTUALIZACION_SEMANAL_231_2026_09_20]] documenta fuentes, imputación primaria y límites. No se suman transmisiones secundarias a la carga.

<details>
<summary>Estado anterior sustituido — memoria de calibración W37</summary>

### Estado operativo anterior
- **Presión actual:** 🟠 ELEVADA
- **Tendencia:** → Estable
- **Triggers completos:** Ninguno
- **Triggers parciales:** 1 (normalización japonesa / posible repatriación); septiembre permanece como ventana crítica de liquidez
- **Condición de dominancia:** No activa
- **Restricción dominante actual:** Absorción de deuda soberana y distribución de reservas ante la normalización japonesa y el cierre de trimestre de septiembre.
- **Razón del semáforo:** Los JGB 10Y y 30Y consolidan rendimientos medios del 2,995% y 4,079%, mientras agosto registra −¥143,0B en deuda extranjera a largo plazo. La señal justifica vigilancia, pero una semana posterior positiva y unas subastas ordenadas impiden inferir retirada persistente. Al 09-sep, TGA 843,705 B$, reservas 3.036,508 B$ y SOFR 3,64% frente a IORB 3,65% no acreditan estrés. El BCE eleva 25 pb sus tipos, señal material de V01 sin activar dominancia fiscal.


### Contexto estructural anterior
Domina un régimen de Dominancia Fiscal de largo plazo donde los balances soberanos condicionan las políticas de control inflacionario tradicionales. La deuda federal bruta de Estados Unidos se sitúa en $40,031T al 03-sep ($32,27T en manos del público y $7,76T en tenencias intragubernamentales). El cruce y consolidación sobre $40T es una señal de stock y capacidad de absorción, no un trigger autónomo. El 19-ago, el Tesoro elevó de un máximo de $2B a al menos $4B por operación sus recompras de soporte de liquidez en los tramos nominales de 10-20 y 20-30 años para el periodo 9-sep–4-nov. Son operaciones de gestión de deuda y liquidez de mercado: no reducen la deuda neta ni equivalen a QE de la Reserva Federal.

La ventana inmediata no muestra fallo de fontanería monetaria. El informe H.4.1 de la Reserva Federal al 02-sep (publicado el 03-sep) situó las reservas bancarias en $2,912T y la TGA en $959,380B; el saldo de la facilidad SRF se mantuvo en $0M y el tipo SOFR continuó oscilando en 3,63%–3,64% frente a un IORB de 3,65%. Se cumplen precondiciones de menor holgura, pero no el estrés de mercado ni la ventana fiscal del 15-sep exigidos por el evento.

El sensor emergente es la normalización japonesa. En Japón, la subasta del JGB a 30 años del 03-sep (Issue 91) cortó a un rendimiento medio del 4,079% (yield al precio mínimo aceptado: 4,100%; precio medio: 98,93; cupón: 4,0%) con una cobertura competitiva de 3,79x (¥1.728,1B demandados / ¥456,2B aceptados), confirmando la normalización estructural de los rendimientos a muy largo plazo por encima del 4% y una absorción doméstica ordenada. El stock declarado de Treasuries atribuido a Japón descendió desde $1.209,9B en abril a $1.143,1B en mayo y $1.116,7B en junio; el TIC de junio, sin embargo, registró entradas netas totales de $133,5B y compras extranjeras netas de valores estadounidenses a largo plazo de $207,1B. Por limitaciones de custodia y valoración, la caída del stock japonés es evidencia parcial, no prueba limpia de ventas o repatriación. Las actas del FOMC de julio reiteran un régimen de reservas amplias y no introducen una decisión nueva sobre composición de balance.

El PCE de julio avanzó un 3,7% interanual y el subyacente un 3,3%, ambos un 0,2% mensual. En Jackson Hole, Kevin Warsh reafirmó el 2% como objetivo firme, señaló un desempleo del 4,1%, criticó el *forward guidance* y el «salón de espejos» de comunicación, y sostuvo que los tipos cortos siguen siendo el instrumento principal. Es una ruptura doctrinal con el marco comunicativo de 2021 y una señal de mayor reacción frente a inflación persistente; opera como contrapeso a la tesis de dominancia fiscal, salvo que futuras decisiones subordinen de hecho el control de precios a la financiación soberana.


</details>



<details>
<summary>Adenda inicial sustituida; calibración final y carga vigentes en §0</summary>

## Adenda inicial de inventario — 27/09/2026, sustituida por cierre W39 en §0

Alta autorizada [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea]]: E0, P3, peso4, ↑, carga14,4. V01 suma parcialmente 38,4 (Japón24,0 + Francia14,4); la contribución de Japón conserva su calibración previa mientras se completa W39. No atribuir el diferencial francés a flujos japoneses ni declarar dominancia fiscal por el alta. Semáforo estructural previo conservado, no revalidado por esta adenda.

</details>

## Observatorio de financiación y rentabilidad del CAPEX IA — C22

Autorizado por Luis el 27-sep como observatorio de V01, con transmisión V03; sin ficha de evento ni carga propia. Pregunta: ¿puede la generación de caja y la financiación sostener el despliegue físico de IA con retorno económico? Separar financiación del cuello físico en CoWoS/Grid y la sustitución tecnológica de Alibaba.

| Indicador | Unidad / periodo | Base y fuente | Límite |
|:---|:---|:---|:---|
| Caja operativa Oracle | 23.103 M$, trimestre terminado 31-ago-2026 | Resultados Q1 FY2027, publicados 10-sep | Incluye anticipos de clientes; no confundir con ingresos |
| CAPEX Oracle | 28.499 M$, mismo trimestre | Misma fuente | No equivale a CAPEX neto ajustado |
| Flujo de caja libre Oracle | −5.396 M$, mismo trimestre | 23.103 − 28.499 | Un emisor no demuestra insolvencia ni resultado sectorial |
| CAPEX neto ajustado | 17.966 M$, mismo trimestre | Métrica alternativa del emisor | No sustituye el CAPEX anterior para calcular flujo libre |
| Financiación / vencimientos | M$, cupón %, fecha y recurso al emisor | Deuda, arrendamientos y vehículos; pendiente de desglose comparable | No sumar deuda de terceros como deuda propia |
| Utilización y retorno | Capacidad usada %, ingresos/margen y caja por periodo | Emisores/clientes; base comparable pendiente | RPO/cartera contratada no equivale a ingresos ni caja |

[Oracle, comunicado del 10-sep](https://investor.oracle.com/files/content_files/1q27-pressrelease-September_FINAL.pdf), consultado 26-sep. Es antecedente anterior al corte previo; no novedad W39. [BIS septiembre](https://www.bis.org/publications/qr-202609/yields-climb-yet-risk-appetite-holds-firm), datos hasta 3-sep, contextualiza financiación; no cotización del 25-sep.

Registro inicial 27-sep: conservar diferencia entre CAPEX bruto, ajustado y anticipos. En futuras revisiones registrar emisor, periodo, unidad y fuente; comparar emisores sin mezclar trimestres fiscales. Proponer ficha solo ante episodio delimitado de restricción de financiación o transmisión económica comprobada. Una ronda, emisión o flujo negativo aislado no la crea automáticamente. Contraste contrario: financiación estable, cobros y utilización que cubran inversión. Revisión semanal; no vigilancia continua.

<details>
<summary>Estado operativo W38 sustituido; conservado como antecedente</summary>

## 0. ESTADO OPERATIVO
- **Presión actual:** 🟠 ELEVADA
- **Tendencia:** ↑ Acelerando
- **Triggers completos:** Ninguno
- **Triggers parciales del vector:** 0 acreditados con sus umbrales propios; B parcial pertenece al evento Japón y no se cuenta como trigger de V01.
- **Condición de dominancia:** No activa
- **Restricción dominante actual:** Absorción de deuda soberana y distribución de reservas ante la normalización japonesa y el cierre de trimestre de septiembre.
- **Razón del semáforo:** TGA 991,708 B$ y reservas 2.921,536 B$ al 16/09 acreditan menor holgura dentro de la quincena fiscal. La contribución de impuestos no prueba toda la causalidad del Trigger B de Japón. Fed y BoJ elevan 25 pb sus tipos, con vigencias distintas; SOFR–IORB sigue negativo y SRF diaria ≤254 M$. V01 pasa a ↑, sin dominancia fiscal acreditada ni trigger completo del vector nuevo.


- **Corte de esta revisión:** 2026-09-19 05:29 Europe/Madrid; precierre W38. Detalle y lagunas: [[ACTUALIZACION_SEMANAL_231_2026_09_20]].

</details>


## Seguimiento aprobado W40 — C7/C8/C22

Sin nuevas fichas ni carga propia. C7 crédito privado: solicitudes/atención de reembolsos (% de unidades y periodo), límites, mora/pérdidas y refinanciación; fuente SEC, fecha de presentación por verificar. Antecedentes heterogéneos: [PIF](https://www.sec.gov/Archives/edgar/data/1851322/000119312526395654/d154719dex99a1vi.htm) solicitudes11,4% frente a5%capacidad; [Fidelity](https://www.sec.gov/Archives/edgar/data/1920453/000119312526384555/d109827dex99a1vi.htm) solicitudes2,5% atendidas. No crisis sectorial acreditada. C8: reservas auditadas, composición en letras, redenciones y flujos (USD/mes), sin datos nuevos recuperados. C22 conserva panel de caja, deuda/vencimientos, anticipos, utilización y retorno; Micron positivo no representa agregado hyperscalers. Restricción delimitada con transmisión verificable genera propuesta humana, no alta automática.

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
