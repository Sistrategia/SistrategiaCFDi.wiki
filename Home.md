Welcome to the SistrategiaCFDi wiki!

| | Columna | Tipo | Descripción |
| --- | --- | --- | --- |
| **PK** | **comprobante_id** | **int** | Llave primaria interna en la base de datos, no deberá exponerse en la API ni en la aplicación. |
|  | **public_key** | **uniqueidentifier** | Llave pública para identificar al comprobante, esta puede ser utilizada en la API o en la aplicación. |
| FK | owner_id | int |  |

| | Columna | Tipo | Requerido | Descripción |
| :---: | --- | --- | :---: | --- |
| **PK** | **comprobante_id** | **int** | **not null** | Llave primaria interna en la base de datos, no deberá exponerse en la API ni en la aplicación. |
|  | public_key | uniqueidentifier | not null | Llave pública para identificar al comprobante, esta puede ser utilizada en la API o en la aplicación. |
| FK | owner_id | int |  | Llave foránea para el dueño del comprobante en la aplicación. |
