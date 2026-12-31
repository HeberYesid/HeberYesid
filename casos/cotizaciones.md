[← Perfil](../README.md) · [English](quoting.md) · [Demo interactiva](https://heberyesid.github.io/HeberYesid/)

# De una hoja de cálculo a un pedido con entregas parciales

**Prototipo comercial para integración con una empresa · React, TypeScript, SQLite y Cloudflare D1**

Una empresa vende diez unidades, entrega seis y cambia el precio del catálogo al día siguiente. ¿Qué importe debe aparecer en el documento original? ¿Cuántas unidades quedan por entregar?

Diseñé un flujo que conserva el importe confirmado y permite consultar el saldo pendiente en cada entrega. Este ejemplo usa productos e importes inventados. La integración con mensajería se muestra en simulación.

## Un pedido de principio a fin

| Paso | Acción | Resultado esperado |
| --- | --- | --- |
| Importar | Cargar el artículo 0042 desde Excel | El código conserva los ceros iniciales |
| Cotizar | Pedir 10 unidades a 18.000 COP | El borrador suma 180.000 COP |
| Aprobar | Revisar y aprobar el documento | Se habilita la descarga en PDF o Word |
| Aceptar | Registrar la aceptación y despachar 6 unidades | Quedan 4 por entregar |
| Actualizar | Cambiar el precio de catálogo a 20.000 COP | La cotización anterior conserva los 180.000 COP |
| Cerrar | Despachar las 4 unidades pendientes | El saldo queda en cero |

![Demo con precio de catálogo de 20.000 COP, total aprobado de 180.000 COP y cuatro unidades pendientes](../assets/quoting-demo.png)

## Cómo lo construí

```mermaid
flowchart LR
  A[Excel] --> B[Revisión en React]
  B --> C[Reglas de negocio en TypeScript]
  C --> D[Aprobación humana]
  D --> E[PDF y Word]
  D --> F[Pedido aceptado]
  F --> G[Entregas parciales]
  C --> H[(SQLite local)]
  C --> I[(D1 en Worker)]
```

El panel permite revisar errores antes de importar. La API local y el Worker reutilizan las reglas comerciales con dos alternativas de almacenamiento. Esto permite probar el flujo con datos ficticios sin conectar servicios del cliente.

Separé el borrador de la aprobación para que una persona pueda revisar condiciones y precios antes de emitir documentos. Si un mensaje necesita intervención manual, el flujo automatizado puede pausarse.

## Qué puedes comprobar en la demo pública

- Intentar despachar cinco unidades cuando quedan cuatro y comprobar que el saldo se conserva.
- Cambiar el precio del catálogo y comprobar que el total aprobado sigue en 180.000 COP.

La demo pública simula la aprobación, el cambio de precio y las entregas en el navegador. El escenario empieza con un artículo ya importado. La importación de Excel, la emisión de documentos y la integración con mensajería pertenecen al prototipo.

**¿Tu equipo vuelve a escribir los mismos datos en Excel, PDF y pedidos?** [Cuéntame cómo prepara una cotización](https://www.linkedin.com/in/heberyesid/).
