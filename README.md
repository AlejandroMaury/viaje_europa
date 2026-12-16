# Viaje a Europa · 2 personas

App local en un solo archivo (`index.html`). Descárgalo y ábrelo con doble clic en el navegador.

- **Fechas**: llegada a Madrid y regreso a Colombia; totaliza las noches del viaje, las compara con las asignadas a los destinos y avisa si te pasas o si sobran.
- **Destinos**: agregar, editar, eliminar y reordenar; "Organizar ruta" calcula el orden más corto desde la ciudad de inicio (distancia en línea recta). Cada destino muestra sus fechas según el orden y las noches.
- **Transporte**: para cada trayecto (destino 1 → 2, 2 → 3…) eliges Tren, Avión, Bus o Carro alquilado; se resume el conteo y en el mapa cada tramo toma un color.
- **Presupuesto**: cada ítem tiene categoría, moneda (EUR/COP), método de pago (TC / Ahorros / Cash) y tres valores: **Ppto** (lo pensado), **Ref. web** (referencia de precios en internet) y **Real** (lo pagado). TRM editable.
- **Validar con Claude**: "Copiar plan para validar" genera un texto con ruta, fechas y costos para pegarlo en el chat; la respuesta (JSON de referencias) se carga con "Importar ref. web".
- **Resumen**: ppto, ref. web, gasto real, desviación real vs ppto, proyección final, por persona, por día, por categoría y por método de pago, en EUR y COP.

## En el celular
Abre https://alejandromaury.github.io/viaje_europa/ y agrégala a la pantalla de inicio (iPhone: Safari → Compartir → "Agregar a inicio"; Android: Chrome → ⋮ → "Instalar app"). Así abre sin internet; el mapa y la búsqueda de ciudades nuevas sí necesitan conexión.

Los datos se guardan en el navegador (localStorage). Cada dispositivo tiene sus propios datos: usa "Exportar respaldo" / "Importar respaldo" para pasarlos entre PC y celular.
