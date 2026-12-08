# Proyecto · Clase 6
## Ana decide qué delegar del reporte semanal de ventas

**Empresa:** Distribuidora Solmar  
**Rol:** Ana, Gerente de Ventas

---

# 1. Mi flujo de automatización

Las cinco piezas de la plantilla de la lectura 6.1:

| N.º | Pieza | Descripción |
|:---:|---|---|
| 1 | **Disparador** | Cada lunes a las 9:00 a. m., cuando termina el plazo para recibir los reportes de los vendedores. |
| 2 | **Registro** | La IA recopila los tres reportes, identifica vendedor, folio, cliente, monto y estatus. |
| 3 | **Decisión** | Clasifica las operaciones. Solo cuenta pedidos facturados de lunes a domingo anterior. Excluye cancelados, cotizaciones y folios repetidos. Los casos dudosos pasan a Ana. |
| 4 | **Respuesta** | Genera un borrador con ventas por vendedor, porcentaje de cumplimiento, total del equipo y exclusiones. Ana lo revisa y aprueba antes de enviarlo a las 11:00. |
| 5 | **Evidencia** | Conserva los reportes originales, los registros incluidos y excluidos, los motivos de exclusión y los cálculos. Ana revisa esta evidencia cada lunes. |

---

# 2. Lo que no delegaría y por qué

No delegaría la aprobación final ni el envío del reporte al Director Comercial.

---

# 3. Mi prueba: resultado entregado por el asistente

## Distribuidora Solmar
### Reporte semanal de ventas

**Periodo:** Semana anterior (lunes a domingo)  
**Destinatario:** Director Comercial  
**Elaborado por:** Ana, Gerente de Ventas

### 3.1. Resultados por vendedor

| Vendedor | Ventas | Meta | Cumplimiento |
|---|---:|---:|---:|
| Beto Ríos | $58,600 | $60,000 | 97.67% |
| Carla Núñez | $69,300 | $60,000 | 115.50% |
| Mauricio Pérez | $41,700 | $60,000 | 69.50% |
| **Total** | **$169,600** | **$180,000** | **94.22%** |

### 3.2. Resultado general

El equipo registró ventas válidas por **$169,600**, alcanzando el **94.22% de la meta semanal** de $180,000.

La diferencia para alcanzar el objetivo fue de $10,400.

### 3.3. Operaciones excluidas

- **Beto Ríos:** folio F-1044 por $9,500, debido a que estaba cancelado.
- **Carla Núñez:** una captura duplicada del folio F-2211 por $22,500. Se contabilizó únicamente una operación.
- **Mauricio Pérez:** venta de Hoteles del Valle por $33,000, debido a que estaba en proceso de cierre y no facturada.

### 3.4. Observaciones

Carla superó su meta individual, mientras que Beto y Mauricio quedaron por debajo.

**Pendiente de validación:** confirmar las fechas de facturación de las operaciones contabilizadas para garantizar que correspondan al periodo reportado.

**Estado:** Borrador pendiente de revisión y aprobación de Ana.

---

# 4. Mi revisión del resultado

1. **Beto:** reportó $68,100, pero sus ventas válidas suman $58,600 porque incluyó un pedido cancelado.
2. **Carla:** tenía duplicado el folio F-2211, por lo que desconté $22,500.
3. **Mauricio:** incluía $33,000 en proceso de cierre, así que no se contabilizaron.