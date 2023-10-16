## Ejercicio 31

### Codigo:
```
`SELECT * FROM ClientePLSQL;`
```

### Explicacion:
Esta consulta SQL recupera todos los registros de la tabla "ClientePLSQL". Muestra todos los datos almacenados en esa tabla, lo que incluirá información de todos los clientes registrados en la base de datos, como el ID, nombre, direccion y números de teléfono.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/b13117cb-e9c4-4521-9515-383d0c8ae11a)


## Ejercicio 32

### Codigo:
```
`SELECT * FROM AutoPLSQL;`
```

### Explicacion:
Esta consulta SQL recupera todos los registros de la tabla "AutoPLSQL". Muestra todos los datos almacenados en esa tabla, lo que incluirá información sobre todos los automóviles registrados en la base de datos, como el ID, la marca, el modelo y el año de fabricación.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/202166c2-0a86-4eda-9895-258a6cbe7be2)



## Ejercicio 33

### Codigo:
```
`SELECT * FROM AlquilerPLSQL;`
```

### Explicacion:
Esta consulta SQL recupera todos los registros de la tabla "AlquilerPLSQL". Muestra todos los datos almacenados en esa tabla, lo que incluirá información sobre los alquileres realizados, como ID del alquiler, las fechas de inicio y finalización, ID del cliente, ID auto y el ID de reserva.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/7967b833-1cfc-4793-af15-7d9fedebc4b8)


## Ejercicio 34

### Codigo:
```
`SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente;`
```

### Explicacion:
En este punto la consulta genera un erro el cual no permite que se lleve a cabo correctamente ya que el alias "a" se usa para la tabla "AlquilerPLSQL," pero la columna "MODELO" se está buscando en lugar de la tabla "AutoPLSQL" en la cláusula "SELECT." Para solucionar este error, debes corregir el alias en la consulta para que se corresponda con la tabla que contiene la columna "MODELO." 

### Resultado de consulta:
- Antes de la correccion:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/f0d648f5-1c06-4c06-b2df-0ac635d8dbda)
- Despues de la correccion:

![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/f32f687f-e6ed-4031-a8c0-34fd2d654af2)


## Ejercicio 35

### Codigo:
```
`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto;`
```

### Explicacion:
Esta consulta SQL recupera la marca, modelo y año de los automóviles que han sido alquilados. Utiliza una operación "JOIN" para combinar la información de las tablas "AutoPLSQL" y "AlquilerPLSQL" mediante el ID de automóvil. El resultado será una lista de automóviles que han sido alquilados, junto con información detallada sobre su marca, modelo y año de fabricación.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/a1ec2aee-4092-459d-80d0-c39908b59f45)



## Ejercicio 36

### Codigo:
```
`SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1;`
```

### Explicacion:
Esta consulta SQL recupera todos los registros de la tabla "AlquilerPLSQL" donde el valor de "id_cliente" es igual a 1. Muestra todos los alquileres relacionados con el cliente cuyo ID es 1 en la base de datos.  En este caso no hay registros del cliente con ID 1.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/e6f16860-b0d4-4de5-a587-99df37b5da18)


## Ejercicio 37

### Codigo:
```
`SELECT * FROM AlquilerPLSQL WHERE id_auto = 1;`
```

### Explicacion:
Esta consulta SQL recupera todos los registros de la tabla "AlquilerPLSQL" donde el valor de "id_auto" es igual a 1. Muestra todos los alquileres que involucran el automóvil con un ID igual a 1 en la base de datos.  En este caso no hay registros del auto con ID 1.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/131468b0-c54c-463b-9ca7-71238e718954)


## Ejercicio 38

### Codigo:
```
`SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1;`
```

### Explicacion:
En esta consulta se genera un error ya que en la tabla AlquilerPLSQL no hay ninguna columna que tenga el nombre id_sucursal por lo tanto la consulta se esta haciendo en la tabla equivocada.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/4c0a632a-2ab2-4b0e-958e-4c8cd3bc2f2f)


## Ejercicio 39

### Codigo:
```
`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27';`
```

### Explicacion:
En esta consulta se genera un error ya que en la tabla AlquilerPLSQL las fechas de inicio y las fechas de fin estan en el formato dia-mes-año y en esta consulta se esta haciendo en un formato año-mes-dia lo cual produce un error.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/118cf49c-eb18-4c5f-a85c-7788fb499282)


## Ejercicio 40

### Codigo:
```
`SELECT COUNT(*) FROM AlquilerPLSQL;`
```

### Explicacion:
Esta consulta SQL devuelve el recuento total de registros en la tabla "AlquilerPLSQL". Te proporcionará el número total de registros o filas de datos que existen en la tabla de alquileres en la base de datos. Determina la cantidad total de alquileres registrados en el sistema.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/2c98c75f-8d58-4384-ba23-254ffff607cf)


## Ejercicio 41

### Codigo:
```
`SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';`
```

### Explicacion:
Esta consulta presenta un problema al intentar combinar 'AlquilerPLSQL' y 'SucursalPLSQL' debido a la falta de una clave externa que establezca una relación entre estas dos tablas lo cual nos presenta un error al momento de intentar realizar la consulta.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/966bcfae-66d8-48f6-aee1-909bf7de5c9e)


## Ejercicio 42

### Codigo:
```
`SELECT a.marca, a.modelo FROM AutoPLSQL a`
```

### Explicacion:
Esta consulta SQL selecciona la marca y el modelo de todos los automóviles en la tabla "AutoPLSQL" y muestra estos datos en el resultado. Te proporciona una lista de todas las marcas y modelos de automóviles registrados en la base de datos.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/411c12cb-b96d-4522-ade7-f453b8e31ddd)


## Ejercicio 43

### Codigo:
```
`JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHER al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';`
```

### Explicacion:
Se ve un claro error el cual es el de sintaxis dado que el JOIN y el WHERE no tienen antes un SELECT para ser parte de una consulta, lo cual produce error y no tiene sentido esta consulta.

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/84a82bb8-ce0c-4faf-a1f1-a50324039b11)


## Ejercicio 44

### Codigo:
```
`SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;`
```

### Explicacion:
La consulta selecciona todos los registros de la tabla "AlquilerPLSQL" en los que la diferencia entre la fecha de finalización ("fecha_fin") y la fecha de inicio ("fecha_inicio") es mayor que 7 días. En otras palabras, busca alquileres que tengan una duración de más de una semana (7 días).

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/aa568c31-aa54-4c87-88ec-3d86e04b8c88)



## Ejercicio 45

### Codigo:
```
`SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;`
```

### Explicacion:
El error en esta consulta es que la cláusula "LIMIT" no es compatible con SQL estándar, por lo tanto se genera una incompatibilidad.   La consulta busca encontrar el nombre del cliente que ha realizado la mayor cantidad de alquileres. 

### Resultado de consulta:
- Con incompatibilidad:

![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/3dc966ef-b1c7-40b5-ab8f-d37806a4b197)

- Compatible:

![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/b982ece7-6277-4790-9dc1-c9d573e6fa86)


## Ejercicio 46

### Codigo:
```
`SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;`
```

### Explicacion:
Nuevamente como en el punto anterior el error en esta consulta es que la cláusula "LIMIT" no es compatible con SQL estándar, por lo tanto se genera una incompatibilidad.   La consulta está buscando encontrar la marca y el modelo del automóvil que ha sido alquilado la mayor cantidad de veces. 

### Resultado de consulta:
- Con incompatibilidad:

![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/dd0d4229-c6b4-4b5b-adb1-a05b631b9e74)

- Compatible:

![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/b2f6ec53-6019-4a6b-9d05-e7f9f02c9ff0)



## Ejercicio 47

### Codigo:
```
`SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;`
```

### Explicacion:
Nuevamente como en el punto anterior el error en esta consulta es que la cláusula "LIMIT" no es compatible con SQL estándar, por lo tanto se genera una incompatibilidad.   La consulta busca encontrar el nombre de la sucursal con la mayor cantidad de alquileres. 

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/9a1d9787-16f5-494f-966f-ac46e3006bc9)



## Ejercicio 48

### Codigo:
```
`SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`
```

### Explicacion:
Nuevamente como en el punto anterior el error en esta consulta es que la cláusula "LIMIT" no es compatible con SQL estándar, por lo tanto se genera una incompatibilidad.   La consulta busca determinar el mes con el mayor número de alquileres registrados en la tabla "AlquilerPLSQL". 

### Resultado de consulta:

- Con incompatibilidad:

![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/ccf35c59-de36-4c8c-8cb8-7ca59e42b4c6)

- Compatible:

![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/2ba2b460-9e9b-409a-bedf-ee2177e215df)



## Ejercicio 49

### Codigo:
```
`SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`
```

### Explicacion:
Nuevamente como en el punto anterior el error en esta consulta es que la cláusula "LIMIT" no es compatible con SQL estándar, por lo tanto se genera una incompatibilidad.   Esta consulta corregida buscará el día de la semana con la mayor cantidad de alquileres en la tabla "AlquilerPLSQL". 

### Resultado de consulta:

![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/9b0f8610-e477-4b10-bd0d-7675f5f58dea)


## Ejercicio 50

### Codigo:
```
`SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;`
```

### Explicacion:
Nuevamente como en el punto anterior el error en esta consulta es que la cláusula "LIMIT" no es compatible con SQL estándar, por lo tanto se genera una incompatibilidad y tambien la columna por la cual quiere ordenar los valores en orden descendente no existe y eso tambien genera un error que no es de compatibilidad.   La consulta selecciona todos los registros de la tabla "AlquilerPLSQL" y los ordena en orden descendente según el valor de la columna "precio"

### Resultado de consulta:
![image](https://github.com/JostinAbril/Bases-de-datos/assets/98104458/a41c6c79-64a9-42ee-84eb-c0d66cd170d2)