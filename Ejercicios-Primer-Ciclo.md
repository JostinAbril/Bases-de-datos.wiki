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