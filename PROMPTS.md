# Uso del agente de IA

Agente: Claude Code (terminal, en la carpeta del proyecto). El prompt inicial se envió en modo plan para revisar los pasos antes de que escribiera código.

## 1. Prompt inicial

```
Quiero construir "ReponeYa", una aplicación web para la encargada de almacén de un
minimarket que cada semana debe decidir qué productos reponer y cuánto comprar.
Antes de escribir código, propón un plan breve (máximo 8 pasos) y espera mi confirmación.

Requisitos:
- Un solo index.html con HTML, CSS y JavaScript, sin backend ni claves de API,
  para publicarlo en Vercel.
- Entrada de datos: cargar un CSV (arrastrar o seleccionar), un botón "Usar datos de
  ejemplo" que lea data/inventario_ejemplo.csv y un formulario para agregar un producto
  a mano. Columnas: codigo, producto, stock_actual, demanda_diaria, lead_time_dias,
  stock_seguridad, costo_unitario.
- Parámetro: días de cobertura objetivo (por defecto 15, entero de 1 a 90).
- Acción: botón "Calcular reposición". Para cada producto:
  punto de reorden = demanda_diaria × lead_time_dias + stock_seguridad;
  días de stock = stock_actual / demanda_diaria;
  estado = Urgente si stock_actual ≤ stock_seguridad, Reponer si stock_actual ≤ punto
  de reorden, OK en otro caso;
  cantidad sugerida (solo si no está OK) = redondeo hacia arriba de
  demanda_diaria × (lead_time_dias + días de cobertura) + stock_seguridad − stock_actual;
  costo = cantidad × costo_unitario.
- Resultado: indicadores (inversión total en S/, productos a reponer, urgentes),
  tabla ordenada por prioridad con color por estado y botón "Descargar CSV".
- Validación: si el archivo está vacío, faltan columnas, o hay filas con texto en
  campos numéricos, negativos, campos vacíos, costo 0 o códigos duplicados, muestra un
  mensaje claro con el número de fila y el problema, procesa solo las filas válidas y
  nunca dejes la pantalla en blanco.
- Interfaz en español, sobria y adaptable a celular.
Al terminar, verifica su funcionamiento con los tres archivos de data/ y resume qué
comprobaste.
```

## 2. Instrucción de mejora

```
Probé la primera versión con inventario_ejemplo.csv: sugiere comprar todo lo que falta
(S/ 6,912.50), pero la encargada tiene un presupuesto semanal limitado y no sabe qué
priorizar. Agrega un campo opcional "Presupuesto disponible (S/)".
- Si se llena: asigna el dinero primero a los Urgentes y luego a los de Reponer, en
  orden de menos días de stock; marca cada producto como "Incluido", "Parcial" (con las
  unidades que alcanzan) o "Fuera de presupuesto", y muestra el monto usado y el saldo.
- Si está vacío, la app debe comportarse igual que antes.
- Si es negativo o no numérico, muestra un mensaje y no calcules.
- Agrega las columnas nuevas al CSV descargado y actualiza el README.
Luego prueba con un presupuesto de 3000 y dime cómo quedó la asignación.
```

## 3. Qué cambió

| Versión 1 | Versión 2 (mejora) |
|---|---|
| Sugiere la compra ideal sin límite | Reparte un presupuesto real por prioridad |
| Indicador principal: inversión total | Indicador principal: compra dentro del presupuesto y saldo |
| La tabla no dice qué entra en la compra | Cada producto indica Incluido / Parcial / Fuera de presupuesto y las unidades a comprar |
