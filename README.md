# Portal de Business Intelligence (demo)

**[Abrir la demo en vivo](https://tomaco2020.github.io/portal-bi-demo/)** · [English version](README.en.md)

Versión de demostración de un portal de BI que diseñé y desarrollé para una empresa distribuidora argentina con varias
sucursales. Reúne ventas, cobranzas, stock, compras y finanzas en un solo lugar, con los datos del ERP.

> Todos los datos son ficticios y salen de un generador con semilla fija. El sistema original es privado: esta demo está
> escrita aparte, sin su código, sus datos ni sus parámetros comerciales.

![Resumen de ventas](capturas/ventas.png)

## El problema

La información estaba repartida entre el ERP, tableros sueltos y planillas. Responder cuánto deja una sucursal, a quién
cobrarle primero o qué stock mover llevaba tiempo, y dos áreas podían llegar a números distintos. El portal lleva esas
preguntas a un solo lugar, con las mismas reglas para todos.

## Qué se puede probar

| Área | Pantallas |
|---|---|
| Ventas | Resumen con filtros cruzados, Pareto ABC, tendencias con prueba del modelo, conversión de presupuestos, tablero de oportunidades, comisiones explicadas paso a paso |
| Cobranzas | Cuenta corriente por antigüedad, riesgo crediticio con las causas del puntaje, gestión de llamados |
| Stock y compras | Cobertura y quiebres, redistribución entre sucursales, trazabilidad de órdenes, margen erosionado, comparador de precios |
| Finanzas | Flujo de fondos a 13 semanas con supuestos ajustables, resultado por sucursal, posición de IVA |
| Plataforma | Simulador de calidad de datos, asistente, permisos por rol |

Para empezar, tres recorridos cortos:

1. **Calidad de datos**: anulá o renumerá una factura, corré la carga incremental y mirá cómo el tablero queda mal hasta conciliar.
2. **Flujo de fondos**: subí la demora de los clientes y buscá en qué semana falta plata.
3. **Rol**: pasá de Gerencia a Vendedor; cambian el menú, las sucursales y desaparecen los costos.

![Calidad de datos](capturas/calidad-de-datos.png)

## El sistema original

```mermaid
flowchart LR
  ERP[(ERP<br/>Firebird)] -->|Python, incremental<br/>+ conciliación| BQ[(BigQuery<br/>tablas crudas)]
  BQ --> V[Vistas SQL<br/>reglas del negocio]
  V --> API[FastAPI<br/>JWT y roles]
  API --> WEB[React + ECharts]
  API --> INF[PDF, Excel y mails]
  API --> IA[Asistente con IA]
```

- Más de 60 pantallas, más de 40 módulos de API y más de 50 vistas SQL, en producción y con uso diario.
- **ELT**: el ETL copia tablas crudas y la lógica vive en vistas SQL versionadas. Corregir una regla no obliga a recargar.
- **Conciliación contra el origen**: el ERP anula y renumera comprobantes sin cambiar su fecha de modificación. Además de
  la carga incremental hay controles que comparan clave por clave y reparan.
- **Indicadores que cierran**: las partes de cada pantalla suman el total.
- **Permisos en el servidor**: el menú solo refleja lo que la API permite.

## Cómo se desarrolló

1. **Entender el negocio.** Relevar, desde los tableros existentes y el ERP, cómo se calcula cada número: qué es venta neta, cuándo una factura está vencida, qué comprobantes no cuentan.
2. **Llevar los datos a un solo lugar.** ETL en Python hacia BigQuery, sin transformar, y las reglas en vistas SQL versionadas.
3. **Validar contra el origen.** Comparar cada indicador con el ERP antes de publicarlo. Así aparecieron comprobantes anulados o renumerados que la carga no detectaba, y nacieron los controles de conciliación.
4. **Construir por módulos.** Primero ventas y cuenta corriente; después stock, compras, contable, finanzas y CRM. Cada módulo con sus vistas, su API, sus pantallas y sus permisos.
5. **Publicar seguido y corregir con los usuarios.** Más de 220 versiones numeradas entre agosto y diciembre de 2026, cada una documentada con su motivo y la prueba que la respalda.

## Qué hay de cierto y qué está simulado en la demo

- Los cálculos (Pareto, puntaje, proyección, flujo, redistribución, emparejado de textos) se hacen en el navegador sobre los datos ficticios.
- El asistente responde por palabras clave, sin IA. En el original, un modelo de lenguaje consulta la API con los permisos del usuario.
- Los roles son ilustrativos: sin servidor no hay seguridad real.
- Las reglas de comisiones, los puntajes, los gastos y las alícuotas por familia son inventados.

> El código fuente es privado: este repositorio solo publica la demo en vivo y su explicación. © Tomás Arias. Todos los derechos reservados.

Autor: Tomás Arias
