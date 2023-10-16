Este cuaderno tiene 100 ejercicios que nos ayudarán a aprender cómo usar SQL en Oracle Developer. A continuación, mostramos el código que define la estructura de la base de datos que usamos para estos ejercicios.

```
-- Tabla de clientes

CREATE TABLE ClientePLSQL (
    id_cliente NUMBER PRIMARY KEY,
    nombre VARCHAR2(50),
    direccion VARCHAR2(100),
    telefono VARCHAR2(15)
);

-- Tabla de autos

CREATE TABLE AutoPLSQL (
    id_auto NUMBER PRIMARY KEY,
    marca VARCHAR2(50),
    modelo VARCHAR2(50),
    ano NUMBER
);

-- Tabla de alquileres

CREATE TABLE AlquilerPLSQL (
    id_alquiler NUMBER PRIMARY KEY,
    id_cliente NUMBER,
    id_auto NUMBER,
    fecha_inicio DATE,
    fecha_fin DATE,
    id_reserva NUMBER,
    FOREIGN KEY (id_cliente) REFERENCES ClientePLSQL(id_cliente),
    FOREIGN KEY (id_auto) REFERENCES AutoPLSQL(id_auto),
    FOREIGN KEY (id_reserva) REFERENCES ReservaPLSQL(id_reserva)
);

-- Tabla de sucursales

CREATE TABLE SucursalPLSQL (
    id_sucursal NUMBER PRIMARY KEY,
    nombre VARCHAR2(50),
    ciudad VARCHAR2(50),
    pais VARCHAR2(50)
);

-- Tabla de reservas

CREATE TABLE ReservaPLSQL (
    id_reserva NUMBER PRIMARY KEY,
    id_cliente NUMBER,
    id_sucursal NUMBER,
    fecha_reserva DATE,
    FOREIGN KEY (id_cliente) REFERENCES ClientePLSQL(id_cliente),
    FOREIGN KEY (id_sucursal) REFERENCES SucursalPLSQL(id_sucursal)
);
```