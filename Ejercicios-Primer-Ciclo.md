# **Consultas basicas**

## Ejercicio 1: 
Mostrar todos los clientes en la tabla "Cliente".

### Codigo:
`SELECT * FROM CLIENTEPLSQL;`

### Explicacion:
Esta consulta solicita que se muestren todas las filas de información almacenada en esa tabla CLIENTEPLSQL. Cada fila representa un registro de cliente, y el asterisco (*) significa que queremos seleccionar todas las columnas de datos disponibles para cada uno de esos clientes.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/7a15d4c9-d831-4ea7-8da8-1564431ddb48)


## Ejercicio 2:
Mostrar todos los autos en la tabla "Auto".

### Codigo:
`SELECT * FROM AUTOPLSQL;`

### Explicacion:
Esta consulta solicita que se muestren todas las filas de información almacenada en esa tabla AUTOPLSQL. Cada fila representa un registro de vehiculo, y el asterisco (*) significa que queremos seleccionar todas las columnas de datos disponibles para cada uno de esos vehiculos.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/2cd6dd11-5c63-4cda-b0c6-67960d9a2f45)

## Ejercicio 3: 
Mostrar todos los alquileres en la tabla "Alquiler".

### Codigo:
`SELECT * FROM ALQUILERPLSQL;`

### Explicacion:
Esta consulta solicita que se muestren todas las filas de información almacenada en la tabla ALQUILERPLSQL. Cada fila representa un registro de aquiler, y el asterisco (*) significa que queremos seleccionar todas las columnas de datos disponibles para cada uno de esos alquileres.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/d42e889d-579a-4a3e-a594-e735b5ec7232)


## Ejercicio 4: 
Mostrar todas las sucursales en la tabla "Sucursal".

### Codigo:
`SELECT * FROM SUCURSALPLSQL;`

### Explicacion:
Esta consulta solicita que se muestren todas las filas de información almacenada en la tabla SUCURSALPLSQL. Cada fila representa un registro de una sucursal, y el asterisco (*) significa que queremos seleccionar todas las columnas de datos disponibles para cada una de esas sucursales.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/2caaf374-5395-4bd4-807d-ff6a4f9f34c4)



## Ejercicio 5: 
Mostrar todas las reservas en la tabla "Reserva".

### Codigo:
`SELECT * FROM RESERVAPLSQL;`

### Explicacion:
Esta consulta solicita que se muestren todas las filas de información almacenada en la tabla RESERVAPLSQL. Cada fila representa un registro de una reserva, y el asterisco (*) significa que queremos seleccionar todas las columnas de datos disponibles para cada una de esas reservas.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/5f4667cb-b220-4ba1-b0b9-d81b207cf535)

# **Filtros y Ordenamiento**

## Ejercicio 6: 
Mostrar los clientes que se llaman "Juan".

### Codigo:
`SELECT * FROM CLIENTEPLSQL WHERE NOMBRE LIKE '%Juan%';`

### Explicacion:
La consulta busca y recupera todos los registros de la tabla "CLIENTEPLSQL" donde el valor en la columna "NOMBRE" contiene la cadena "Juan" en cualquier parte de su contenido. El operador "LIKE" con los signos de porcentaje (%) al principio y al final de "Juan" se utiliza para encontrar coincidencias parciales, lo que significa que recuperará todos los registros que contengan la palabra "Juan" en cualquier posición dentro del campo de nombre. 

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/427bd19e-b758-4d11-bd03-8d9266c68463)


## Ejercicio 7: 
Mostrar los autos de marca "Toyota".

### Codigo:
`SELECT * FROM AUTOPLSQL WHERE MARCA = 'Toyota';`

### Explicacion:
La consulta busca y recupera todos los registros de la tabla "AUTOPLSQL" donde el valor en la columna "MARCA" es igual a "Toyota". En otras palabras, esta consulta selecciona todos los registros de automóviles que son de la marca "Toyota", y en este caso en especifico no se encontro ningun registro que cumpla con la condicion de que sea de la marca "Toyota"

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/b43a5e53-45a8-4e29-b328-5d4bce16a52a)



## Ejercicio 8: 
Mostrar los alquileres que ocurrieron después de una fecha específica.

### Codigo:
`SELECT * FROM ALQUILERPLSQL WHERE FECHA_INICIO >= '07-04-23';`

### Explicacion:
La consulta busca y recupera todos los registros de la tabla "ALQUILERPLSQL" donde el valor en la columna "FECHA_INICIO" sea igual o posterior a la fecha '07-04-23'. Esta consulta se utiliza para seleccionar todos los registros de alquiler que hayan comenzado en o después del 7 de abril de 2023.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/0cc391e8-2d74-4344-96dd-67bc095caa36)


## Ejercicio 9: 
Mostrar las sucursales ubicadas en "Madrid".

### Codigo:
`SELECT * FROM SUCURSALPLSQL WHERE PAIS LIKE '%Madrid%';`

### Explicacion:
La consulta busca y recupera todos los registros de la tabla "SUCURSALPLSQL" donde el valor en la columna "PAIS" contiene la cadena "Madrid" en cualquier parte de su contenido. El operador "LIKE" con los signos de porcentaje (%) al principio y al final de "Madrid" se utiliza para encontrar coincidencias parciales, lo que significa que recuperará todos los registros de sucursales cuyo país incluya "Madrid" en cualquier posición dentro del campo de país en la base de datos.   En este caso tampoco hay registros de ninguna sucursal en "Madrid".

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/d0dd1f49-7e21-482e-8b7d-aeba450a4bff)


## Ejercicio 10: 
Mostrar las reservas realizadas por un cliente específico.

### Codigo:
`SELECT * FROM RESERVAPLSQL WHERE ID_CLIENTE = '16';`

### Explicacion:
La consulta busca y recupera todos los registros de la tabla "RESERVAPLSQL" donde el valor en la columna "ID_CLIENTE" sea igual a '16'. Esta consulta se utiliza para seleccionar todos los registros de reservas que están asociados al cliente con un ID igual a 16 en la base de datos. 

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/4f621355-b06f-4c30-9833-b62b1bfd5fc3)


# **Join y Relaciones**

## Ejercicio 11: 
Mostrar los alquileres con los nombres de los clientes y las marcas de los autos.

### Codigo:
```
`SELECT
ID_ALQUILER,
FECHA_INICIO,
FECHA_FIN,
CLIENTEPLSQL.NOMBRE AS Nombre_cliente,
AUTOPLSQL.MARCA AS Marca_auto
FROM ALQUILERPLSQL
INNER JOIN CLIENTEPLSQL ON ALQUILERPLSQL.ID_CLIENTE = CLIENTEPLSQL.ID_CLIENTE
INNER JOIN AUTOPLSQL ON ALQUILERPLSQL.ID_AUTO = AUTOPLSQL.ID_AUTO;`
```

### Explicacion:
Esta consulta SQL combina datos de varias tablas para obtener información específica sobre alquileres. Se seleccionan las columnas ID_ALQUILER, FECHA_INICIO y FECHA_FIN de la tabla "ALQUILERPLSQL". Además, se obtiene el nombre del cliente de la tabla "CLIENTEPLSQL" y la marca del automóvil de la tabla "AUTOPLSQL".

La parte "INNER JOIN" se utiliza para unir las tablas de manera que los registros en la tabla "ALQUILERPLSQL" con el mismo ID de cliente en la tabla "CLIENTEPLSQL" y el mismo ID de automóvil en la tabla "AUTOPLSQL" se combinen. Esto permite vincular información relacionada en estas tablas y mostrarla en la misma fila de resultados. En resumen, esta consulta proporciona información detallada sobre los alquileres, incluyendo el nombre del cliente y la marca del automóvil asociados a cada alquiler.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/1cb9f39e-01ef-417c-8012-145a8795c9ee)