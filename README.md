# Tarea 13. El ciclo de gestión — ParguelaPlus S.L.

Memoria técnica de la práctica de Odoo para **Sistemas de Gestión Empresarial (CFGS DAM 2)**. Las capturas enlazadas se encuentran en [`capturas/`](capturas/). Se describen los datos que muestran las evidencias y se señalan de forma concreta las diferencias respecto a los requisitos de la actividad.

## 1. Ejercicio 1. Estructura y existencias

La estructura de almacenes está formada por **Almacén Central** (`WH`, ubicación `WH/Stock`) y **Tienda Vigo** (`TIE`, ubicación `TIE/Stock`). La regla de reabastecimiento de Tienda Vigo utiliza Almacén Central como origen.

![Almacenes y ubicaciones](capturas/01_e1_almacenes-wh-tie.png)

![Configuración de reabastecimiento de Tienda Vigo](capturas/02_e1_reabastecimiento-tienda-vigo.png)

La ficha de **HW-001** muestra rastreo por número de serie único y facturación según las cantidades entregadas. La guía pide aplicar también esta configuración a **HW-002**; las capturas disponibles no incluyen su ficha, por lo que queda pendiente comprobar ambos parámetros en ese producto.

![Ficha de HW-001](capturas/03_e1_hw001-trazabilidad-y-facturacion.png)

El ajuste visible incluye cantidades de HW-001 a HW-006 y ED-001. Las licencias no se incorporan al recuento físico porque son derechos de uso digitales, no unidades de mercancía almacenadas. **HW-007**, en cambio, es un producto físico: no aparece en el ajuste y las evidencias no indican si no había unidades en las ubicaciones o si se omitió el recuento. Para justificar esta exclusión debe contrastarse el stock físico de HW-007 con el ajuste.

La guía identifica el inventario inicial como **«Inventario inicial 31/10/2026»**. Las líneas de la captura están fechadas el **02/12/2026**; esta evidencia no permite atribuir el cambio a una fecha de registro posterior ni confirmar el nombre del ajuste. La fecha y la denominación observadas difieren del requisito y deben cotejarse con el ajuste original.

![Líneas del ajuste de inventario](capturas/04_e1_ajuste-inventario-inicial.png)

## 2. Ejercicio 2. Cobros y pagos

Las vistas de facturas de cliente y proveedor muestran importes adeudados y estados de pago. Las cabeceras aparecen parcialmente recortadas, de modo que no se leen completos los títulos **Importe adeudado** y **Estado del pago** que solicita la guía.

![Lista de facturas de cliente](capturas/07_e2_facturas-clientes.png)

![Lista de facturas de proveedor](capturas/08_e2_facturas-proveedores.png)

En **F2026-0103** se registra un cobro parcial de **150,00 €** el **20/11/2026**. La factura muestra líneas por **90,00 €** y **159,00 €**, un total de **249,00 €** y un saldo pendiente de **99,00 €**. La guía indica un adeudado de **164,24 €**, que no coincide con los importes de la factura y el pago capturados.

![Registro del cobro parcial de F2026-0103](capturas/05_e2_cobro-parcial-f2026-0103.png)

![Factura F2026-0103 parcialmente pagada](capturas/06_e2_factura-f2026-0103-parcial.png)

La factura del alquiler muestra una base de **1.100,00 €**, una retención de **209,00 €** y **231,00 €** de IVA. El pago neto es **1.122,00 €** (1.100,00 € − 209,00 € + 231,00 €); el saldo queda a cero y la fecha de pago mostrada es **01/12/2026**.

![Factura de alquiler pagada con retención](capturas/09_e2_alquiler-pagado-retencion.png)

## 3. Ejercicio 3. Compra

El pedido **P00001** a **Infodistribución Galicia S.A.** incluye **3 × HW-001 a 640,00 €** por unidad. La recepción **WH/IN/00001** contiene los números de serie **HW001-0003**, **HW001-0004** y **HW001-0005**, validados en el movimiento.

![Pedido de compra P00001](capturas/10_e3_pedido-compra-p00001.png)

![Números de serie capturados en la recepción](capturas/11_e3_recepcion-series-capturadas.png)

![Números de serie validados en WH/IN/00001](capturas/12_e3_recepcion-series-validadas.png)

El pedido confirmado suma **2.323,20 €**, incluidos **403,20 €** de IVA sobre una base de **1.920,00 €**. La factura **FACTU/2026/11/0001** figura registrada y pagada. La referencia externa del proveedor **ID-78105** no aparece en el campo de referencia de factura de la captura.

![Pedido confirmado y recepción](capturas/13_e3_pedido-compra-recibido.png)

![Factura de proveedor registrada y pagada](capturas/14_e3_factura-compra-pagada.png)

## 4. Ejercicio 4. Venta y rastreabilidad

La lista de pedidos de venta incluye los estados de entrega y facturación; los pedidos visibles figuran completamente entregados y facturados.

![Pedidos de venta con estados de entrega y factura](capturas/19_e4_pedidos-estados.png)

El pedido de HW-001 refleja una demanda de tres unidades y una entrega parcial de dos. En la secuencia capturada, **WH/OUT/00001** aparece cancelado y **WH/OUT/00002** hecho. La guía requiere documentar la relación entre ambos y el mensaje de entrega parcial en el historial; la captura no muestra ese historial y, además, el estado del primer albarán difiere del solicitado.

![Pedido de venta con entrega parcial](capturas/15_e4_venta-entrega-parcial.png)

![Estados observados de WH/OUT/00001 y WH/OUT/00002](capturas/16_e4_albaranes-secuencia.png)

**F2026-0107** aparece en borrador, por lo que la captura no confirma su contabilización ni el total de **2.175,58 €** requerido. **F2026-0108** figura registrada para una unidad, pero no se ve el total solicitado de **1.087,79 €**.

![Borrador de factura de dos unidades, sin confirmar](capturas/17_e4_factura-f2026-0107-borrador.png)

![Factura F2026-0108 registrada](capturas/18_e4_factura-f2026-0108.png)

Los informes individuales muestran la trazabilidad de **HW001-0001** y **HW001-0003** entre las ubicaciones, la recepción y el cliente. En el historial de HW001-0001, el ajuste de origen figura fechado el **02/12/2026**, frente al **31/10/2026** requerido para el inventario inicial.

![Trazabilidad de HW001-0001](capturas/20_e4_trazabilidad-hw001-0001.png)

![Trazabilidad de HW001-0003](capturas/21_e4_trazabilidad-hw001-0003.png)

Falta el informe de existencias de **HW-001 agrupado por número de serie**. Los historiales individuales muestran movimientos, pero no el resumen de las unidades que permanecen en stock por serie.

## 5. Ejercicio 5. Traslados

Se registran traslados internos de **5** y **3 unidades** de **HW-004** entre `WH/Stock` y `TIE/Stock`. La evidencia del movimiento de tres unidades lo muestra enlazado con la entrega parcial anterior y hecho.

![WH/INT/00003 hecho con 5 unidades](capturas/22_e5_traslado-hw004-5-unidades.png)

![Lista de traslados internos](capturas/24_e5_traslados-lista.png)

![Traslado restante de 3 unidades enlazado y hecho](capturas/23_e5_traslado-hw004-3-enlazado.png)

Falta el informe final de existencias de **HW-004** agrupado por ubicación. La guía solicita comprobar **7 unidades en `WH/Stock`** y **8 en `TIE/Stock`**; los movimientos capturados no muestran esos saldos finales.

## 6. Ejercicio 6. Variantes

El atributo **Tamaño** utiliza el tipo de selección **Radio** y crea variantes **Instantáneamente**. El valor **14"** no lleva recargo y **15"** añade **3,00 €**.

![Configuración del atributo Tamaño](capturas/25_e6_atributo-tamano.png)

![Valores del atributo y recargo](capturas/26_e6_valores-tamano-precio.png)

Las variantes de **Funda para portátil** muestran precios de venta de **24,90 €** para 14" y **27,90 €** para 15", con coste de **14,50 €** en ambas. La lista no muestra las referencias internas **FU-001-14** y **FU-001-15** que pide la guía.

![Lista de variantes, precios y costes](capturas/27_e6_variantes-producto.png)

El presupuesto **S00003** para **Academia Castelao S.Coop.** incluye **6 unidades de 14"** y **6 de 15"**, a **24,90 €** y **27,90 €** por unidad, respectivamente. Se conserva en estado de presupuesto, sin confirmar.

![Presupuesto sin confirmar para Academia Castelao](capturas/28_e6_presupuesto-academia-castelao.png)

## 7. Copia final

**Nombre del fichero entregado:** `Real2_2026-12-02_12-57-13.zip`  
**Fecha de entrega:** **02/12/2026** (generada a las **12:57:13**).

El archivo se entrega en la tarea del aula virtual; no forma parte del repositorio.

## 8. Incidencias

| Fecha | Síntoma | Causa | Solución |
|---|---|---|---|
| 02/12/2026 | Odoo rechazó la edición directa de una cantidad de inventario. | La vista utilizada no permite modificar directamente la cantidad del cuanto. | Se utilizó el flujo de ajuste de inventario. |
| 02/12/2026 | El traslado de HW-004 solicitaba números de serie. | La ficha del producto mostraba activado el rastreo por número de serie. | La ficha posterior muestra el rastreo desactivado y los traslados aparecen hechos. Si HW-004 debe conservar trazabilidad individual, esta configuración debe contrastarse con el criterio de la actividad. |
| 02/12/2026 | WH/OUT/00001 aparece cancelado y WH/OUT/00002 hecho. | Las capturas no muestran el motivo de la cancelación ni el historial completo del pedido. | La secuencia queda documentada tal como aparece; el historial del pedido debe comprobarse para confirmar la relación entre los albaranes. |
| 02/12/2026 | F2026-0103 muestra 99,00 € pendientes, frente a los 164,24 € de la guía. | El total capturado es 249,00 € y el cobro parcial, 150,00 €. | Se documentan el saldo de 99,00 € calculado y la diferencia con el enunciado. |
| 02/12/2026 | El ajuste de inventario muestra 02/12/2026 en lugar de 31/10/2026. | La evidencia registra una fecha distinta a la indicada para el inventario inicial. | Se consigna la discrepancia; la captura no explica el motivo del cambio de fecha. |

![Aviso de Odoo al intentar editar directamente una cantidad de inventario](capturas/29_inc-edicion-directa-cantidad.png)

![Ficha de HW-004 tras desactivar el rastreo por número de serie](capturas/30_inc-hw004-rastreo-desactivado.png)

## 9. Declaración de uso de IA

Se utilizó **GitHub Copilot** y **Gemini** como guía de apoyo en los puntos de la práctica que requerían aclaración y para preparar la documentación. Sus respuestas se leyeron y contrastaron con el enunciado de `SXE_UD3_Tarea_13.pdf` y con los datos de la base de Odoo. No se aceptaron sugerencias automáticamente: se conservaron y ajustaron únicamente las que resultaban coherentes con el funcionamiento del sistema y las evidencias disponibles.

Durante la selección de evidencias se descartaron capturas largas o en mosaico que mezclaban varios pasos, imágenes con poca nitidez y capturas cuyos datos no coincidían con lo solicitado. Las capturas descartadas se conservan en `descartadas/`; no se han vuelto a inspeccionar individualmente para esta versión del README, por lo que no se describen aquí contenidos visuales concretos de esos archivos. La memoria se apoya en las capturas seleccionadas y enlazadas en `capturas/`.
