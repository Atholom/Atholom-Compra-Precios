# Atholom Compra · precios abiertos

Repositorio exclusivamente de datos públicos. No contiene el código de la aplicación, cuentas, ubicaciones personales, tickets ni listas de compra de sus usuarios.

## Fuente y licencia

**Fuente:** [OpenCesta](https://github.com/ruvelro/opencesta), [ediciones originales diarias](https://github.com/ruvelro/opencesta/releases). Este espejo transforma las columnas de precios y formatos de Parquet a JSON, conservando cadena, zona y fecha de captura. La base derivada `latest.json` se distribuye bajo [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), igual que la fuente. Se facilita gratuitamente y no se revende. Las marcas y fichas pertenecen a sus titulares; no existe afiliación con los supermercados.

- `manifest.json` indica la fecha de captura, número de filas, zonas y SHA-256 del archivo.
- `latest.json` contiene las observaciones publicadas más recientes que hayan superado las comprobaciones.
- Actualización automática: dos comprobaciones diarias de la última edición (15:17 y 21:17 UTC); si falla o falta una zona no se sustituye el último resultado válido.
- Las zonas se identifican con el código de la fuente. No garantizamos el precio ni existencias de una sucursal concreta, ni ofertas personalizadas. Los precios al peso son referencias de presupuesto y deben verificarse al comprar.

No consultamos pedidos, cuentas ni APIs privadas de los supermercados. La actualización utiliza exclusivamente el conjunto de datos publicado por OpenCesta. Para solicitudes de retirada o correcciones, utilizar Issues.
