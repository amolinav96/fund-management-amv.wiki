Escriba las consultas SQL correspondientes, para ello, tenga en cuenta la base de datos llamada “EL CLIENTE” la cual tiene las siguientes tablas (tenga en cuenta que se puede presentar el caso de que no todas las sucursales ofrecen los mismos productos).

![image](https://github.com/user-attachments/assets/d2a0068b-5f0a-4d1d-83ea-d9ef4c079dea)

Obtener los nombres de los clientes los cuales tienen inscrito algún producto disponible sólo en las sucursales que visitan.

![image](https://github.com/user-attachments/assets/ef4266e7-3fd9-4a3d-9075-0adaeb953be3)


Respuesta:
SELECT DISTINCT c.nombre, c.apellidos
FROM cliente c
JOIN inscripcion i ON c.id = i.idCliente
JOIN disponibilidad d ON i.idProducto = d.idProducto
JOIN visitan v ON c.id = v.idCliente AND d.idSucursal = v.idSucursal;

![image](https://github.com/user-attachments/assets/1d230d66-61e2-46eb-9a45-c36cc40d6e79)


INSERT INTO cliente (id, nombre, apellidos, ciudad) 
VALUES (1, 'Juan', 'Pérez', 'Bogotá'),
	   (2, 'María', 'Gómez', 'Medellín'),
       (3, 'Carlos', 'Sánchez', 'Cali'),
       (4, 'Ana', 'Martínez', 'Barranquilla');

INSERT INTO producto (id, nombre, tipoProducto) 
VALUES (1, 'Televisor', 'Electrodoméstico'),
       (2, 'Lavadora', 'Electrodoméstico'),
       (3, 'Celular', 'Tecnología'),
       (4, 'Laptop', 'Tecnología');

INSERT INTO sucursal (id, nombre, ciudad) 
VALUES (1, 'Sucursal Bogotá', 'Bogotá'),
       (2, 'Sucursal Medellín', 'Medellín'),
       (3, 'Sucursal Cali', 'Cali'),
       (4, 'Sucursal Barranquilla', 'Barranquilla');

INSERT INTO inscripcion (idProducto, idCliente) 
VALUES 
(1, 1), -- Juan está inscrito en el producto Televisor
(2, 2), -- María está inscrita en el producto Lavadora
(3, 3), -- Carlos está inscrito en el producto Celular
(4, 4); -- Ana está inscrita en el producto Laptop

INSERT INTO disponibilidad (idSucursal, idProducto) 
VALUES 
(1, 1), -- Televisor disponible en Sucursal Bogotá
(2, 2), -- Lavadora disponible en Sucursal Medellín
(3, 3), -- Celular disponible en Sucursal Cali
(4, 4), -- Laptop disponible en Sucursal Barranquilla
(1, 3), -- Celular también disponible en Sucursal Bogotá
(2, 1); -- Televisor también disponible en Sucursal Medellín

INSERT INTO visitan (idSucursal, idCliente, fechaVisita) 
VALUES 
(1, 1, '2023-10-01'), -- Juan visitó la Sucursal Bogotá
(2, 2, '2023-09-15'), -- María visitó la Sucursal Medellín
(3, 3, '2023-08-20'), -- Carlos visitó la Sucursal Cali
(4, 4, '2023-07-30'), -- Ana visitó la Sucursal Barranquilla
(1, 3, '2023-10-02'), -- Carlos también visitó la Sucursal Bogotá
(2, 1, '2023-09-10'); -- Juan también visitó la Sucursal Medellín