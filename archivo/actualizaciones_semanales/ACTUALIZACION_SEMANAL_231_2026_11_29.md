---
tipo: "actualizacion_semanal_231"
semana: "2026-W48"
fecha_nominal: "2026-11-29"
corte_factual: "2026-11-28T18:47:15+01:00"
modalidad: "precierre"
estado: "completa_publicacion_autorizada"
cierre_operativo: "2026-11-28T22:36:13+01:00"
eventos_activos: 14
eventos_calibrados: 14
eventos_e0: 11
eventos_e1: 3
carga_primaria: 168.92
radar_hitos: 49
radar_observatorios: 6
radar_resoluciones_acumuladas: 76
revision_interpretativa_W48: "aprobada_y_aplicada"
publicacion: "autorizada_por_Luis_W48"
task: "TASK_433_ACTUALIZACION_231_W48"
fecha_autorizacion_publicacion: "2026-11-28T22:45:27+01:00"
---

# Sistema 231 · Precierre W48

> Precierre W48 · fecha nominal 29-nov-2026 · corte factual 2026-11-28T18:47:15+01:00 · cierre técnico local 2026-11-28T22:36:13+01:00 · TASK_433_ACTUALIZACION_231_W48.

**14 eventos activos (11 E0 y 3 E1), los 14 calibrados. Carga primaria de 168,92.** El [[Radar_Eventos_2026_11|Radar W48]] recoge 49 hitos abiertos, seis observatorios y 76 resoluciones acumuladas. Horizonte inclusivo del 28-nov-2026 al 27-ene-2027.

Se incorpora C34, la salvaguarda europea sobre determinados híbridos. Continúan las 13 fichas anteriores. C55 sigue en observación residual. El balance de cierres, absorciones y reclasificaciones de eventos es cero.

## Inventario y carga

| Paso | Variación | Carga |
| --- | --- | --- |
| W47 | — | 171,76 |
| Cuatro cambios de peso | +1,48 | 173,24 |
| Presión y tendencia de las fichas anteriores | −10,92 | 162,32 |
| Alta C34 | +6,60 | **168,92** |

La carga es presión × peso × factor de tendencia y se imputa una vez al vector primario. Las transmisiones secundarias se vigilan en sus observatorios.

| Evento | Clase | Vector | P | Peso | Tendencia | Factor | W47 | W48 | Δ |
| --- | --- | --- | ---: | ---: | --- | ---: | ---: | ---: | ---: |
| [[Evento_E0_2026_07_08_Grid_Stress_IA\|Grid IA]] | E0 | V02 | 4 | 4,80 | → | 1 | 22,56 | 19,20 | −3,36 |
| [[Evento_E0_2026_08_16_Japon_Carry_Trade_y_Liquidez_Septiembre\|Japón / liquidez]] | E0 | V01 | 3 | 4,60 | → | 1 | 13,80 | 13,80 | 0,00 |
| [[Evento_E0_2026_09_19_Visita_Xi_EEUU\|EE. UU.–China / ejecución]] | E0 | V06 | 2 | 3,60 | → | 1 | 7,20 | 7,20 | 0,00 |
| [[Evento_E0_2026_09_26_Deuda_Francesa_y_Fragmentacion_Europea\|Deuda francesa]] | E0 | V01 | 3 | 4,30 | → | 1 | 12,90 | 12,90 | 0,00 |
| [[Evento_E0_2026_09_26_Gas_Europeo_Invierno\|Gas europeo / invierno]] | E0 | V02 | 3 | 4,00 | → | 1 | 12,00 | 12,00 | 0,00 |
| [[Evento_E0_2026_10_16_China_Controles_Exportacion_Tecnologica\|Registro tecnológico chino]] | E0 | V04 | 2 | 3,50 | → | 1 | 7,00 | 7,00 | 0,00 |
| [[Evento_E0_2026_11_11_NVIDIA_Sucesion_y_Continuidad_Operativa\|NVIDIA / sucesión]] | E0 | V03 | 1 | 2,90 | ↓ | 0,8 | 6,20 | 2,32 | −3,88 |
| [[Evento_E0_2026_11_19_US_Acceso_Remoto_Computo_Avanzado\|Acceso remoto a cómputo avanzado]] | E0 | V04 | 3 | 4,30 | → | 1 | 12,90 | 12,90 | 0,00 |
| [[Evento_E0_2026_11_29_Elecciones_Espana_Gobernabilidad_Fiscal\|España / gobernabilidad fiscal]] | E0 | V01 | 2 | 3,50 | → | 1 | 6,40 | 7,00 | +0,60 |
| [[Evento_E0_2026_CoWoS_Capacity\|CoWoS]] | E0 | V03 | 4 | 4,50 | → | 1 | 21,60 | 18,00 | −3,60 |
| [[Evento_E1_2026_06_15_Lloyds_War_Risk_Ormuz_BabelMandeb\|Riesgo marítimo]] | E1 | V02 | 4 | 4,80 | → | 1 | 18,40 | 19,20 | +0,80 |
| [[Evento_E1_2026_07_24_US_Tariff_Stack\|Tariff Stack]] | E1 | V04 | 4 | 4,10 | → | 1 | 16,40 | 16,40 | 0,00 |
| [[Evento_E1_2026_11_05_Ajuste_Valoraciones_IA_y_Transmision_Financiera\|Valoraciones IA / transmisión financiera]] | E1 | V01 | 3 | 4,80 | → | 1 | 14,40 | 14,40 | 0,00 |
| [[Evento_E0_2026_11_24_UE_Salvaguarda_Hibridos\|Salvaguarda UE sobre híbridos]] | E0 | V04 | 2 | 3,30 | → | 1 | Alta | 6,60 | +6,60 |

### Pesos y calibración aplicados

| Ficha | Peso W47 | Peso W48 | Motivo |
| --- | --- | --- | --- |
| Grid IA | 4,70 | 4,80 | Exposición del cuello de conexión en varias jurisdicciones |
| NVIDIA / sucesión | 3,10 | 2,90 | Menor persistencia esperada tras el fin de la interinidad |
| España / gobernabilidad fiscal | 3,20 | 3,50 | Transmisión concreta a ejecución y senda de gasto |
| Riesgo marítimo | 4,60 | 4,80 | Persistencia de la fricción en corredores y restricciones de sustitución |

Grid y CoWoS pasan a tendencia neutra. C55 pasa a presión 1 y tendencia descendente, con carga de 2,32. C34 entra con presión 2, peso 3,30, tendencia neutra y carga de 6,60 en V04. V05 sigue como vector secundario.

## Lectura y próximos contrastes por vector

| Vector | Carga W47 | Carga W48 | Δ |
| --- | --- | --- | --- |
| [[VECTOR_01_Arquitectura_monetaria_global\|V01]] | 47,50 | 48,10 | +0,60 |
| [[VECTOR_02_Energia_y_nodos_geoeconomicos\|V02]] | 52,96 | 50,40 | −2,56 |
| [[VECTOR_03_Semiconductores_y_soberania_tecnologica\|V03]] | 27,80 | 20,32 | −7,48 |
| [[VECTOR_04_Reconfiguracion_del_comercio_global\|V04]] | 36,30 | 42,90 | +6,60 |
| [[VECTOR_05_Transformacion_industrial_y_demografia\|V05]] | 0,00 | 0,00 | 0,00 |
| [[VECTOR_06_Orden_geopolitico_y_esferas_de_influencia\|V06]] | 7,20 | 7,20 | 0,00 |
| **Total** | **171,76** | **168,92** | **−2,84** |

| Vector | Lectura al corte | Prueba próxima |
| --- | --- | --- |
| V01 · Liquidez y financiación | Compras netas japonesas de 423.500 millones de JPY en la semana 15–21 nov. El TEC10 francés cede. España tendrá que conectar gobernabilidad y respuesta fiscal. | Diferencial cubierto y flujos institucionales japoneses. Diferencial y financiación bancaria francesa. Resultado electoral, mayorías y decisiones presupuestarias. |
| V02 · Energía y red | Grid conserva presión 4 y pasa a tendencia neutra. C14 sigue dentro de Grid. Los incidentes de Ormuz, el aseguramiento y la disponibilidad de gas describen canales distintos. | Permisos, MW y plazos o despacho comprobados. JMIC y primas comparables por corredor. Inventario, flujos y clima por mercado gasista. |
| V03 · Semiconductores | CoWoS conserva presión 4 y pasa a tendencia neutra. C55 queda en E0 residual tras la reincorporación de Huang. | Empaquetado cualificado y entregas por producto. Verificar continuidad de NVIDIA por cliente o producto y las consecuencias operativas de la investigación. |
| V04 · Comercio | C34 incorpora la salvaguarda europea. BIS y el registro chino siguen como mecanismos separados. C27 y los expedientes USTR quedan en observación por instrumento. | Cuota y utilización por origen. Licencias y contratos de acceso remoto. Catálogo chino, y acto final y cobro por partida en los nuevos procedimientos. |
| V05 · Industria y renta | Observatorios industriales vigentes, con C34 como posible transmisión secundaria. Las series de salarios describen diferencias territoriales y de composición. | Producción y productividad por tarea, encadenadas con salarios y renta disponible. Utilización y ajuste industrial atribuibles a la cuota. |
| V06 · Ejecución soberana | La primera reunión agrícola de C59 ya ocurrió. El diálogo específico sobre IA sigue pendiente de prueba propia. | Acto de aplicación, licencias y comercio atribuible. Contrastar la ventana de diálogo IA y la continuidad bilateral. |

La auditoría conserva 24 condiciones formales de evento, 25 condiciones de vector y ocho seguimientos cualitativos. Las fichas registran requisitos que se comprobaron y los que siguen pendientes, con C34 como seguimiento prospectivo adicional. Las dos condiciones vectoriales activas en dimensión jurídica exigen comprobar por separado la ejecución y el efecto.

## Seguimiento afinado al cierre

- **Deuda francesa.** La AFT confirmó que la subasta opcional de OAT de diciembre no se celebrará. La ficha sigue el diferencial homogéneo OAT–Bund y la financiación bancaria hasta la siguiente emisión confirmada. [AFT, aviso del 27-nov](https://www.aft.gouv.fr/fr/publications/communiques-presse/27112026-mise-jour-calendrier-dadjudication).
- **EE. UU.–China.** Se incorpora al seguimiento C1 la primera reunión agrícola de C59, ya resuelta en el radar. [USTR, 25-nov](https://ustr.gov/about/policy-offices/press-office/press-releases/2026/november/readout-first-meeting-agricultural-working-group-under-framework-us-china-board-trade).
- **Tariff Stack.** Se añaden los procedimientos USTR sobre capacidad industrial y sobre azúcar y aeronaves de Brasil. Los plazos están en el radar y el efecto requiere acto final y evidencia comercial. [USTR, capacidad industrial](https://ustr.gov/about/policy-offices/press-office/press-releases/2026/november/ustr-makes-determinations-and-proposes-actions-14-section-301-investigations-relating-structural) · [USTR, Brasil](https://ustr.gov/about/policy-offices/press-office/press-releases/2026/november/ustr-invites-public-comment-proposed-modifications-section-301-action-regarding-brazils-unreasonable).
- **C34.** Quedaron localizados los artículos de vigencia, gestión y certificación y los números de orden del anexo II. La primera prueba material será la utilización por origen y periodo. [Reglamento publicado](https://www.boe.es/buscar/doc.php?id=DOUE-L-2026-81826).

**Candidatas a revisión en el siguiente corte.** C55 podrá pasar a V03 si se corrobora continuidad operativa y la investigación puede seguirse sin ficha autónoma. El registro tecnológico previo chino podrá pasar a V04 si la prueba remanente es esperar el catálogo y no aparece fricción propia de expedientes o transferencias.

## Radar

Balance de abiertos: 34 − 2 vencidos + 17 entradas = 49. Las 76 resoluciones incluyen los dos vencimientos y una reunión agrícola recuperada ya celebrada. Prioridades: 1 de régimen, 0 críticos, 39 elevados y 9 latentes. Confirmación: 28 confirmados, 3 anunciados, 7 provisionales y 11 recurrencias oficiales. Detalle de fechas, fuentes y observables en [[Radar_Eventos_2026_11|Radar W48]].

## Tesis y estado del cierre

Las seis formulaciones de W48 están aprobadas y aplicadas. Los grados de soporte se conservan y cada ficha actualiza su formulación, contraste y prueba operativa. Véase el [[TESIS_00_Indice|índice de tesis]].

| Tesis | Soporte W48 | Estado | Alcance vigente | Prueba siguiente |
| --- | --- | --- | --- | --- |
| [[TESIS_01_Dominancia_Fiscal]] | Moderado | Vigente | Restricción fiscal y ejecución presupuestaria. Dominancia monetaria condicionada a una reacción atribuible. | Coste, financiación y ejecución presupuestaria. Reacción monetaria atribuible. |
| [[TESIS_02_Frictionless_Stabilization]] | Moderado-alto | Vigente | Coerción selectiva documentada. Estabilización material por sector y coordinación de mercados en validación. | Acto, licencias, cuota utilizada y entregas por instrumento, origen y periodo. |
| [[TESIS_03_Captura_de_Renta]] | Moderado | Vigente | Contexto residencial, distributivo y territorial. Atribución fiscal e intergeneracional por hogar en validación. | Renta real, vivienda y ahorro por hogar. Productividad y distribución de las ganancias. |
| [[TESIS_04_Multipolaridad_Logistica]] | Moderado-alto | Vigente | Vulnerabilidad y coste de continuidad. Reasignación de flujos persistente en validación. | Entrega, prima y coste por corredor. Cuota trasladada a alternativas. |
| [[TESIS_05_Tokenizacion_del_Colateral]] | Moderado | En validación | Elegibilidad DLT decidida y condicionada. Uso recurrente, ahorro y demanda neta en validación. | Requisitos, primera movilización, recurrencia y coste total comparable. |
| [[TESIS_06_IA_como_silicio_y_energia]] | Alto (dependencia física) | Vigente | Alto para dependencia física. Interdependencia financiera concreta con soporte moderado. Cuello marginal y retorno por validar. | Capacidad y entregas, cobros y garantías, utilización y reposición por contraparte. |

El corte es el sábado 28 de noviembre a las 18:47:15 de Madrid. El domingo 29 es la fecha nominal del precierre. El informe y las vistas del sistema reflejan los hechos del corte.

W48 aprobada para publicación en GitHub.

La W47 queda en [[ACTUALIZACION_SEMANAL_231_2026_11_22|el archivo de actualizaciones semanales]]. Se conservan sus fechas de aprobación y publicación.

Publicación anterior verificada de precierre y tesis W47. [Informe publicado](https://github.com/lgarvia/sistema-231-macro/commit/fdfac9d4d16795858860f1f8cf93b65e5d747f8c) · [Tesis publicadas](https://github.com/lgarvia/sistema-231-macro/commit/75b3fbe6803f50a78482063b822ad147fb19fe99).

[[VECTOR_00_Indice|Inventario y vectores]] · [[SALUD_DEL_SISTEMA|Salud]] · [[MAPA_TRANSMISIONES|Mapa]] · [[TESIS_00_Indice|Tesis]] · [[Radar_Eventos_2026_11|Radar]].
