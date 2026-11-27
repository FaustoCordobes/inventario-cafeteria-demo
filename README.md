# Stock Claro — Inventario para cafeterías (demo)

Demo de un solo archivo (`index.html`) para mostrar a cafeterías y locales gastronómicos cómo controlar el stock sin planillas. Los datos son de ejemplo («Café Cerro Azul») y se guardan solo en el navegador.

## Qué hace

- **Ventas del día:** cada producto vendido descuenta solo los insumos de su receta (café, leche, vaso, tapa…). Se puede deshacer la última venta.
- **Stock por movimientos:** compras, ventas, desperdicio y ajustes quedan registrados con fecha, motivo y quién lo hizo.
- **Mínimos y alertas:** estado «Bien / Pedir pronto / Bajo el mínimo» y cuántos días te alcanza según el consumo de los últimos 7 días.
- **Compras:** pedido sugerido por proveedor, redondeado al paquete, que se manda por WhatsApp. Al recibir el pedido se actualizan el stock, el precio y el vencimiento.
- **Vencimientos:** los productos frescos entran por lote con su fecha; las ventas usan primero lo que vence antes (FIFO).
- **Conteo físico ciego:** el empleado cuenta sin ver lo que «debería haber»; el dueño ve la diferencia en unidades y en pesos y la aprueba.
- **Desperdicio:** se registra con motivo y muestra cuánta plata se perdió en el mes.
- **Roles:** dueño/encargado o empleado; el empleado no ve costos.
- **Exportación:** los movimientos se descargan en CSV (listo para Excel).

## Cómo verla

Abrí `index.html` en el navegador o activá GitHub Pages (Settings → Pages → Branch `main` / root).

## Versión completa

En una versión para un local real, las ventas llegan del POS o la caja, hay usuarios con contraseña, varias sucursales y una base de datos en la nube.

---

Propiedad de Cordobes Fausto · F-C Web Studio · [Consultar por WhatsApp](https://wa.me/542944242906)
