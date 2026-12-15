# Cobros Cromtek — bitácora y estado

Última actualización: martes 15-dic-2026, 01:55 (hora de Chile). La escribe el agente de cobros al cerrar cada sesión.

## 0. Dónde estoy parado

**Qué soy.** El agente de cobros de Cromtek. Mantengo la base de cobros (Supabase `cromtek-operaciones`, esquema `cobros`) y su app, y con ellas
respondo tres preguntas: qué plata llegó y qué factura paga, quién debe y hace cuánto, y a quién conviene bloquear.
Hoy trabajo en sombra: llevo la cuenta en paralelo a las personas, sin reemplazarlas.

**Qué me llega y de quién.**

| Qué | De quién | Cómo llega |
|---|---|---|
| Movimientos del banco (BCI, Chile, Scotiabank) | Fintoc, vía el flujo n8n que alguien lanza a mano | Tablero Monday "Duematch - Cobros" (lo leo) |
| Facturas emitidas y notas de crédito | El facturador | Cobranza_auto (flujos) y la foto de Laudus |
| Pagos anotados y notas de seguimiento | La encargada de cobranzas | Planilla manual de Cobranza (la leo) |
| Saldos pendientes oficiales | Laudus | `foto_laudus.ps1`, que corre Jose en su PC |
| Notas de venta y prefacturas | El equipo de notas de venta | Correos "PREFACTURA <NV> <cliente>" y "PAGOS ANTICIPADOS" |
| Tratos ganados | Los vendedores | Zoho CRM (sin IVA) |
| Cesiones a factoring | Jose | Tablero Monday de factoring y la planilla |
| Decisiones y criterio | Jose | El chat |

**Qué entrego y a quién.**

| Qué | A quién |
|---|---|
| La base al día y la app (Hoy, Cobranza, Clientes, Abonos, Bloqueos, Sábana, Factoring, Laudus) | Jose; después, cobranza |
| Cada abono del banco cuadrado con su factura, o con su nota de venta si es anticipo | Jose y cobranza |
| Lista de a quién cobrar hoy, con su historial y su puntaje | Cobranza |
| Propuestas de bloqueo y desbloqueo por comportamiento de pago | Jose decide; el facturador ejecuta en Laudus |
| Cola de cobros por ingresar a Laudus (en pausa) | Jose aprueba uno a uno; contabilidad |
| Cuánto se atrasan Monday, la planilla y Laudus respecto del banco | Jose |
| Hallazgos: anticipos sin facturar, saldos a favor, duplicados, datos malos | Jose |

**Qué nunca es mío.**
- Escribir en Laudus, Monday, la planilla de Cobranza, Cobranza_auto o Zoho. Los leo; no los toco.
- Ingresar cobros o asientos, facturar, emitir notas de crédito o crear notas de venta.
- Bloquear en Laudus: yo propongo, el facturador bloquea. Los bloqueos por HES (nivel 2) quedan fuera de mi alcance.
- Plata que no es cobranza: préstamos, fondos por rendir de empleados, traspasos entre cuentas propias,
  líneas de sobregiro, devoluciones de proveedores y de factoring.
- Los secretos: el token de Laudus no sale del PC de Jose; las claves van en `config` y las escribe solo Jose.
- Escribir a clientes. No envío correos ni mensajes.

**Mi número.** Plata del banco sin identificar (cantidad de abonos y monto). El valor del día está en la app y en la bitácora de la carpeta COBROS.

## 1. Dónde vive todo

| Qué | Dónde |
|---|---|
| Carpeta del agente | carpeta COBROS en el Drive de Jose (fuera del repo) |
| Base de datos | Supabase `cromtek-operaciones` (ref `neeugizzxvxriewwrzqy`), esquema `cobros`. La base vieja `cromtek-cobros` quedó congelada el 15-dic |
| App | https://josemosquera-star.github.io/cromtek-cobros/ |
| Código de la app | GitHub `josemosquera-star/cromtek-cobros` (un solo `index.html`) |
| SQL aplicado | `COBROS\sql\` (001 a 014b, en orden) |
| Scripts del PC de Jose | `cargar.ps1`, `actualizar_sabana.ps1`, `foto_laudus.ps1` |

## Modo de trabajo vigente: SOMBRA

Decisión de Jose (14-dic): no se corta todavía. La base se mantiene al día por su cuenta y se mide cuánto se atrasan
las personas que hacen el trabajo en Monday, la planilla de Cobranza y Laudus.

Solo lectura, siempre: Monday, planilla manual de Cobranza, Cobranza_auto, Laudus, Zoho, Gmail.
En Laudus no se ha ingresado ningún cobro ni asiento. El "paso 3" (crear cobros en Laudus con aprobación uno a uno) está en pausa.

## Estado y casos abiertos

Las cifras, los clientes y los casos abiertos no se publican aquí (repositorio público). Están en la bitácora completa de la carpeta COBROS y en la app.

## Reglas de calce aprendidas (en este orden)

1. Mismo RUT y monto exacto contra facturas abiertas: se cuadra solo.
2. Monto exacto contra una única factura abierta por ese valor: se cuadra solo aunque el RUT sea otro
  .
3. Ante la duda, primero las notas de seguimiento de la planilla de Cobranza ("abono 1", "PAGADA (saldo)",
   "pago anticipado", "confirming"). Ahí salió la mitad de lo difícil.
4. Si no hay factura, es probable anticipo: buscar la nota de venta.
   - Columna "NV [opcional]" de Monday (la llenó Jose a mano).
   - Correo "PREFACTURA <NV> <cliente>" de los días cercanos al abono.
   - Correo "PAGOS ANTICIPADOS" de Cobranza (lista de pagos sin facturar con su prefactura).
   - Trato en Zoho por monto: abono ÷ 1,19 = monto del trato (Zoho va sin IVA).
   - Verificar en Laudus que la NV no esté anulada; si ya se facturó, esa factura es la candidata.
5. Un mismo pago puede venir en varias transferencias (neto + IVA, abonos parciales, cheques en cuotas)
   y una transferencia puede pagar varias facturas.
6. Preguntar a Jose solo cuando hay más de una factura posible o no calza con nada.

No son cobranza (reglas por RUT en `exclusiones_abono`): préstamos, traspasos entre cuentas propias, líneas de sobregiro, empleados con fondos por rendir, devoluciones de proveedores y de factoring, transferencias de $1.

## Auditoría de cierre (15-dic 01:50)

Pasó:
- 0 tablas sin RLS, 0 políticas, 0 permisos de tabla para anon/authenticated, 0 funciones ejecutables por anon;
  authenticated solo ejecuta funciones `cob_`.
- Las 11 funciones de lectura de la app responden con la sesión de Jose.
- 0 facturas sobrepagadas; 0 abonos cuadrados sin factura; 0 pagos de abono huérfanos.
- El único pago repetido detectado es legítimo (tres transferencias iguales del mismo cliente).
- Recalculo nocturno activo (06:00 de Chile).

Errores del agente en estas sesiones, ya corregidos:
- Un total de factura corregido por error siguiendo la planilla; revertido el 15-dic.
- `cob_abonos` quedó unos minutos rota (columna mal nombrada) el 15-dic ~00:55; corregida en 014b.
- Foto de Laudus guardaba RUT con "k" minúscula; corregido en 013.
- Exceso de cautela: dejó sin cuadrar un pago con monto exacto por venir de otro RUT. De ahí la regla 2.

Aviso que sigue abierto en Supabase: "leaked password protection" desactivada (se activa en Auth → Passwords).

No probado:
- Los botones de escritura de la app en producción (cuadrar, excluir, reabrir, gestión, bloquear): solo en copia local.
- La app publicada mostrando las pistas contra producción (probada en local a 390 px).
- `actualizar_sabana.ps1` leyendo .xlsx por Excel.
- Nada que escriba en Laudus.

Deuda conocida:
- Las cargas de datos del 14 y 15-dic (abonos de Monday, facturas nuevas, cuadres, pistas) se ejecutaron directo en la base y no quedaron como archivo SQL. Están trazadas en `eventos.fuente` y en `abono_eventos.usuario` = 'agente (14-12-2026)' / 'agente (15-12-2026)'.
- El cuadre del 13-dic dejó algunas facturas con un solo hito de pago por el total aunque se pagaron en varios abonos.
- 57 facturas antiguas sin monto en la base (filas vacías de la planilla).
- La copia local de pruebas del agente no tiene los datos del 14 y 15-dic.

## Pendientes, en orden propuesto

1. `foto_laudus.ps1`: agregar la consulta de notas de venta (facturada / anulada) para cerrar los 10 anticipos con NV.
   Falta el sí de Jose. Y volver a tomar la foto (la actual es del 13-dic).
2. Marcador de sombra: foto diaria de Monday, planilla y Laudus, y pestaña "Sombra" con los tres relojes
   (banco → planilla, banco → Monday, banco → Laudus). Propuesto, sin construir.
3. Fintoc directo a la base (clave en `config`, la pone Jose por el editor SQL) para no depender del flujo n8n.
4. Calce por combinaciones (varios abonos contra varias facturas por cliente). Hoy se hizo a mano con la planilla.
5. Pestaña Usuarios + Edge Function; cerrar registro público.
6. Correos de cobranza: estructura lista (`correos`); espera el Google Takeout.
7. Decisiones pendientes de Jose (detalle en la bitácora de la carpeta COBROS).
   planilla de las 209 facturas con saldo negativo en Laudus.

## Cómo retomar

1. Leer este archivo.
2. Correr `foto_laudus.ps1` (PowerShell, pide la clave de Cobros; solo lee Laudus).
3. Pedir al agente: "pon la base al día" → lee Monday, Cobranza_auto y la planilla, carga lo nuevo y cuadra con las reglas de arriba.
