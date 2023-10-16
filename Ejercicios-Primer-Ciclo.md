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


## Ejercicio 12: 
Mostrar los clientes que han realizado reservas en una sucursal específica.

### Codigo:
```
`SELECT c.NOMBRE
FROM CLIENTEPLSQL c
JOIN RESERVAPLSQL r ON c.ID_CLIENTE = r.ID_CLIENTE
JOIN SUCURSALPLSQL s ON r.ID_SUCURSAL = s.ID_SUCURSAL
WHERE s.NOMBRE = 'Neal-Smith ';`
```

### Explicacion:
Esta consulta SQL selecciona el nombre de los clientes que han realizado reservas en la sucursal con el nombre 'Neal-Smith'. Para lograrlo, se emplean tres tablas: "CLIENTEPLSQL" (alias 'c') que contiene información sobre los clientes, "RESERVAPLSQL" (alias 'r') que almacena datos de las reservas, y "SUCURSALPLSQL" (alias 's') que contiene información sobre las sucursales.

Se utilizan las cláusulas JOIN para relacionar estas tablas a través de sus identificadores correspondientes (ID_CLIENTE e ID_SUCURSAL). Luego, se aplica una condición WHERE para seleccionar solo las filas donde el nombre de la sucursal sea 'Neal-Smith'. Finalmente, se selecciona el nombre del cliente que cumple con esta condición. La consulta devolverá una lista de nombres de clientes que han hecho reservas en la sucursal 'Neal-Smith'.   En este caso solo una persona ha realizado reservas en la sucursal "Neal-Smith".

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/0e76693c-a58e-46fb-b136-bc7840e1e3c9)


## Ejercicio 13: 
Mostrar los autos que han sido alquilados junto con los nombres de los clientes.

### Codigo:
```
`SELECT
    CLIENTEPLSQL.NOMBRE AS NOMBRE_CLIENTE,
    AUTOPLSQL.MARCA AS MARCA_AUTO,
    AUTOPLSQL.MODELO AS MODELO_AUTO,
    AUTOPLSQL.ANO AS ANO_AUTO
FROM
    ALQUILERPLSQL
    JOIN CLIENTEPLSQL ON ALQUILERPLSQL.ID_CLIENTE = CLIENTEPLSQL.ID_CLIENTE
    JOIN AUTOPLSQL ON ALQUILERPLSQL.ID_AUTO = AUTOPLSQL.ID_AUTO;`
```

### Explicacion:
Esta consulta SQL combina datos de tres tablas: "ALQUILERPLSQL," "CLIENTEPLSQL," y "AUTOPLSQL" para obtener información relacionada con los alquileres de automóviles.

Las cláusulas JOIN se utilizan para relacionar las tablas a través de sus identificadores correspondientes (ID_CLIENTE e ID_AUTO). Esto permite combinar información de clientes y automóviles relacionada con cada alquiler. En resumen, esta consulta proporciona detalles sobre los alquileres, incluyendo el nombre del cliente y las características del automóvil alquilado, como la marca, el modelo y el año.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/0ea7b9fc-050f-4911-b4c9-2c10da1f761c)


## Ejercicio 14: 
Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales.

### Codigo:
```
`SELECT
    CLIENTEPLSQL.NOMBRE AS NOMBRE_CLIENTE,
    SUCURSALPLSQL.CIUDAD AS CIUDAD_SUCURSAL,
    RESERVAPLSQL.*
FROM
    RESERVAPLSQL
    JOIN CLIENTEPLSQL ON RESERVAPLSQL.ID_CLIENTE = CLIENTEPLSQL.ID_CLIENTE
    JOIN SUCURSALPLSQL ON RESERVAPLSQL.ID_SUCURSAL = SUCURSALPLSQL.ID_SUCURSAL;`
```

### Explicacion:
Esta consulta SQL combina datos de tres tablas: "RESERVAPLSQL," "CLIENTEPLSQL," y "SUCURSALPLSQL" para obtener información relacionada con las reservas de automóviles.

Las cláusulas JOIN se utilizan para relacionar las tablas a través de sus identificadores correspondientes (ID_CLIENTE e ID_SUCURSAL). Esto permite combinar información de clientes, sucursales y detalles de las reservas. En resumen, esta consulta proporciona información detallada sobre las reservas de automóviles, incluyendo el nombre del cliente, la ciudad de la sucursal y todos los datos de la reserva.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/8ac7c4d3-a71c-4ae0-b145-81c05c83f277)


## Ejercicio 15: 
Mostrar los clientes que no han realizado ninguna reserva.

### Codigo:
```
`SELECT NOMBRE
FROM CLIENTEPLSQL
WHERE ID_CLIENTE NOT IN (SELECT ID_CLIENTE FROM RESERVAPLSQL);`
```

### Explicacion:
Esta consulta SQL recupera los nombres de clientes de la tabla "CLIENTEPLSQL" que no tienen registros de reservas en la tabla "RESERVAPLSQL". Utiliza la cláusula "WHERE ID_CLIENTE NOT IN (SELECT ID_CLIENTE FROM RESERVAPLSQL)" para filtrar los clientes cuyos identificadores (ID_CLIENTE) no se encuentran en la subconsulta que recopila los identificadores de clientes que han realizado reservas. En otras palabras, muestra los nombres de los clientes que no han realizado ninguna reserva en la base de datos.   En este caso solo una persona no ha realizado ninguna reserva.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/c22032e5-b041-4de7-85c7-72058ec5c699)


# **Agregación y Agrupamiento**

## Ejercicio 16:
Contar cuántos autos hay de cada marca en la tabla "Auto".

### Codigo:
```
`SELECT MARCA, COUNT(*) AS CANTIDAD
FROM AUTOPLSQL
GROUP BY MARCA;`
```

### Explicacion:
Esta consulta SQL se utiliza para contar cuántos automóviles hay en la tabla "AUTOPLSQL" para cada marca específica y mostrar la cantidad de automóviles de cada marca en un conjunto de resultados. Utiliza la cláusula "GROUP BY" para agrupar los automóviles por marca y la función "COUNT(*)" para contar cuántos automóviles pertenecen a cada marca. 

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/0f6997d9-8ba4-4dbf-8cd0-1ebb07f9269f)



## Ejercicio 17:
Calcular la duración promedio de los alquileres.

### Codigo:
```
`SELECT AVG(FECHA_FIN - FECHA_INICIO) AS DuracionPromedio
FROM ALQUILERPLSQL;`
```

### Explicacion:
La consulta calcula la duración promedio de los alquileres. Esta consulta resta las fechas de inicio de las fechas de finalización de los alquileres y calcula el promedio de esas diferencias. El resultado será la duración promedio de los alquileres en dias de las columnas "FECHA_INICIO" y "FECHA_FIN" en la tabla "ALQUILERPLSQL".

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/9d3d0f40-2abb-44b8-94e4-35e78e7c9de0)


## Ejercicio 18:
Mostrar el número total de reservas realizadas en cada sucursal.

### Codigo:
```
`SELECT SUCURSALPLSQL.NOMBRE AS NOMBRE_SUCURSAL, COUNT(RESERVAPLSQL.ID_RESERVA) AS TOTAL_RESERVAS
FROM SUCURSALPLSQL
LEFT JOIN RESERVAPLSQL ON SUCURSALPLSQL.ID_SUCURSAL = RESERVAPLSQL.ID_SUCURSAL
GROUP BY SUCURSALPLSQL.NOMBRE;`
```

### Explicacion:
Esta consulta SQL calcula el total de reservas para cada sucursal en la tabla "SUCURSALPLSQL". Utiliza un "LEFT JOIN" para asegurarse de que todas las sucursales se incluyan en el resultado, incluso si no tienen reservas. Luego, agrupa los resultados por el nombre de la sucursal y cuenta el número de reservas en cada una. El resultado será una lista que muestra el nombre de cada sucursal junto con la cantidad total de reservas realizadas en esa sucursal.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/3fb2dd0f-071b-48be-8d2f-3299368acba0)


## Ejercicio 19:
Encontrar el cliente que ha realizado la mayor cantidad de alquileres.

### Codigo:
```
`SELECT CLIENTEPLSQL.NOMBRE AS NOMBRE_CLIENTE
FROM CLIENTEPLSQL
JOIN ALQUILERPLSQL ON CLIENTEPLSQL.ID_CLIENTE = ALQUILERPLSQL.ID_CLIENTE
GROUP BY CLIENTEPLSQL.NOMBRE
ORDER BY COUNT(ALQUILERPLSQL.ID_ALQUILER) DESC
FETCH FIRST 1 ROW ONLY;`
```

### Explicacion:
Esta consulta SQL identifica y devuelve el nombre del cliente que ha realizado la mayor cantidad de alquileres. Primero, combina la información del cliente y los alquileres, luego agrupa los resultados por nombre de cliente y los ordena en orden descendente según la cantidad de alquileres. Finalmente, se recupera solo el primer cliente de esta lista ordenada, lo que nos da el cliente con más alquileres en la base de datos.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/d51b1886-8bb3-4607-a3e4-8497cccd9117)


## Ejercicio 20:
Calcular el promedio de años de los autos en la tabla "Auto".

### Codigo:
```
`SELECT AVG(ANO) AS PROMEDIO_AUTOS
FROM AUTOPLSQL;`
```

### Explicacion:
Esta consulta SQL calcula el promedio del año de fabricación de los autos en la tabla "AUTOPLSQL". Se utiliza la función AVG para sumar los valores de la columna "ANO" (que representa el año de fabricación de los autos) y luego se divide por el número total de registros en la tabla para obtener el promedio. El resultado será el año promedio de fabricación de los autos en la base de datos.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/12d11ce0-b3d8-41cf-a448-dab212db99cb)


# **Subconsultas**

## Ejercicio 21:
Mostrar los clientes que han realizado al menos una reserva.

### Codigo:
```
`SELECT DISTINCT CLIENTEPLSQL.NOMBRE
FROM CLIENTEPLSQL
INNER JOIN RESERVAPLSQL ON CLIENTEPLSQL.ID_CLIENTE = RESERVAPLSQL.ID_CLIENTE;`
```

### Explicacion:
Esta consulta SQL recupera los nombres de clientes que han realizado reservas en la tabla "RESERVAPLSQL". Utiliza una operación "INNER JOIN" para combinar la información de las tablas "CLIENTEPLSQL" y "RESERVAPLSQL" mediante el ID del cliente. La cláusula "DISTINCT" se utiliza para asegurarse de que no haya nombres duplicados en el resultado, lo que significa que se mostrará cada nombre de cliente solo una vez, incluso si han realizado múltiples reservas. La consulta proporcionará una lista de nombres de clientes que han realizado al menos una reserva en la base de datos.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/61d6b75c-cfe9-41d2-8f81-c14c8c6c4780)


## Ejercicio 22:
Mostrar los autos que no han sido alquilados aún.

### Codigo:
```
`SELECT *
FROM AUTOPLSQL
WHERE ID_AUTO NOT IN (SELECT ID_AUTO FROM ALQUILERPLSQL);`
```

### Explicacion:
Esta consulta SQL selecciona todos los registros de la tabla "AUTOPLSQL" para los cuales el ID de automóvil (ID_AUTO) no se encuentra en la subconsulta que recopila los ID de automóviles que están presentes en la tabla "ALQUILERPLSQL". En otras palabras, esta consulta devuelve una lista de automóviles que no han sido alquilados según los datos registrados en la tabla de alquileres.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/b29dfdda-a3fa-4b85-a486-b5f7fce379cb)



## Ejercicio 23:
Encontrar los clientes que han alquilado el mismo auto más de una vez.

### Codigo:
```
`SELECT CLIENTEPLSQL.NOMBRE
FROM CLIENTEPLSQL
INNER JOIN ALQUILERPLSQL ON CLIENTEPLSQL.ID_CLIENTE = ALQUILERPLSQL.ID_CLIENTE
GROUP BY CLIENTEPLSQL.NOMBRE
HAVING COUNT(ALQUILERPLSQL.ID_AUTO) > 1;`
```

### Explicacion:
Esta consulta SQL recupera los nombres de clientes que han realizado al menos dos alquileres. Utiliza un "INNER JOIN" para combinar la información de las tablas "CLIENTEPLSQL" y "ALQUILERPLSQL" mediante el ID del cliente y luego agrupa los resultados por el nombre del cliente con la cláusula "GROUP BY". La cláusula "HAVING COUNT(ALQUILERPLSQL.ID_AUTO) > 1" se utiliza para filtrar el resultado y mostrar solo los clientes que tienen un recuento de alquileres mayor que 1. En resumen, esta consulta proporcionará una lista de nombres de clientes que han realizado al menos dos alquileres del mismo auto en la base de datos.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/9d81fe52-6455-43cf-9917-f176033bd64f)


## Ejercicio 24:
Mostrar los clientes que han realizado alquileres en la misma ciudad en la que viven.

### Codigo:
```
`SELECT C.nombre AS nombre_cliente
FROM ClientePLSQL C
JOIN AlquilerPLSQL A ON C.id_cliente = A.id_cliente
JOIN ReservaPLSQL R ON A.id_reserva = R.id_reserva
JOIN SucursalPLSQL S ON R.id_sucursal = S.id_sucursal
WHERE C.direccion = S.ciudad;`
```

### Explicacion:
Esta consulta SQL recupera el nombre de los clientes que tienen una dirección que coincide con la ciudad de la sucursal de reserva. Se utiliza un "JOIN" para relacionar estas tablas a través de sus identificadores correspondientes. Luego, la condición "WHERE C.direccion = S.ciudad" se utiliza para filtrar los resultados y seleccionar solo los clientes cuyas direcciones coinciden con la ciudad de la sucursal de reserva.  En este caso ningun cliente a realizado una reserva en la misma ciudad en la que vive.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/4a9b6af7-f914-4c75-9b9e-84459dccf5ea)


## Ejercicio 25:
Encontrar los autos que han sido alquilados en la misma sucursal donde se realizó una reserva.

### Codigo:
```
`SELECT AUTOPLSQL.MARCA, AUTOPLSQL.MODELO
FROM AUTOPLSQL
INNER JOIN ALQUILERPLSQL ON AUTOPLSQL.ID_AUTO = ALQUILERPLSQL.ID_AUTO
INNER JOIN RESERVAPLSQL ON ALQUILERPLSQL.ID_RESERVA = RESERVAPLSQL.ID_RESERVA
WHERE ALQUILERPLSQL.ID_SUCURSAL = RESERVAPLSQL.ID_SUCURSAL;`
```

### Explicacion:
Esta consulta SQL selecciona la marca y el modelo de los automóviles que han sido alquilados en una sucursal que coincide con la sucursal de la reserva.  Se utilizan operaciones "INNER JOIN" para relacionar estas tablas a través de sus identificadores correspondientes. La condición "WHERE ALQUILERPLSQL.ID_SUCURSAL = RESERVAPLSQL.ID_SUCURSAL" se utiliza para filtrar los resultados y seleccionar solo aquellos automóviles que han sido alquilados en la misma sucursal en la que se realizó la reserva. El resultado mostrará la marca y el modelo de estos automóviles.

### Resultado de consulta:
En este caso hice varios intentos y la consulta sale con error a pesar de que revisarlo detenidamente.


# **Actualizaciones y Eliminaciones**

## Ejercicio 26:
Actualizar la dirección de un cliente específico.

### Codigo:
```
`UPDATE CLIENTEPLSQL
SET DIRECCION = '0381 Sanchez Shoal, West Victoria, California 01603'
WHERE ID_CLIENTE = '241';`
```

### Explicacion:
Esta consulta SQL es una instrucción de actualización que modifica la dirección del cliente con el ID 241 en la tabla "CLIENTEPLSQL." La nueva dirección que estamos asignando al cliente es '0381 Sanchez Shoal, West Victoria, California 01603'. Esto significa que hemos actualizado la información del cliente para reflejar esta nueva dirección.

### Resultado de consulta:
- Direccion original
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/35bfde03-6138-4451-944e-644256a163aa)
- Direccion actualizada
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/5b604598-6f0b-4495-9fb1-22f7e91c980e)



## Ejercicio 27:
Eliminar un auto de la tabla "Auto".

### Codigo:
```
`DELETE FROM AUTOPLSQL
WHERE ID_AUTO = 516;`
```
### Explicacion:
Esta consulta SQL es una instrucción de eliminación que eliminará el registro de la tabla "AUTOPLSQL" donde el valor de "ID_AUTO" sea igual a 516. Esto significa que se eliminará el automóvil con el ID 516 de la base de datos. 

### Resultado de consulta:
- Antes de eliminar el registro:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/305108e2-c2e3-45dc-87a0-8c18761192b2)
- Despues de eliminar el registro:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/cd31df3b-5db4-40e5-8ce0-5a36ae42b407)


## Ejercicio 28:
Marcar una reserva como completada actualizando la fecha de fin.

### Codigo:
```
`UPDATE ALQUILERPLSQL
SET FECHA_FIN = '29/09/23'
WHERE ID_RESERVA = 116;`
```
### Explicacion:
Esta consulta SQL es una instrucción de actualización que modifica la fecha de finalización del alquiler con el ID de reserva 116 en la tabla "ALQUILERPLSQL". La nueva fecha de finalización que se asigna es '29/09/23'. 

### Resultado de consulta:
- Antes de la actualizacion:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/08caedef-499f-479d-bf08-31a15e12ab2f)
- Despues de la actualizacion:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/7299e10a-1ccd-4346-a565-a28ed8564279)



## Ejercicio 29:
Eliminar todas las reservas realizadas por un cliente específico.

### Codigo:
```
`DELETE FROM ALQUILERPLSQL
WHERE ID_CLIENTE = 642;`
```
### Explicacion:
Esta consulta SQL es una instrucción de eliminación que eliminará todos los registros de la tabla "ALQUILERPLSQL" donde el valor de "ID_CLIENTE" sea igual a 642. Esto significa que se eliminarán todos los registros de alquiler relacionados con el cliente con el ID 642 de la base de datos.

### Resultado de consulta:
- Antes de eliminar:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/08380c71-a36e-42a8-812b-91be1df3313a)
- Despues de eliminar:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/1b1d3fa7-9bf3-4178-8711-435a81169b1a)




## Ejercicio 30:
Actualizar el año de un auto en la tabla "Auto".

### Codigo:
```
`UPDATE AUTOPLSQL
SET ANO = 2007
WHERE ID_AUTO = 935;`
```
### Explicacion:
Esta consulta SQL es una instrucción de actualización que modifica el año de fabricación del automóvil con el ID 935 en la tabla "AUTOPLSQL". La nueva fecha de fabricación que se asigna es '2007'. Esto significa que se está actualizando la información del automóvil para reflejar este nuevo año de fabricación.

### Resultado de consulta:
- Antes de actualizar:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/5f837dca-c68d-455e-b857-b78b40f80d7a)
- Despues de actualizar:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/e29d6e08-d4bc-40fe-86e0-957e8f4d2528)