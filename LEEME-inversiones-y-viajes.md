# Inversiones y Modo Viaje: notas de mantenimiento

## Archivos que se agregaron al gestor
- `inversiones.js`: Registro → Inversiones (resumen, mes a mes, gráficos, avisos, importar copia).
- `viajes-ahorro.js`: Modo Viaje (plan de ahorro, fases ahorro/gastos, importar ahorros como viajes).
- `app.js`: solo se tocaron la tarjeta de Registro, el detalle y la lista de Modo Viaje, la tarjeta del viaje en el Inicio y el aporte rápido.
- `index.html` y `sw.js`: cargan los dos archivos nuevos. Cada vez que cambies un archivo, subí el número `?v=` en los dos para que el celular no use la caché vieja.

## Reglas de Firestore (necesarias)
Dentro de `match /databases/{database}/documents`:

    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

## Dónde se guardan los datos
- Inversiones: `users/{uid}/activos`, `aportes` (un documento por año), `ahorros` y `config`.
- Viajes: colección `trips` (la del gestor). Campos nuevos, todos opcionales:
  - `savedFor` en un aporte: id de la categoría para la que se juntó esa plata.
  - `importedFromAhorro` en un viaje: id del ahorro del que salió (evita duplicar la importación).
  - `currency` en un viaje: se guarda al importar, pero todavía no hay pantalla que lo use.
- La colección `ahorros` queda como origen para convertir en viajes. No se borra nada solo.

## Cómo decide la fase de un viaje
- Antes de la fecha de inicio: fase "ahorro" (plan mensual, ahorrado por categoría).
- Desde el día de inicio: fase "gastos". Sin fecha, pasa a gastos con el primer gasto cargado.
- El presupuesto del viaje es lo que se quiere juntar.

## Archivar viajes
- Archivar es personal: la lista de viajes archivados vive en tu usuario (`users/{uid}.archivedTripIds`), así que en un viaje compartido cada persona decide si lo ve o no.
- Los archivados aparecen plegados al final de Modo Viaje ("Archivados"), con el botón Desarchivar. Archivar el viaje activo lo desactiva.
- Al importar un ahorro que estaba archivado, el viaje entra directo en Archivados.

## Navegación
- Tocar "Registro" en la barra de abajo siempre vuelve al menú principal de Registro, aunque estés dentro de Modo Viaje o de un viaje.
- En el Inicio, con un viaje activo, se desliza (a izquierda o derecha) entre lo personal (azul) y lo del viaje (naranja). Los puntitos de abajo hacen lo mismo con un toque. Lo de abajo (categorías) acompaña a la tarjeta que se está viendo.

## Importar y exportar
- Inversiones → "Datos":
  - **Importar datos…**: Excel (.xlsx/.xls/.xlsm/.ods), CSV (.csv/.tsv/.txt) o copia .json. Muestra una vista previa y deja elegir **Sumar** (no borra nada) o **Reemplazar** (solo el año del archivo, o todas tus inversiones si es un .json; pide un segundo toque). Después de importar hay un "Deshacer".
  - **Exportar [año] (CSV)**: la tabla del año (activos por fila, meses en columnas, con total, aporte y ganancia del mes). Se puede volver a importar tal cual.
  - **Copia de seguridad**: un .json con activos, aportes por año y configuración.
- Modo Viaje → "Exportar viajes (CSV)": resumen por categoría y todos los movimientos de todos tus viajes (incluye los archivados).
- Para leer Excel se baja la librería SheetJS desde cdnjs la primera vez que importás un .xlsx, así que ese paso necesita internet. CSV y .json funcionan sin conexión.
- Una hoja de Excel con un año en el nombre (por ejemplo "2025") se carga en ese año; si no, la app pregunta de qué año son los valores.

## Nombre para mostrar en los viajes
- Ajustes → Cuenta → "Tu nombre en los viajes" (se guarda en `settings.displayName`, máximo 24 caracteres).
- Se copia a cada viaje del que sos miembro en `trips/{id}.memberNames.{uid}`. Se actualiza solo cuando cambiás el nombre; no hace falta tocar las reglas de Firestore.
- Las otras personas ven ese nombre en lugar de la primera parte de tu mail. Sin nombre, se usa el mail como antes.
- Al unirse a un viaje, el nombre se guarda unos segundos después (las reglas no permiten escribirlo en el mismo paso).
- Los mails completos siguen guardados en `memberEmails` del viaje.

## Viajes en el Historial General
- Los movimientos cargados con "Nuevo Movimiento" + "imputar al viaje" llevan la etiqueta "Viaje: nombre".
- Con "Tipo Mov." en todos, el historial muestra tus movimientos normales junto con los que cargaste directo en el viaje (botones de la tarjeta naranja o "Aporte al fondo"). Estos últimos son de solo lectura, dicen "no afecta tus cuentas" y no tocan ningún saldo. El filtro "Viajes" muestra solo los relacionados con viajes.
- Para no duplicar, un movimiento del viaje se considera ya incluido si hay uno personal con el mismo viaje, la misma fecha y el mismo monto.
- En Modo Viaje, el viaje activo aparece primero en la lista.

## "Ver todo" en la Actividad Reciente del viaje
- Con la tarjeta del viaje a la vista, "Ver todo" abre directo el detalle del viaje activo (Historial del viaje), no la lista de viajes. Con la tarjeta personal sigue yendo al Historial General.

## Quedarse en el viaje al guardar o borrar
- Cada cambio de la nube vuelve a armar la pantalla de Registro (los componentes están definidos dentro de `ExpenseTrackerApp`). Por eso el viaje que se está mirando se guarda en `openTripRef` (en `ExpenseTrackerApp`) y se restaura al volver a armarse. Se olvida al salir de Modo Viaje.
- Mismo límite de siempre: lo que estés escribiendo en un formulario sin guardar se pierde si en ese momento llega un cambio de la nube.

## Quitar un activo desde un mes (Inversiones)
- Tocá el nombre del activo → "¿Lo vendiste o ya no lo tenés?" → elegí el mes → "Quitar desde este mes". El mes sugerido es el siguiente a su último valor cargado.
- Desde ese mes el activo ya no aparece en la tarjeta del mes, no suma al total y no aparece en los años siguientes. Los meses anteriores quedan igual. Se puede deshacer desde el aviso o con "Volver a tenerlo".

## Quitar un activo de un solo mes (Inversiones)
- Tocá el nombre del activo → "Meses en los que no está": tocá los meses que quieras (se tachan en rojo); volvé a tocarlos para recuperarlos.
- Se guarda en el activo como `fuera: ['2026-07', ...]`. Esos meses no se listan, no suman al total ni piden valor. Si el activo tenía un valor cargado en ese mes, se conserva y vuelve al recuperar el mes.
- "Quitar desde este mes" (ex "vendido") sigue existiendo para quitarlo de ahí en adelante.
