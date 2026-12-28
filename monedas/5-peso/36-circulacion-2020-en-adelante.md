---
serie: "36"
nombre: "Emisiones de circulación 2020 en adelante"
sistema: "peso"
anios: "2020–hoy"
denominaciones: ["1 peso", "2 pesos", "5 pesos", "10 pesos"]
metal: "acero electrodepositado (cobre, latón o níquel) y alpaca (10 pesos)"
km: ["KM 186", "KM 187", "KM 188", "KM 189"]
estado: en investigación
sesiones: [i1 2026-12-28]
ultima_actualizacion: "2026-12-28"
---

# Emisiones de circulación del peso, 2020 en adelante

## Resumen
Desde 2020 la Argentina no creó ninguna moneda de circulación nueva: las únicas que siguieron saliendo fueron las de la línea "Árboles" (1, 2, 5 y 10 pesos, serie 35), y lo que esta serie releva es su último tramo y el final de la acuñación de monedas corrientes. Hay piezas de $1, $5 y $10 con fecha 2020 en el comercio; no apareció ninguna con fecha 2021 o posterior. Los informes del Banco Central muestran que las monedas en circulación crecieron hasta 2022 y después quedaron congeladas: 9.738,7 millones de piezas por $8.982,8 millones a fines de 2022, 2023, 2024 y 2025. La prensa ubica el freno de la fabricación en marzo de 2022 (o en 2021, según otra nota). En 2025 las existencias de monedas del BCRA cayeron casi a cero; en 2024 se había anunciado una subasta de monedas por su metal, y es posible (supuesto) que esa caída sea su consecuencia. La Casa de Moneda fue intervenida y reducida (Decretos 295 y 442/2025), aunque conserva la fabricación de dinero circulante. Ninguna fuente oficial leída da tiradas por denominación y año.

---

# Parte 1 · Base de datos (andamio de trabajo)

Cada dato con su fuente `[F-####]` y su confianza: `confirmado` · `probable` · `a confirmar` · `supuesto` (explicando en qué se apoya). Ver `PROTOCOLO.md` §6.1. Los datos de diseño, normas de creación y ficha técnica de las cuatro monedas están en la serie 35 (`monedas/5-peso/35-arboles-2017-2019.md`) y no se repiten acá.

## Normativa
- No se encontró ninguna comunicación del BCRA de 2020 a 2026 que cree una moneda de circulación nueva, cambie el metal o el diseño de las existentes o retire de curso legal alguna moneda del peso (incluidos los centavos) [constancia: búsquedas de los agentes de nivel 1 y de la ronda 2 en bcra.gob.ar, Boletín Oficial y argentina.gob.ar; no se leyeron las "A" 8132 y 8439 completas].
- El texto ordenado "Circulación monetaria" vigente al 23/12/2026 (versión 18a, última comunicación incorporada "A" 8530) mantiene en su tabla de monedas (punto 1.3.1, de la "A" 8132 del 14/11/2024) las cuatro monedas Árboles y también los centavos [F-0489] · confirmado. Que la tabla no tenga ningún tipo posterior a 2018 surge de las lecturas por resumen hechas para las series 30 a 35 [F-0489] · probable (ninguna lectura lo dijo de forma expresa).
- La "A" 7572 (05/08/2022) actualizó la circular sin agregar monedas nuevas; mantiene el $1 de acero [F-0925] · confirmado (serie 35).
- En junio de 2022 hubo una propuesta (proyecto legislativo, según los títulos) para sacar de circulación las monedas de menos de $5 y redondear los precios: Diario de Cuyo (02/06/2022) y Perfil [pista: solo títulos vistos en resultados, no leídos] · a confirmar. No apareció ninguna norma que la convirtiera en ley [constancia].
- Casa de Moneda: el Decreto 295/2025 (29/04/2025, BO 30/04/2025; firman Milei y Caputo) prorrogó por 120 días la intervención de la sociedad, a cargo de Pedro Daniel Cavagnaro, y ratificó su estatuto del 20/12/2024 como sociedad anónima unipersonal; nombra la fabricación de dinero circulante como su actividad principal [F-1376] · confirmado (agente de la ronda 2, por resumen). Ver `temas/casa-de-moneda.md`.
- El Decreto 442/2025 (30/06/2025, BO del 01/07/2025; firman Milei, Francos y Caputo) sustituyó el artículo 1 de la Ley 21.622: la Casa de Moneda conserva la fabricación de dinero circulante y especies valoradas que le requiera el Estado, la asistencia en el atesoramiento, destrucción y disposición final de residuos de dinero circulante y la realización de toda clase de impresos para entidades públicas o privadas y estados extranjeros [F-1375] · confirmado (por resumen; inciso c y "residuos" según el auditor). Según iProfesional, pasaron a ARCA los instrumentos fiscales, al RENAPER los pasaportes y a ARSAT la billetera virtual [F-1381] · probable.
- El Decreto 964/2024 (BO del 31/10/2024) trata también de la Casa de Moneda; no se pudo leer (SERVER_ERROR en argentina.gob.ar; el aviso del BO 316280 apareció en búsquedas pero no se abrió) [`pendientes-chrome.md` #366] · a confirmar su contenido.

## Contexto histórico y económico
- Con la inflación, las monedas dejaron de usarse en la vida diaria: en 2023, kioscos y comercios de Buenos Aires no aceptaban las de $1 ni los centavos, cajeros que llevaban unos tres años sin monedas quedaban debiendo el vuelto y un banco le dijo a un vendedor de lotería que ya no se emitían [F-1383] · probable (testimonios recogidos por El Cronista, 28/07/2023, por resumen).
- En enero de 2024 El Cronista tituló "la muerte de las monedas": no alcanzaban "ni para un caramelo"; Damián Di Pace (consultora Focus Market) dijo que ya no tenían ningún valor y sugirió monedas de $100, aunque advirtió que acuñarlas costaría más que su valor nominal [F-1379] · probable (opinión, no proyecto).
- En marzo de 2024 Diario UNO (Mendoza) contaba que las monedas habían desaparecido de almacenes y estaciones de servicio, que el cambio se reemplazaba por fichas o pagos con QR y que circulaban compradores que las juntaban para fundir [F-1380] · probable.
- Al 27/02/2020 circulaban 138,3 millones de monedas de $5, más de 87 millones de ellas puestas en circulación desde agosto de 2019, al retirarse el billete de $5 [F-1353] · confirmado (serie 35).
- Ya en 2020 fabricar un peso costaba más que un peso [F-0977] y en 2021 un $10 costaba unos $15 [F-0975] · probable (serie 35).
- Después de 2022 las únicas monedas nuevas del BCRA fueron conmemorativas de plata y oro acuñadas en el exterior: 2.500 de plata por los 40 años de la democracia, acuñadas por la Mennica Polska (Resolución 210/23) [F-1372], y las de la Copa Mundial de la FIFA 2026, acuñadas por la ceca española (Resolución 29/25; difusión por la "A" 8348 del 28/10/2025) [F-1374] · confirmado. Pertenecen a la serie 44.

## Diseño y grabadores
- Las piezas con fecha 2020 son las mismas de la línea Árboles (jacarandá, palo borracho, arrayán y caldén), con el año en el reverso [F-1319, F-1321, F-1322] · probable para el $5 (dos comercios, solo títulos), a confirmar para el $1 y el $10 (un comercio cada uno) (ver serie 35 para el diseño; KM 186 a 189 como referencia cruzada).
- No apareció ningún cambio de diseño, leyenda o metal en las piezas posteriores a 2019 [constancia: agentes de nivel 1, 2, 3 y 4].

## Ficha técnica
| Atributo | Valor | Fuente | Confianza |
|---|---|---|---|
| Peso, composición, diámetro, espesor, canto, eje | Los de la serie 35 para cada valor | F-0956, F-0939, F-0489 | supuesto para las piezas de 2020 (ninguna fuente da fichas separadas por año) |
| Composición del $1 2020 | "Copper Plated Steel" (acero con baño de cobre) | F-1322 | probable (ficha de eBay abierta) |
| Ceca | Casa de Moneda (Buenos Aires) para las cuatro denominaciones | F-1334, F-1303, F-1335, F-1304 | supuesto para 2020 (las fichas del BCRA son de 2017–2018) |
| Grabador | Sin dato | — | — |

## Acuñación y tiradas
| Año | $1 | $2 | $5 | $10 | Fuente | Confianza | Nota |
|---|---|---|---|---|---|---|---|
| 2020 | visto (un aviso de eBay, ficha abierta) | no visto | visto (títulos de dos comercios) | visto (un comercio) | F-1322, F-1321, F-1384, F-1319 | probable el $5; a confirmar el $1 y el $10 (una sola fuente comercial cada uno) | Sin tirada oficial. Catálogos: $1 y $5 2017–2020 y $10 2018–2020 [F-1328, F-1387] (pista); Foronum da el $10 2020 sin tirada y como "Scarce" [F-1342] (pista) |
| 2021 | no visto | no visto | no visto | no visto | — | constancia | El "10 pesos 2021" de los catálogos es la conmemorativa de oro del Mundial de Qatar [F-1385] |
| 2022 en adelante | no visto | no visto | no visto | no visto | — | constancia | — |

- Ninguna fuente oficial leída da cantidades acuñadas, contratadas o puestas en circulación por denominación y año desde 2020: Informes al Congreso 2020, 2022, 2023, 2024 y 2025 [F-1351, F-1356, F-1372, F-1373, F-1374] · constancia. El Informe 2021 sigue sin aparecer y la memoria de la Casa de Moneda 2020 está bloqueada por robots (`pendientes-chrome.md` #357, #358).
- Monedas en circulación (todas las denominaciones y fechas), según los Informes al Congreso:
  - 31/12/2020: 9.388,6 millones de piezas (+4,4 % en el año) por $6.939,7 millones [F-1351] · confirmado (serie 35).
  - 31/12/2022: 9.738,7 millones por $8.982,8 millones (+0,3 % en unidades); en 2022 se emitieron 29,4 millones de monedas de distintas denominaciones [F-1356] · confirmado (serie 35).
  - 31/12/2023: 9.738,7 millones por $8.982,8 millones, variación interanual 0,0 % en unidades y en pesos (cuadro de la p. 65) [F-1372] · confirmado (leído por la sesión principal, por resumen).
  - 31/12/2024: 9.738,7 millones por $8.982,9 millones, variación 0,0 % (cuadro de la p. 75) [F-1373] · confirmado (agente de la ronda 2, por resumen).
  - 31/12/2025: 9.738,7 millones por $8.982,8 millones, variación 0 (cuadro 7.1.1, p. 68); el texto de la p. 66 habla de monedas "por el equivalente a $9 mil millones" [F-1374] · confirmado (leído por la sesión principal, por resumen). Las notas a los estados contables dan "monedas en circulación" por 8.982.903 (2025) y 8.982.864 (2024), en miles de pesos (8.982.864 miles = $8.982,9 millones del cuadro) [F-1374, F-1373] · confirmado.
- Bloomberg Línea (30/10/2024): circulaban 9.738,6 millones de monedas por $8.982 millones y la cifra "permanece intacta desde abril de 2022" [F-1377] · probable (coincide con los Informes).
- Desglose por denominación a fines de 2023, según El Cronista con datos del BCRA (05/01/2024): $10, 199,8 millones; $5, 401 millones; $2, 1.025,1 millones; $1, 1.964,3 millones; 50 c, 747,5 millones; 25 c, 1.008,7 millones; 10 c, 2.713,4 millones; 5 c, 1.272,5 millones; 1 c, 406,3 millones; total 9.738,6 millones [F-1379] · probable (prensa que cita al BCRA; los parciales suman 9.738,6 millones y, por su valor facial, unos $8.982 millones, igual que el Informe: cálculo propio). Los $1 y $2 incluyen las bimetálicas; los $5 y $10 son, en la práctica, el arrayán y el caldén (ver Supuestos).
- Comparación con octubre de 2021: 9.663 millones de monedas en circulación, con 379 millones de $5 (+52 % en 2021) y 147 millones de $10 (+75 %); hacía más de un año que la Casa de Moneda no emitía fracciones de peso [F-0975] · probable (series 30 y 35).
- Existencias de monedas en el BCRA: 366,3 millones por $1.475,5 millones (fines de 2020) [F-1351]; 139,9 millones por $279,7 millones a fines de 2023 y de 2024 [F-1372, F-1373]; 0,07 millones por $0,09 millones a fines de 2025 (cuadro 7.1.4: 0,1 y 0,1) [F-1374] · confirmado (por resumen). Para fines de 2022 el Informe 2022 da 179,9 millones en el texto y 139,9 millones en el cuadro [F-1356] (ver Discrepancias).
- Cuentas de orden (en miles de pesos, presumiblemente): cospeles para acuñación, $46.278 (2021) y $10.039 (2022) [F-1356]; "papel y cospeles para acuñar", 10.040 (2024) y 21.863 (2023, reexpresado en moneda de 2024) [F-1373]; cospeles para acuñar moneda, 43 (2025) y 13.207 (2024, reexpresado en moneda de 2025) [F-1374]; "papel y billetes y monedas de viejas líneas a destruir", 9.200.002 (2025) frente a 123.082.286 (2024, reexpresado) [F-1374] · confirmado (por resumen; no separa monedas de billetes).
- Fecha del fin de la acuñación:
  - iProfesional (11/09/2022): la fabricación de monedas de pesos "se ha frenado por completo" desde marzo de 2022, según datos del BCRA [F-1339] · probable (releída en esta sesión por un agente).
  - Diario UNO (03/03/2024): el BCRA "decidió no acuñar ni una sola más" por lo menos desde marzo de 2021 [F-1380] · a confirmar (fuente única, sin documento citado; ver Discrepancias).
  - El Cronista (28/07/2023): el BCRA había dejado de acuñar monedas más de un año antes [F-1383] · probable.
  - Bloomberg Línea (30/10/2024): la Casa de Moneda "hace meses que dejó de producirlas" (se refiere a monedas) [F-1377] · probable.

## Circulación, retiro, desmonetización y fundiciones
- Las cuatro monedas siguen con curso legal a fines de 2026 [F-0489] · confirmado.
- Subasta de 2022: el BCRA llamó a subastar por el Banco Ciudad (subasta n.º 2848, prevista para el 02/11/2022) 962 toneladas de monedas, con una base de $522 millones (unos US$3,4 millones) [F-1378] · probable; después la dio de baja [F-1377, F-1380] · probable (dos medios). Diario UNO habla de "casi una tonelada" [F-1380] (ver Discrepancias).
- Subasta de 2024: después de rescindir contratos con la Casa de Moneda, el BCRA anunció la venta por el valor del metal de unos 1.500 tambores de unas 100.000 monedas cada uno, por el Banco Ciudad, el 21/11/2024; un lote era de 10 tambores con 1.000.000 de monedas de $2, base $43.900.000 [F-1377] · probable (la base, a confirmar: ver Discrepancias). El Heraldo y Análisis Digital (mismo texto) hablan de 163 lotes y de tambores con monedas de distintos valores y cospeles, y dan una base de $4.390.000 por lote, igual que El Cronista; un lote de 1.000.000 de monedas pesaría 7.200 kg [F-1388, F-1389, F-1390] · a confirmar (leídas solo por el auditor, por resumen). Las monedas de $2 no se desmonetizaban, pero el pliego exigía deformarlas; la nota dice que las monedas de acero electrodepositado (las Árboles) prácticamente no tienen valor metálico y las bimetálicas de $2 sí [F-1377] · probable. No se encontró el resultado de la subasta [constancia].
- Fundir monedas está penado por el artículo 283 del Código Penal, recuerdan Bloomberg Línea en 2022 y 2024 [F-1378, F-1377] · probable.
- Compra informal por kilo: en 2023 se ofrecían $400 por kilo en Mercado Libre (mínimo de más de 10 kg) y $500 en un video; un comprador pagaba más del doble del valor facial en los comercios; destino, la fundición [F-1383] · probable. En enero de 2024: de $400 a $2.800 por kilo en internet; las fundiciones pagaban de $4.500 a $5.500 por kilo de cobre [F-1379] · probable. En marzo de 2024, según Clarín citado por Diario UNO, se pagaba por pieza $11 (25 y 50 c), $12 ($1), $13 ($2) y $16 ($10), con un mínimo de 500 monedas, y un depósito de chatarra de El Palomar pagaba desde $5.100 por kilo con un mínimo de 100 kg [F-1380] · probable.
- En 2021 iProfesional advertía que las de $10, de alpaca, todavía no convenía fundirlas [F-0975] · probable (serie 35).

## Rareza real y supervivencia
- Sin tiradas, no hay base para medir rareza. Las piezas de 2020 aparecen poco en el comercio: un $1 (eBay), títulos de $5 y un $10 [F-1322, F-1321, F-1384, F-1319] · a confirmar (pocas fuentes comerciales). Foronum califica el $10 2020 como "Scarce" sin dar tirada [F-1342] · a confirmar (catálogo, solo pista).
- No apareció ninguna pieza de circulación de 2020 en adelante graduada por PCGS o NGC [constancia: agente de nivel 3; no se abrieron los censos].

## Por año
### 2020
- $1 jacarandá 2020: ficha de eBay (vendedor GusWorldCoinsAndNotes) con año 2020, "Copper Plated Steel", KM 186, sin circular, a US$2,80 en venta fija, más de 10 disponibles, actualizada el 12/11/2026 [F-1322] · a confirmar (un solo aviso).
- $5 arrayán 2020: títulos de Filnumandina y latinafy [F-1321, F-1384] · probable (latinafy no abrió).
- $10 caldén 2020: Filnumandina, en un lote "2018 2019 2020" [F-1319] · a confirmar (un solo comercio).
- $2 palo borracho 2020: no visto en comercios ni catálogos (los títulos de catálogo del $2 solo dicen 2018) [F-1387] · constancia.
- Circulación: +4,4 % en el año, hasta 9.388,6 millones de piezas [F-1351] · confirmado.

### 2021
- No apareció ninguna moneda de circulación con fecha 2021 [constancia]. El "10 pesos 2021" de catálogos y subastas es la moneda de oro proof del Mundial de Qatar 2022 (ceca de Madrid, KM 193), de la que un ejemplar NGC PF69 UC se vendió en US$1.140 en Sedwick 34, lote 949, en noviembre de 2023 [F-1385] · probable (serie 44).
- Las monedas en circulación pasaron de 9.388,6 millones (fines de 2020) a 9.663 millones en octubre de 2021 [F-1351, F-0975 · probable] y a unos 9.709,3 millones a fines de 2021 (9.738,7 millones menos los 29,4 millones de 2022) [F-1356] · supuesto (cálculo propio; el Informe 2021 no se leyó).
- 23/09/2021: notas virales sobre "monedas de $1 con error" que no valen nada: hablan del $1 de 1995 acuñado en Inglaterra con "PROVINGIAS"; la numismática Silvina Masalles dijo que "hay 56 millones" de esa serie [F-1386] · probable (como dicho de prensa; es de la serie 33).

### 2022
- En 2022 se emitieron 29,4 millones de monedas [F-1356]; la fabricación se frenó en marzo [F-1339 · probable]; la circulación no cambió desde abril [F-1377 · probable].
- Octubre–noviembre: subasta de 962 toneladas, dada de baja [F-1378, F-1377] · probable.

### 2023–2025
- Circulación congelada en 9.738,7 millones de piezas [F-1372, F-1373, F-1374] · confirmado.
- 2024: anuncio de la subasta de 1.500 tambores (21/11/2024) [F-1377] · probable; rescisión parcial de contratos de billetes con la Casa de Moneda en octubre [F-1375] · confirmado (por resumen).
- 2025: las existencias de monedas del BCRA bajan de 139,9 millones a 0,07 millones [F-1373, F-1374] · confirmado; Decretos 295/2025 y 442/2025 sobre la Casa de Moneda [F-1376, F-1375] · confirmado.

## Variantes y errores
| Variante | Cómo se identifica | Documentada por | Estado |
|---|---|---|---|
| (ninguna) | No apareció ningún error ni variante de las piezas de 2020 en adelante en foros, Reddit, notas virales ni comercios | agente de nivel 4 [constancia] | — |

- Las notas virales de errores de $1 y $2 que circularon en 2021–2025 son de otras monedas: el $1 "PROVINGIAS" de 1995 [F-1386] y el $2 bimetálico de 2011 [F-1369, F-1370] · constancia.

## Falsificaciones conocidas
- No se encontró ninguna falsificación de las monedas de circulación de 2020 en adelante [constancia: agente de nivel 4; solo aparecieron billetes falsos y monedas mexicanas].

## Personajes
- Augusto Ardiles, ex director de la Casa de Moneda (2019–2020): ante la subasta de 2022 escribió en redes "Ya ni siquiera ellos creen en el peso" [F-1378] · probable.
- Pablo Blanco, senador nacional (UCR): en 2022 dijo que las monedas de menos de $5 "se venden en la informalidad" [F-1378] · probable.
- Damián Di Pace, director de la consultora Focus Market: en 2024, las monedas "ya no tienen ningún valor" [F-1379] · probable.
- Federico Sturzenegger, ministro de Desregulación: la Casa de Moneda "perdió hace tiempo su función esencial" (2025) [F-1381] · probable.
- Pedro Daniel Cavagnaro, interventor de la Casa de Moneda (prorrogado por el Decreto 295/2025) [F-1376] · confirmado.
- Javier Milei, Guillermo Francos y Luis Caputo, firmantes del Decreto 442/2025 [F-1375] · confirmado.
- Silvina Masalles, numismática citada en la nota viral de 2021 [F-1386] · probable.
- Periodistas: Tomás Carrió (Bloomberg Línea, 2022 y 2024) [F-1378, F-1377], Enrique Pizarro (El Cronista, 2024) [F-1379], Julián Gorodischer (El Cronista, 2023) [F-1383], Pablo González (Diario UNO, 2024) [F-1380], Matías Miguens (Chequeado, 2024) [F-1382].

## Fabricación
- Ceca: la Casa de Moneda, como en 2017–2019 [F-1334, F-1303, F-1335, F-1304] · supuesto para 2020 (no hay ficha por año).
- En 2022 el BCRA seguía contratando a la Casa de Moneda las cantidades estimadas para la demanda [F-1356] · confirmado (serie 35).
- Octubre de 2024: el gobierno anunció la reestructuración de la Casa de Moneda; Chequeado solo menciona la acuñación como una capacidad general, sin cifras [F-1382] · probable. El BCRA rescindió parcialmente en octubre de 2024 (notificación del 25/10/2024) los contratos de billetes [F-1375] · confirmado (por resumen); que esos contratos fueran más del 90 % de los ingresos de la sociedad a diciembre de 2023 lo dio la lectura de un agente y el auditor no lo encontró [F-1375] · a confirmar.
- El Decreto 442/2025 dice que la sociedad tenía dos establecimientos industriales con grandes costos operativos [F-1375] · probable (por resumen; la extracción agrega que ninguno tenía procesos integrales).
- Cospeles en las cuentas de orden del BCRA: ver Acuñación y tiradas [F-1356, F-1373, F-1374] · confirmado; su lectura, en Supuestos.
- No se encontraron licitaciones de cospeles ni de monedas terminadas en el exterior posteriores a 2019 [constancia: agente de nivel 1; un aviso de 2025 del BO resultó ser de mesas de recuento y lockers].

## La voz de la época (prensa, debates, testimonios)
- 2023, Buenos Aires: el kiosco "Buena Onda" no aceptaba $1 ni 25 y 50 centavos porque "ya no tienen valor"; Melanie, cajera de un Wok Exprés, llevaba unos tres años sin monedas; Alexis Pérez, de un Rapipago, compraba unos $1.000 en monedas por mes; Melina, moza del bar London City, las guardaba en una lata (unos $200); el kiosquero Guillermo dejó de aceptarlas en la máquina de café en la pandemia y los clientes ya no preguntan [F-1383] · probable (citas por resumen del lector).
- 2024: "No están ni en los almacenes. Ni en las estaciones de servicio" (Diario UNO); el cambio se daba en fichas o QR; apodos que recoge la nota: "plata chica", "bicolor" (las bimetálicas) y "crupo" (cuproníquel); una compradora, Brenda, explicaba que buscan "hacer cantidad" antes de llevarlas [F-1380] · probable.
- 2022: Ardiles y Blanco ante la subasta de las 962 toneladas [F-1378] · probable.

## Vida posterior (existencias guardadas, ventas oficiales, tesoros, colecciones célebres)
- Las existencias del BCRA, de 366,3 millones de monedas en 2020, quedaron en 139,9 millones de 2022 a 2024 y casi desaparecieron en 2025 [F-1351, F-1372, F-1373, F-1374] · confirmado. Ver Supuestos sobre su composición y destino.

## Historias y curiosidades
- Bloomberg Línea (14/09/2022) tituló que la Casa de Moneda no acuñaba monedas pero se preparaba para Qatar comprando 1.700 camisetas de la Selección [pista: solo título, no leído].

## Observaciones de mercado
- $1 2020 sin circular: US$2,80 en venta fija en eBay.de, noviembre de 2026 (no es venta realizada) [F-1322] · probable.
- Sets "2017-2020" de $1, $5 y $10 en eBay y hobbyofkings, que no sirven para fechar piezas [F-1387] · constancia.

## Graduación: puntos de desgaste y problemas típicos
- Ninguna fuente describe el desgaste de las piezas de 2020 [constancia: agente de nivel 4]. Vale el supuesto de la serie 35: en el acero con baño se perdería primero el baño en los puntos altos (copa del árbol, flor, leyendas y gráfila) y el $1 cobrizo tendería a oscurecerse; el $10 de alpaca maciza se gastaría como una moneda homogénea. · supuesto

## Discrepancias
- Fecha del fin de la acuñación: marzo de 2022 (iProfesional, 11/09/2022) [F-1339] frente a "por lo menos desde marzo de 2021" (Diario UNO, 03/03/2024) [F-1380]. Las cifras favorecen 2022: en 2022 todavía se emitieron 29,4 millones de monedas [F-1356], la circulación no cambia desde abril de 2022 [F-1377], en 2021 creció unos 321 millones (cálculo propio) y en ese año los $5 aumentaron un 52 % y los $10 un 75 % [F-0975]. Como la emisión puede salir de existencias sin acuñación nueva (ver Supuestos), no se descarta del todo la versión de 2021.
- Subasta de 2022: 962 toneladas (Bloomberg Línea) [F-1378] frente a "casi una tonelada" (Diario UNO) [F-1380].
- Valor de las monedas en circulación en octubre de 2022: "más de $7.177 millones" según Bloomberg Línea [F-1378] frente a $8.982,8 millones a fines de 2022 en el Informe [F-1356] y $8.982 millones en la nota de 2024 [F-1377]. Sin explicación.
- Subasta de 2024: base del lote de 10 tambores de $43.900.000 (Bloomberg Línea) [F-1377] o $4.390.000 (El Heraldo, Análisis Digital y El Cronista) [F-1388, F-1389, F-1390]; 1.500 tambores (o "algo menos de") frente a 163 lotes de 10 tambores (1.630 tambores, unos 163 millones de monedas); solo monedas de $2 (Bloomberg Línea) o monedas de distintos valores y cospeles (El Heraldo y Análisis Digital).
- Existencias del BCRA a fines de 2022: 179,9 millones (texto) o 139,9 millones (cuadro) del Informe 2022 [F-1356]; los Informes 2023 y 2024 dan 139,9 millones por $279,7 millones [F-1372, F-1373], lo que favorece la cifra del cuadro (sigue abierta en la serie 35).

## Pistas para la próxima sesión
- Tiradas y fechas (prioridad A): Informe al Congreso 2021 (no aparece) o los estados contables 2021 (e2021estadosContables.pdf, visto en resultados); memoria de la Casa de Moneda 2020 (`pendientes-chrome.md` #357) y posteriores; folletería corporativa de la CMA 2022 (argentina.gob.ar, 2022/05) y Reporte de Sustentabilidad 2023 (casademoneda.com.ar); centralbanking.com, "Argentina suspends minting of coins"; Bloomberg Línea 14/09/2022 ("No acuña monedas pero se prepara para Qatar"); informes de la Jefatura de Gabinete 114 y 116 y pedidos de informes de Diputados 1765-D-2023 y 1607-D-2023; tramos no leídos de los Informes 2023, 2024 y 2025 (desde el carácter 200.000).
- Normas: "A" 8132 y "A" 8439 completas; texto ordenado anterior v-cirmo3 del 12/11/2024 (para comparar); Decreto 964/2024 (BO aviso 316280, 31/10/2024); Decreto 615/2025 (BO aviso 330458, 28/08/2025); El Ancasti sobre una nueva prórroga de la intervención por 120 días (fecha vista 07/12/2026, a confirmar); proyecto 3264-D-2022 y notas del 02/06/2022 (Diario de Cuyo 110275, Perfil) sobre retirar monedas de menos de $5; El Cronista "Chau monedas: una por una, cuáles y cuándo quieren sacarlas de circulación".
- Subastas: resultado de la subasta del 21/11/2024; El Observador (n5967876) y Canal 26 (30/10/2024) y El Cronista sobre los 1.500 tambores (qué denominaciones); Bloomberg Línea "Marcha atrás: el BCRA da de baja la subasta por las 962 toneladas"; relación con el "Pliego cospeles" del BCRA [F-0942].
- Mercado: fichas de MA-Shops numiscollection 200040802, 200026563 y 200043844; Mercado Libre MLAU2846192949; coinscatalog "coins-2020"; censo NGC g5p; stashofcoins 45071 (probable Qatar); buscar $2 2020 y cualquier fecha 2021+ en CGB y Catawiki.
- Prensa: iProfesional 416062 (el BCRA ordenó a la Casa de Moneda dejar de imprimir billetes), 385832 (venta de monedas por peso); Tiempo Argentino sobre el "desguace"; revistas numismáticas (IFINRA, FENyMA, CNBA, World Coin News, CoinWeek), no relevadas.
- El Museo del BCRA guardaría una donación de unas 2.800 monedas argentinas de 1813 a 2016, atribuida a Héctor Carlos Janson, según la lectura de un agente de los Informes 2024 y 2025; el auditor no la encontró (el tramo 200.000–300.000 del Informe 2024 habla de un museo con más de 27.000 piezas): buscar la página.
- Subasta de 2024: Canal 26 (30/10/2024) y el pliego del Banco Ciudad.
- Para la serie 44: Resolución 210/23 (plata, 40 años de democracia, Mennica Polska), "A" 8117 (10/10/2024, 2.500 monedas de plata), Resolución 29/25 y "A" 8348 (Mundial 2026, ceca española), $10 oro Qatar 2021 (Sedwick 34, lote 949) [F-1372, F-1373, F-1374, F-1385].

## Supuestos
- Las piezas de 2020 tienen la misma ficha técnica, ceca y diseño que las de 2017–2019. Se apoya en que ninguna norma posterior las modifica [F-0489] y en la ficha de eBay del $1 2020 ("Copper Plated Steel") [F-1322]. · supuesto
- La última fecha de las monedas de circulación sería 2020. Se apoya en que ni el comercio ni los catálogos (pista) muestran fechas posteriores [F-1328, F-1387] y en que el único "2021" es una conmemorativa [F-1385]. Como la circulación creció unos 320 millones en 2021 y otros 29,4 millones en 2022 [F-1351, F-1356], esas piezas habrían llevado fecha 2020 o anterior, o habría fechas 2021 todavía no vistas. Para resolverlo hacen falta las memorias de la Casa de Moneda 2020–2022. · supuesto
- Como desde 2017 solo se fabricaron las monedas Árboles (serie 35), el crecimiento de la circulación de 2020 a 2022 corresponde a ellas, con cualquier fecha. Se apoya en que las bimetálicas y los centavos dejaron de acuñarse antes (series 28 a 34). · supuesto
- Las existencias de monedas del BCRA de 2022 a 2024 serían en su mayoría de $2: 139,9 millones por $279,7 millones dan $1,999 por pieza (cálculo propio) [F-1372, F-1373]. El promedio solo no lo prueba (una mezcla de $1 y $5 también puede promediar $2). En 2020 el promedio era de unos $4,03 por pieza (366,3 millones por $1.475,5 millones) [F-1351], lo que indica más monedas de $5 y $10. Entre 2020 y 2022 el BCRA habría sacado a la calle buena parte de sus reservas de $1, $5 y $10. · supuesto
- La caída de las existencias a 0,07 millones en 2025 sin cambio en la circulación [F-1374] se explicaría por la subasta de 2024: unos 1.500 tambores de unas 100.000 monedas son unos 150 millones, del orden de las 139,9 millones guardadas [F-1377]. No se puede igualar sin más: según otros medios la subasta incluía monedas de distintos valores y cospeles, en 163 lotes [F-1388, F-1389]. Que las de $2 fueran bimetálicas (serie 34) y no palos borrachos se apoya en que la nota dice que solo las bimetálicas tienen valor como metal [F-1377] y en que 7.200 kg por millón de monedas dan 7,2 g por pieza [F-1388, F-1389 · a confirmar], el peso del $2 bimetálico (serie 34; cálculo del auditor). Para confirmarlo hacen falta el pliego y el resultado de la subasta. · supuesto
- Entre octubre de 2021 (379 y 147 millones [F-0975]) y fines de 2023 (401 y 199,8 millones [F-1379]), los $5 en circulación habrían crecido unos 22 millones y los $10 unos 52,8 millones (cálculo propio): 74,8 millones. En el mismo lapso la circulación total pasó de 9.663 millones [F-0975] a 9.738,7 millones [F-1356]: 75,7 millones, unos 46 millones entre octubre y diciembre de 2021 y 29,4 millones en 2022. Casi todo lo que salió a la calle desde octubre de 2021 habrían sido monedas de $5 y $10. · supuesto
- Las últimas monedas Árboles se habrían acuñado entre 2021 y comienzos de 2022 (según cuál de las dos fechas del fin de la acuñación sea la buena; ver Discrepancias). Se apoya en el crecimiento de la circulación en 2021 y en el primer trimestre de 2022 [F-1351, F-0975, F-1356, F-1377]. · supuesto
- Parte de lo emitido en 2021 y 2022 pudo salir de las existencias del BCRA, sin acuñación nueva: las existencias bajaron de 366,3 millones (2020) a 139,9 millones (2022) [F-1351, F-1356]. Por eso la emisión de 2022 no prueba que se acuñara ese año. · supuesto
- La cifra de 139,9 millones de existencias a fines de 2022 (cuadro del Informe 2022) sería la correcta, y la de 179,9 millones del texto un error, porque los Informes 2023 y 2024 repiten 139,9 millones por $279,7 millones [F-1356, F-1372, F-1373]. · supuesto
- Los cospeles de las cuentas de orden no se habrían movido de 2022 a 2024: 10.039 (2022), 10.040 (2024) y las cifras reexpresadas de 21.863 y 13.207 serían el mismo saldo nominal ajustado por inflación; recién en 2025 cae a 43 [F-1356, F-1373, F-1374]. Cálculo del auditor con índices no verificados. · supuesto
- Que la circulación quede fija en 9.738,7 millones de 2022 a 2025 no significa que no se hayan perdido, fundido o atesorado monedas: el BCRA cuenta como circulación lo que emitió y no volvió a su poder. Se apoya en la definición contable y en los testimonios de fundición y compra por kilo [F-1383, F-1379, F-1380]. · supuesto

---

# Parte 2 · Historia completa

(Texto corrido que integra toda la Parte 1. Reglas en `PROTOCOLO.md` §6.2. Confianza dentro del texto: `[F-####]` = confirmado; `[F-#### · probable]`; `[F-#### · a confirmar]`; supuestos en párrafo aparte con `> **Supuesto.**`.)

## 1. Antes de esta serie: una familia que todavía estaba llegando

Cuando empezó 2020, la Argentina tenía una familia de monedas recién terminada. Entre diciembre de 2017 y diciembre de 2018 el Banco Central había emitido las cuatro piezas de la línea "Árboles de la República Argentina": el peso del jacarandá, los dos pesos del palo borracho, los cinco pesos del arrayán y los diez pesos del caldén, de acero con baños de cobre, latón o níquel, salvo la de diez, de alpaca (su historia completa está en la serie 35). El billete de cinco pesos acababa de retirarse y el arrayán tenía que ocupar su lugar: al 27 de febrero de 2020 circulaban 138,3 millones de monedas de $5, más de 87 millones de ellas puestas en la calle desde agosto de 2019 [F-1353].

El problema que esa familia vino a resolver, el costo de fabricar monedas, no había desaparecido. En mayo de 2020 la prensa explicaba que hacer una moneda de un peso costaba más que un peso [F-0977 · probable], y en 2021 iProfesional calculaba que una de diez costaba unos quince [F-0975 · probable]. Esta serie cuenta lo que pasó después: los últimos años de acuñación de esas monedas y el momento en que el país, en la práctica, dejó de fabricar monedas corrientes.

## 2. Lo que no nació: ninguna moneda nueva

La primera conclusión de esta investigación es una ausencia. Entre 2020 y fines de 2026 el Banco Central no creó ninguna moneda de circulación nueva, no cambió el metal ni el diseño de las que había y no retiró de curso legal ninguna moneda del peso, ni siquiera los centavos: ninguna comunicación con ese contenido apareció en el Banco Central, el Boletín Oficial ni la base de normas del Estado, aunque las comunicaciones "A" 8132 y "A" 8439 no se leyeron completas [constancia]. El texto ordenado "Circulación monetaria", en su versión vigente al 23 de diciembre de 2026 (la 18a, con la "A" 8530 como última incorporada), sigue listando en su tabla de monedas, la de la "A" 8132 del 14 de noviembre de 2024, las cuatro monedas Árboles y también los centavos [F-0489]. Que esa tabla no contenga ningún tipo posterior a 2018 surge de las lecturas que se hicieron de ella para las series 30 a 35 [F-0489 · probable: ninguna lectura lo dijo de forma expresa]. La "A" 7572, del 5 de agosto de 2022, actualizó la circular sin sumar piezas nuevas [F-0925].

Hubo, sí, ideas. En junio de 2022 circuló una propuesta para sacar de circulación las monedas de menos de cinco pesos y redondear los precios; solo se vieron los títulos de Diario de Cuyo (2 de junio de 2022) y de Perfil, sin leer las notas [pista · a confirmar], y no apareció ninguna norma que la convirtiera en realidad [constancia]. En enero de 2024 el consultor Damián Di Pace, de Focus Market, sugirió monedas de cien pesos, aunque reconoció que acuñarlas costaría más que su valor nominal [F-1379 · probable]: era una opinión, no un proyecto.

## 3. El diseño: los mismos árboles con otra fecha

Las piezas de 2020 son las de siempre: el jacarandá, el arrayán y el caldén, con el año en el reverso [F-1319, F-1321, F-1322 · probable]. No apareció ningún cambio de diseño, leyenda ni metal en monedas posteriores a 2019 [constancia]. La única ficha de una pieza de 2020 que se pudo abrir, un peso en eBay, la describe como acero con baño de cobre, igual que las de 2017 [F-1322 · probable]. Los catálogos internacionales las numeran KM 186 a 189, una referencia cruzada útil para buscarlas.

> **Supuesto.** Las monedas de 2020 tendrían la misma ficha técnica, la misma ceca (la Casa de Moneda) y el mismo diseño que las de 2017–2019. Se apoya en que ninguna norma posterior las modifica [F-0489], en la ficha del peso de 2020 [F-1322] y en que las fichas oficiales que nombran la ceca son de 2017 y 2018 [F-1334, F-1303, F-1335, F-1304]. Haría falta una ficha oficial por año o una memoria de la Casa de Moneda para confirmarlo.

## 4. La fabricación y la acuñación, año por año

### Las fechas que existen

Ninguna fuente oficial leída da cuántas monedas de cada valor se acuñaron con cada fecha desde 2020. No lo hacen los Informes al Congreso del Banco Central de 2020, 2022, 2023, 2024 y 2025 [F-1351, F-1356, F-1372, F-1373, F-1374]; el de 2021 no aparece en las búsquedas y la memoria de la Casa de Moneda de 2020 está bloqueada para la lectura automática [constancia]. Lo que se sabe de las fechas sale del comercio.

Del peso de 2020 hay una sola ficha, en eBay, del vendedor GusWorldCoinsAndNotes: año 2020, KM 186, sin circular, a 2,80 dólares en venta fija, con más de diez disponibles y actualizada el 12 de noviembre de 2026 [F-1322 · a confirmar: un solo aviso]. Del arrayán de 2020 hay títulos de dos comercios, uno que no se pudo abrir [F-1321, F-1384 · probable: solo títulos]; del caldén de 2020, un solo comercio lo ofrece en un lote junto con los de 2018 y 2019 [F-1319 · a confirmar]. El palo borracho de 2020 no apareció en ningún lado: los catálogos solo le dan 2018 [F-1387, constancia]. Los catálogos, que aquí solo sirven como pista, terminan en 2020: el peso y el cinco de 2017 a 2020 y el diez de 2018 a 2020 [F-1328, F-1387 · pista]. Uno de ellos califica el diez de 2020 de escaso, sin dar tirada [F-1342 · a confirmar].

Con fecha 2021 o posterior no apareció ninguna moneda de circulación [constancia]. El "10 pesos 2021" que figura en catálogos y subastas es otra cosa: la moneda de oro, en calidad proof, del Mundial de Qatar 2022, acuñada en Madrid (KM 193), de la que un ejemplar graduado NGC PF69 UC se vendió en 1.140 dólares en la subasta 34 de Sedwick, lote 949, en noviembre de 2023 [F-1385 · probable]; pertenece a la serie 44.

### Las cifras de la circulación

A falta de tiradas, lo que hay son los totales de monedas en circulación de todas las denominaciones y fechas, que el Banco Central publica cada año. A fines de 2020 había 9.388,6 millones de piezas, un 4,4 % más que un año antes, por 6.939,7 millones de pesos [F-1351]. En octubre de 2021, según iProfesional con datos del Banco Central, eran 9.663 millones, y hacía más de un año que la Casa de Moneda no emitía fracciones de peso [F-0975 · probable]. A fines de 2022 eran 9.738,7 millones por 8.982,8 millones de pesos, un 0,3 % más en unidades; en 2022 se emitieron 29,4 millones de monedas de distintas denominaciones [F-1356].

> **Supuesto.** Restando a los 9.738,7 millones de 2022 los 29,4 millones emitidos ese año [F-1356], a fines de 2021 había unos 9.709,3 millones de monedas en la calle: en 2021 la circulación habría crecido unos 321 millones (cálculo propio; el Informe 2021 no se leyó), unos 46 millones de ellos entre octubre y diciembre. Como desde 2017 solo se fabricaban las monedas Árboles y las bimetálicas y los centavos ya no se acuñaban (series 28 a 34), ese crecimiento de 2020 a 2022 correspondería a ellas, con cualquier fecha.

A partir de ahí, la cifra se congela. A fines de 2023 eran 9.738,7 millones de piezas por 8.982,8 millones de pesos, con una variación de cero por ciento en unidades y en pesos [F-1372]; a fines de 2024, 9.738,7 millones por 8.982,9 millones, otra vez sin variación [F-1373]; y a fines de 2025, otra vez 9.738,7 millones por 8.982,8 millones, "el equivalente a $9 mil millones", como resume el texto del Informe [F-1374]. Las notas a los estados contables repiten el congelamiento en otra unidad: 8.982.864 en 2024 y 8.982.903 en 2025, en miles de pesos [F-1373, F-1374]. Bloomberg Línea lo dijo con todas las letras en octubre de 2024: la cifra de monedas en circulación "permanece intacta desde abril de 2022" [F-1377 · probable].

> **Supuesto.** Que la circulación quede fija no quiere decir que todas esas monedas sigan existiendo. Para el Banco Central está en circulación lo que emitió y no volvió a su poder; las que se perdieron, se tiraron o se fundieron siguen contando. Se apoya en esa definición contable y en los testimonios de compra por kilo y fundición de 2023 y 2024 [F-1383, F-1379, F-1380].

El único desglose por denominación de estos años no es oficial: El Cronista publicó en enero de 2024, con datos del Banco Central, el stock de fines de 2023 por valor. Había 199,8 millones de monedas de $10, 401 millones de $5, 1.025,1 millones de $2, 1.964,3 millones de $1, 747,5 millones de 50 centavos, 1.008,7 millones de 25, 2.713,4 millones de 10, 1.272,5 millones de 5 y 406,3 millones de un centavo, en total 9.738,6 millones [F-1379 · probable]. Los parciales suman ese total y, multiplicados por su valor facial, dan unos 8.982 millones de pesos, lo mismo que el Informe (cálculo propio), lo que hace creíble la tabla. Los $1 y los $2 incluyen las bimetálicas; los $5 y los $10 son, en la práctica, el arrayán y el caldén.

> **Supuesto.** En octubre de 2021 circulaban 379 millones de monedas de $5 y 147 millones de $10 [F-0975 · probable]; a fines de 2023, 401 y 199,8 millones [F-1379 · probable]. Los $5 habrían crecido unos 22 millones y los $10 unos 52,8 millones: 74,8 millones en total (cálculo propio). En el mismo lapso la circulación de todas las monedas pasó de 9.663 a 9.738,7 millones [F-0975, F-1356], 75,7 millones. Casi todo lo que salió a la calle desde octubre de 2021 habrían sido, entonces, monedas de cinco y de diez.

### Cuándo se apagaron las prensas

Sobre la fecha del final hay dos versiones. iProfesional publicó el 11 de septiembre de 2022, con datos del Banco Central, que la fabricación de monedas de pesos "se ha frenado por completo" desde marzo de ese año [F-1339 · probable]. Diario UNO, de Mendoza, escribió en marzo de 2024 que el Banco Central "decidió no acuñar ni una sola más" por lo menos desde marzo de 2021 [F-1380 · a confirmar: fuente única, sin documento citado]. Las cifras favorecen la primera: en 2022 todavía se emitieron 29,4 millones de monedas [F-1356], la circulación no cambia desde abril de 2022 [F-1377 · probable] y en 2021 las de cinco crecieron un 52 % y las de diez un 75 % [F-0975 · probable].

> **Supuesto.** Emitir no es lo mismo que acuñar: parte de lo emitido en 2021 y 2022 pudo salir de las existencias del Banco Central, que bajaron de 366,3 millones de monedas en 2020 a 139,9 millones en 2022 [F-1351, F-1356]. Por eso la emisión de 2022 no prueba que se acuñara ese año, y la versión de 2021 no queda descartada del todo.

En julio de 2023 El Cronista recogía que el Banco había dejado de acuñar más de un año antes [F-1383 · probable], y en octubre de 2024 Bloomberg Línea decía que la Casa de Moneda "hace meses" que no producía monedas [F-1377 · probable].

> **Supuesto.** La última fecha grabada en las monedas de circulación sería 2020; las últimas acuñaciones, entre 2021 y comienzos de 2022 según cuál de las dos versiones sea la buena, llevarían esa fecha o una anterior, salvo que existan fechas 2021 que todavía nadie mostró. Se apoya en que ni el comercio ni los catálogos muestran fechas posteriores a 2020 [F-1328, F-1387], en que el único "2021" es una conmemorativa [F-1385] y en que la circulación siguió creciendo en 2021 y en el primer trimestre de 2022 [F-1351, F-1356, F-1377]. Para resolverlo hacen falta las memorias de la Casa de Moneda de 2020 a 2022.

### La fábrica

En 2022 el Banco Central todavía contrataba a la Casa de Moneda las cantidades estimadas para satisfacer la demanda [F-1356]. No apareció ninguna licitación de cospeles ni de monedas terminadas en el exterior posterior a 2019 [constancia]. Los cospeles, los discos de metal sin acuñar, aparecen en las cuentas de orden del Banco, presumiblemente en miles de pesos: 46.278 en 2021 y 10.039 en 2022 [F-1356]; en el Informe 2024, "papel y cospeles para acuñar" por 10.040 en 2024 y 21.863 en 2023, reexpresado en moneda de 2024 [F-1373]; en el de 2025, 13.207 para 2024, reexpresado en moneda de 2025, y apenas 43 para 2025 [F-1374].

> **Supuesto.** El saldo de cospeles no se habría movido de 2022 a 2024: 10.039 y 10.040 son casi iguales, y 21.863 y 13.207 serían ese mismo saldo ajustado por inflación (cálculo del auditor, con índices no verificados). Recién en 2025 se habría vaciado, cuando cae a 43 [F-1356, F-1373, F-1374].

En octubre de 2024 el gobierno anunció la reestructuración de la Casa de Moneda; Chequeado, al explicarla, mencionaba la acuñación solo como una capacidad general, sin cifras [F-1382 · probable]. Ese mismo mes, con una notificación del 25 de octubre, el Banco Central rescindió en parte los contratos de billetes [F-1375], que habrían sido más del 90 % de los ingresos de la sociedad a diciembre de 2023 [F-1375 · a confirmar: lo dio la lectura de un agente y el auditor no lo encontró]. El 20 de diciembre de 2024 la Casa pasó a tener estatuto de sociedad anónima unipersonal, y el Decreto 295/2025, del 29 de abril de 2025, firmado por Milei y Caputo y publicado en el Boletín Oficial al día siguiente, ratificó ese estatuto y prorrogó por 120 días la intervención a cargo de Pedro Daniel Cavagnaro; el decreto todavía llama a la fabricación de dinero circulante la actividad principal que originó su creación [F-1376]. El Decreto 442/2025, del 30 de junio, firmado por Javier Milei, Guillermo Francos y Luis Caputo, reescribió el artículo 1 de la Ley 21.622: la Casa conserva la fabricación del dinero circulante y las especies valoradas que le pida el Estado, la asistencia en el atesoramiento, la destrucción y la disposición final de los residuos de dinero circulante, y la realización de impresos para entidades públicas o privadas y estados extranjeros [F-1375]. El decreto describe dos establecimientos industriales con grandes costos operativos [F-1375 · probable]. Según iProfesional, los instrumentos fiscales pasaron a ARCA, los pasaportes al RENAPER y la billetera virtual a ARSAT, y el ministro Federico Sturzenegger dijo que la Casa "perdió hace tiempo su función esencial" [F-1381 · probable]. Un decreto anterior, el 964/2024, publicado el 31 de octubre de 2024, también trata de la Casa de Moneda, pero no se pudo leer [a confirmar]. La historia institucional sigue en `temas/casa-de-moneda.md`.

Mientras tanto, las únicas monedas nuevas del Banco Central fueron conmemorativas de metal precioso hechas afuera: 2.500 de plata por los cuarenta años de la democracia, aprobadas por la Resolución 210/23 y acuñadas por la Mennica Polska [F-1372], y las del Mundial de 2026, aprobadas por la Resolución 29/25, acuñadas por la ceca española y difundidas por la Comunicación "A" 8348 del 28 de octubre de 2025 [F-1374]. Esa historia corresponde a la serie 44.

## 5. La moneda en la calle: de cambio chico a estorbo

Casi todo lo que se sabe de la vida cotidiana de estas monedas viene de periodistas: Julián Gorodischer y Enrique Pizarro en El Cronista, Pablo González en Diario UNO, Tomás Carrió en Bloomberg Línea y Matías Miguens en Chequeado [F-1383, F-1379, F-1380, F-1377, F-1378, F-1382].

Con una inflación muy alta, las monedas se volvieron inútiles mucho antes de dejar de tener curso legal. En julio de 2023 El Cronista salió a preguntar por comercios porteños. El kiosco "Buena Onda" ya no aceptaba monedas de un peso ni de 25 y 50 centavos porque, decían, "ya no tienen valor"; Melanie, cajera de un local de comida, llevaba unos tres años sin monedas y quedaba debiendo el vuelto; Alexis Pérez, empleado de un Rapipago, contaba que el local compraba unos mil pesos en monedas por mes; a un vendedor de lotería el banco le había dicho que no había más y que ya no se emitían; Melina, moza de un bar, guardaba las que recibía en una lata, unos doscientos pesos; y el kiosquero Guillermo había dejado de aceptarlas en la máquina de café durante la pandemia, y los clientes ya no preguntaban [F-1383 · probable].

En enero de 2024 el mismo diario tituló directamente "la muerte de las monedas": ya no alcanzaban "ni para un caramelo", y Di Pace resumió que no tenían "ningún valor" [F-1379 · probable]. En marzo, Diario UNO describía que no estaban "ni en los almacenes. Ni en las estaciones de servicio", que el cambio se daba en fichas o con pagos por QR, y recogía los nombres de la calle: "plata chica" para las monedas en general, "bicolor" para las bimetálicas y "crupo" para las de cuproníquel [F-1380 · probable].

## 6. El destino: subastas, chatarra y fundición

Si no servían para comprar, servían por el metal. En 2023 había avisos que pagaban 400 pesos por kilo de monedas, con un mínimo de más de diez kilos, videos que ofrecían 500, y compradores que recorrían los comercios pagando más del doble del valor facial para llevarlas a fundir [F-1383 · probable]. A comienzos de 2024 se ofrecía en internet entre 400 y 2.800 pesos por kilo, mientras las fundiciones pagaban de 4.500 a 5.500 por kilo de cobre [F-1379 · probable]. En marzo, según Clarín citado por Diario UNO, había quien pagaba por pieza 11 pesos por las de 25 y 50 centavos, 12 por las de un peso, 13 por las de dos y 16 por las de diez, con un mínimo de 500 monedas; una compradora, Brenda, explicaba que juntaban cantidad antes de llevarlas, y un depósito de chatarra de El Palomar pagaba desde 5.100 pesos por kilo con un mínimo de cien [F-1380 · probable]. Fundir moneda nacional está penado por el artículo 283 del Código Penal, recordaba Bloomberg Línea [F-1378, F-1377 · probable]. Para las monedas de diez de alpaca, en 2021 todavía no era negocio [F-0975 · probable].

El propio Banco Central quiso vender monedas por su metal. En octubre de 2022 llamó a una subasta por el Banco Ciudad, la número 2848, prevista para el 2 de noviembre, de 962 toneladas de monedas con una base de 522 millones de pesos, unos 3,4 millones de dólares [F-1378 · probable]. La noticia provocó reacciones: Augusto Ardiles, que había dirigido la Casa de Moneda entre 2019 y 2020, escribió que "ya ni siquiera ellos creen en el peso", y el senador radical Pablo Blanco recordó que las monedas de menos de cinco pesos ya "se venden en la informalidad" [F-1378 · probable]. El Banco dio marcha atrás con la subasta [F-1377, F-1380 · probable]. Hay una diferencia sin explicar entre las fuentes: Diario UNO habla de "casi una tonelada", no de 962 [F-1380 · probable]; y la nota de 2022 da al circulante un valor de "más de 7.177 millones" de pesos [F-1378 · probable], frente a los 8.982,8 millones del Informe de ese año [F-1356].

Dos años después volvió a intentarlo. A fines de octubre de 2024, tras rescindir contratos con la Casa de Moneda, anunció la venta por el valor del metal de unos 1.500 tambores de unas 100.000 monedas cada uno, otra vez por el Banco Ciudad, el 21 de noviembre; uno de los lotes era de diez tambores con un millón de monedas de dos pesos, con base de 43,9 millones. Las monedas no se desmonetizaban, pero el pliego exigía deformarlas, y la nota explicaba que las de acero electrodepositado, las Árboles, casi no tienen valor como metal, mientras las bimetálicas de dos pesos sí [F-1377 · probable]. Otros medios contaron la misma subasta con otros números: El Heraldo y Análisis Digital, con el mismo texto, hablan de 163 lotes y de tambores con monedas de distintos valores y cospeles, y dan una base de 4,39 millones por lote, igual que El Cronista; un lote de un millón de monedas pesaría 7.200 kilos [F-1388, F-1389, F-1390 · a confirmar: solo las leyó el auditor]. La base difiere en diez veces de la de Bloomberg Línea y 163 lotes de diez tambores serían 1.630 tambores, no 1.500. No se encontró el resultado de esa subasta [constancia].

## 7. La vida posterior: el depósito que se vació

Las existencias de monedas del Banco Central cuentan, en paralelo, el final de la historia. A fines de 2020 guardaba 366,3 millones de monedas por 1.475,5 millones de pesos [F-1351]. A fines de 2023 y de 2024 le quedaban 139,9 millones por 279,7 millones [F-1372, F-1373]; para fines de 2022 el Informe de ese año da 179,9 millones en el texto y 139,9 en el cuadro [F-1356].

> **Supuesto.** La cifra buena para 2022 sería la del cuadro, 139,9 millones, porque los Informes de 2023 y 2024 la repiten con el mismo valor [F-1356, F-1372, F-1373].

A fines de 2025 quedaban 0,07 millones de monedas, 90.000 pesos [F-1374]: el depósito se había vaciado sin que cambiara la circulación. Las cuentas de orden de ese año registran también una caída del rubro de "papel y billetes y monedas de viejas líneas a destruir", de 123.082.286 (2024, reexpresado) a 9.200.002 (2025), aunque no separa las monedas de los billetes [F-1374].

> **Supuesto.** Las 139,9 millones de monedas guardadas de 2022 a 2024 serían en su mayoría de dos pesos: su valor, 279,7 millones, da 1,999 pesos por pieza (cálculo propio) [F-1372, F-1373]. El promedio solo no lo prueba, porque una mezcla de monedas de uno y de cinco también puede dar dos. En 2020 el promedio era de unos cuatro pesos por pieza [F-1351], señal de que había más monedas de cinco y de diez. Entre 2020 y 2022 el Banco habría sacado a la calle buena parte de sus reservas de $1, $5 y $10.

> **Supuesto.** La caída de las existencias a casi cero en 2025 sin que se moviera la circulación [F-1374] se explicaría por la subasta de 2024: 1.500 tambores de unas 100.000 piezas son unos 150 millones, del orden de las 139,9 millones guardadas [F-1377]. No se puede igualar sin más, porque otros medios dicen que había monedas de distintos valores y cospeles [F-1388, F-1389]. Que las de dos pesos fueran bimetálicas (serie 34) y no palos borrachos se apoya en que solo las bimetálicas tienen valor como metal [F-1377] y en que 7.200 kilos por millón de monedas dan 7,2 gramos por pieza [F-1388, F-1389 · a confirmar], el peso del bimetálico (cálculo del auditor). Para confirmarlo hacen falta el pliego y el resultado de la subasta.

## 8. La moneda hoy: rareza y mercado

Sin tiradas no hay forma de medir la rareza de las piezas de 2020. Lo único que se puede decir es que aparecen poco en el comercio [F-1322, F-1321, F-1384, F-1319 · a confirmar], y que un catálogo llama escaso al diez de 2020 [F-1342 · a confirmar]. No apareció ninguna moneda de circulación de 2020 en adelante graduada por PCGS o NGC [constancia]. El único precio visto es el del peso de 2020 sin circular, 2,80 dólares en venta fija en eBay en noviembre de 2026, que no es una venta realizada [F-1322 · probable]. Se ofrecen además sets de un, cinco y diez pesos rotulados "2017-2020", que no dicen la fecha de cada pieza [F-1387 · constancia]. A fines de 2026 las cuatro monedas siguen teniendo curso legal [F-0489].

## 9. Variantes, errores y falsificaciones

No apareció ningún error ni variante de las piezas de 2020 en foros, redes, notas virales ni comercios [constancia]. Las notas sobre monedas de un peso "con error" que circularon en 2021 hablaban del peso de 1995 acuñado en Inglaterra con la leyenda "PROVINGIAS"; una numismática, Silvina Masalles, aclaraba que no valían nada porque "hay 56 millones" de esa serie [F-1386 · probable], y la historia corresponde a la serie 33. Las del "dos pesos con error" de 2025 son del bimetálico de 2011 [F-1369, F-1370 · constancia]. Tampoco se encontró ninguna falsificación de estas monedas: las búsquedas solo devolvieron billetes falsos y monedas mexicanas [constancia].

## 10. Cómo se gasta: guía de graduación

Ninguna fuente describe el desgaste de las piezas de 2020 [constancia].

> **Supuesto.** Por ser de los mismos metales, vale lo que plantea la serie 35: en el acero con baño se perdería primero el baño en los puntos altos (la copa del árbol, la flor, las leyendas y la gráfila) y el peso cobrizo tendería a oscurecerse; el diez, de alpaca maciza, se gastaría como una moneda homogénea. Se apoya solo en la composición.

## 11. Curiosidades

En septiembre de 2022 Bloomberg Línea tituló que la Casa de Moneda no acuñaba monedas pero se preparaba para Qatar comprando 1.700 camisetas de la Selección [pista: solo el título, la nota no se leyó].

## 12. Lo que todavía no sabemos

Falta lo más importante: cuántas monedas de cada valor se acuñaron con fecha 2020 y si hay fechas posteriores. La respuesta está, probablemente, en las memorias de la Casa de Moneda de 2020 a 2022, bloqueadas para la lectura automática, y en el Informe al Congreso de 2021, que no aparece. Tampoco está claro si la acuñación terminó en marzo de 2021 o en marzo de 2022 [F-1380 · a confirmar; F-1339 · probable], ni qué se vendió en la subasta de 2024 (solo monedas de dos pesos o de varios valores y cospeles; 1.500 tambores o 163 lotes; base de 43,9 o de 4,39 millones por lote) y si se hizo. Siguen abiertas las diferencias sobre el tamaño de la subasta de 2022 (962 toneladas o casi una), sobre el valor del circulante citado en 2022 y sobre las existencias de fines de 2022 (179,9 o 139,9 millones). No se leyeron el Decreto 964/2024 ni las comunicaciones "A" 8132 y 8439 completas, ni las revistas numismáticas argentinas e internacionales de estos años. Los supuestos por verificar son los de la fecha final de las monedas, la composición de las existencias del Banco y el destino de esas monedas en la subasta de 2024.

## 13. Cronología
- 2020-02-27 · Circulan 138,3 millones de monedas de $5 [F-1353]
- 2020 · Monedas de $5 con fecha 2020 [F-1321, F-1384 · probable]; de $1 y $10 [F-1322, F-1319 · a confirmar]
- 2020-05-17 · La prensa explica que un peso cuesta más que un peso [F-0977 · probable]
- 2020-12-31 · 9.388,6 millones de monedas en circulación; 366,3 millones en existencias del BCRA [F-1351]
- 2021-03 · Según Diario UNO, el BCRA deja de acuñar desde esta fecha [F-1380 · a confirmar]
- 2021-09-23 · Notas virales del $1 de 1995 "PROVINGIAS" [F-1386 · probable]
- 2021-10-27 · 9.663 millones de monedas en circulación, 379 millones de $5 y 147 millones de $10 [F-0975 · probable]
- 2022-03 · Freno total de la fabricación de monedas, según iProfesional [F-1339 · probable]
- 2022-04 · La circulación de monedas queda fija [F-1377 · probable]
- 2022-06-02 · Propuesta de retirar las monedas de menos de $5 [pista · a confirmar]
- 2022-08-05 · Comunicación "A" 7572 [F-0925]
- 2022-10-19 · El BCRA anuncia la subasta de 962 toneladas de monedas (prevista para el 02/11/2022); luego la da de baja [F-1378, F-1377 · probable]
- 2022-12-31 · 9.738,7 millones de monedas en circulación; 29,4 millones emitidas en el año [F-1356]
- 2023-07-28 · Testimonios de comercios que no aceptan monedas [F-1383 · probable]
- 2023-12-31 · Circulación sin cambios; 139,9 millones en existencias [F-1372]
- 2024-01-05 · Desglose por denominación de fines de 2023 [F-1379 · probable]
- 2024-10 · Anuncio de la reestructuración de la Casa de Moneda [F-1382 · probable]; 25/10, notificación de la rescisión parcial de contratos de billetes [F-1375]
- 2024-10-30 · Anuncio de la subasta de 1.500 tambores de monedas, para el 21/11/2024 [F-1377 · probable]
- 2024-11-14 · Comunicación "A" 8132 (tabla de monedas vigente) [F-0489]
- 2024-12-20 · Estatuto de la Casa de Moneda como sociedad anónima unipersonal [F-1376]
- 2024-12-31 · Circulación sin cambios; 139,9 millones en existencias [F-1373]
- 2025-04-29 · Decreto 295/2025 [F-1376]
- 2025-06-30 · Decreto 442/2025 (BO 01/07/2025) [F-1375]
- 2025-12-31 · Circulación sin cambios; existencias del BCRA: 0,07 millones de monedas [F-1374]
- 2026-12-23 · Texto ordenado vigente (versión 18a, "A" 8530): las cuatro monedas Árboles siguen en la tabla [F-0489]
