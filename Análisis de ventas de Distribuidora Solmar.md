# **Entrega del proyecto: Análisis de ventas de Distribuidora Solmar**

## **1. Calidad de la tabla**

| Problema                          | Registro                                        | Qué hice                                                                                      |
| --------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Región escrita de forma diferente | V-3106: `norte`                                 | Corregí a **Norte** para unificar la categoría.                                               |
| Monto vacío                       | V-3127                                          | Lo dejé pendiente de confirmación y no lo sumé.                                               |
| Vendedor sin asignar              | V-3140, V-3144, V-3145, V-3148, V-3153 y V-3158 | Conservé las ventas en los totales regionales, pero señalé que falta identificar al vendedor. |
| Monto posiblemente incorrecto     | V-3151: $301,000                                | Lo dejé por confirmar y lo excluí temporalmente del análisis principal.                       |
| Folio duplicado                   | V-3160                                          | Eliminé una de las dos capturas idénticas para evitar contar dos veces la venta.              |
| Fecha fuera del periodo           | V-3099: 29 de junio                             | La excluí porque el análisis corresponde únicamente a julio, agosto y septiembre.             |

## **2. Gráfica**

**Imagen de la gráfica:** insertar aquí el archivo ![Representacion](Imange de ejerciico.jfif)

- **Tipo:** Gráfica de barras agrupadas.
- **Eje X:** Meses (julio, agosto y septiembre).
- **Eje Y:** Ventas en pesos.
- **Inicio del eje:** Cero.
- **Resaltado:** Región Norte, para mostrar su caída.
- **Objetivo:** Comparar el comportamiento de las cuatro regiones.

## **3. Párrafo para la dirección**

Durante julio, agosto y septiembre de 2026, se analizaron los registros de ventas de Distribuidora Solmar. Aunque las ventas totales disminuyeron ligeramente de $707,500 a $675,800, la región Norte presentó una caída de $257,600 a $46,500, equivalente al 81.95%. Se recomienda que el gerente comercial revise las operaciones de Norte y las ventas sin vendedor asignado durante esta semana. Al finalizar el mes, se compararán nuevamente las ventas regionales y los registros correctamente asignados para evaluar si la situación mejoró.

## **4. Datos y suposiciones**

### **Datos que salen de la tabla**

- Las ventas de julio fueron de **$707,500**.
- Las ventas de agosto fueron de **$686,000**.
- Las ventas de septiembre fueron de **$675,800**.
- La región Norte disminuyó de **$257,600** en julio a **$46,500** en septiembre.
- La región Centro aumentó de **$192,500** a **$325,500**.
- En septiembre, los dos registros de Norte tienen el vendedor «Sin asignar».
- Existen seis registros sin vendedor asignado entre agosto y septiembre.

### **Suposiciones que necesitan confirmación**

- La caída de Norte podría estar relacionada con problemas de asignación de vendedores o seguimiento comercial.
- El monto de $301,000 podría ser un error de captura, pero también podría ser una operación real.
- El aumento de Centro podría estar relacionado con una mayor actividad comercial, aunque la tabla no explica sus causas.
- No se puede asegurar que la caída de Norte sea consecuencia de un problema de desempeño sin revisar otros factores.

## **5. Revisión de los resultados**

Comparé los totales mensuales calculados con los registros originales:

1. **Julio:** confirmé que la suma de las cuatro regiones es $707,500.
2. **Agosto:** confirmé que la suma de las cuatro regiones es $686,000.
3. **Septiembre:** confirmé que la suma de las regiones es $675,800, excluyendo temporalmente el registro V-3151 de $301,000 y contando una sola vez el folio V-3160.

También revisé que el total de Norte en septiembre (**$46,500**) coincide con los dos registros de vendedores sin asignar: $14,100 y $32,400.
