# ReponeYa · Simulador de reposición de inventario

Aplicación web para la **encargada de almacén de un minimarket**. Carga el inventario en CSV (o usa los datos de ejemplo), calcula el punto de reorden de cada producto, lo clasifica como **Urgente, Reponer u OK** y sugiere cuánto comprar y cuánto cuesta. Si se indica un **presupuesto**, atiende primero lo urgente y luego los productos con menos días de stock.

Autora: Milagros Salome Aquino · Desarrollada con Claude Code como agente de IA (ver `PROMPTS.md`).

> Todos los datos son ficticios. La app no usa backend, contraseñas ni claves de API.

## Enlaces

- Aplicación publicada: `https://REEMPLAZAR.vercel.app`
- Código fuente: `https://github.com/renzolaysa-arch/reponeya`

## Cómo ejecutarla

**Opción 1 — en línea:** abre el enlace de Vercel.

**Opción 2 — en tu computadora:**

```bash
git clone https://github.com/renzolaysa-arch/reponeya.git
cd reponeya
python -m http.server 8000
```

Luego abre `http://localhost:8000` en el navegador. También puedes abrir `index.html` con doble clic: todo funciona igual (el botón de datos de ejemplo usa una copia interna si no hay servidor).

## Cómo se usa

1. **Datos:** arrastra un CSV, pulsa «Usar datos de ejemplo» o agrega productos a mano.
2. **Parámetros:** días de cobertura objetivo (1 a 90) y, si quieres, el presupuesto disponible en soles.
3. Pulsa **«Calcular reposición»**. Verás los indicadores, la tabla ordenada por prioridad y el botón **«Descargar CSV»**.

## Formato del CSV

Separador coma o punto y coma (en este último caso se acepta coma decimal).

| Columna | Descripción |
|---|---|
| `codigo` | Código único del producto |
| `producto` | Nombre |
| `stock_actual` | Unidades en almacén |
| `demanda_diaria` | Venta promedio por día |
| `lead_time_dias` | Días que tarda el proveedor en entregar |
| `stock_seguridad` | Unidades mínimas de reserva |
| `costo_unitario` | Costo de compra en S/ (mayor que 0) |

## Reglas de cálculo

- Punto de reorden = demanda_diaria × lead_time_dias + stock_seguridad
- Estado: **Urgente** si stock_actual ≤ stock_seguridad; **Reponer** si stock_actual ≤ punto de reorden; **OK** en otro caso.
- Cantidad sugerida = ⌈demanda_diaria × (lead_time_dias + días de cobertura) + stock_seguridad − stock_actual⌉ (solo si no está OK).
- Con presupuesto: Urgentes primero, luego Reponer, ordenados por menos días de stock. Cada producto queda **Incluido**, **Parcial** (las unidades que alcanzan) o **Fuera de presupuesto**.

## Validaciones

- Archivo vacío o solo con encabezados → mensaje y no se calcula.
- Columnas faltantes → se indican por nombre.
- Por fila: texto en campos numéricos, valores negativos, campos vacíos, costo 0 y códigos duplicados → se informa la fila y el problema; las filas válidas se siguen procesando.
- Días de cobertura fuera de 1–90 o presupuesto negativo/no numérico → mensaje y no se calcula.

## Datos de ejemplo (`data/`)

| Archivo | Uso |
|---|---|
| `inventario_ejemplo.csv` | 12 productos válidos (caso habitual) |
| `inventario_invalido.csv` | 7 filas: 2 válidas y 5 con errores |
| `inventario_vacio.csv` | Solo encabezados |

## Publicación

Sitio estático sin compilación: en Vercel, *Add New → Project → Import* el repositorio, con *Framework Preset: Other* y sin comando de build.
