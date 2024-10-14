-- 1. Identificar los productos asociados a cada proveedor
SELECT Productos.Nombre as Nombre_Proveedor 
FROM Productos
LEFT JOIN Ventas ON Productos.ID = Proveedor.ID_Producto
WHERE Producto.ID IS NULL;

-- 2. Identificar el valor promedio de todas las ventas
SELECT UPPER( Valor.proucto)
FROM Ventas
JOIN Productos ON valor.ID = Productos.ID_Proveedor
LEFT JOIN Ventas ON Productos.ID = Ventas.ID_Producto
WHERE Ventas.ID IS NULL

-- 3. Identificar los tres (o más) días en el que se registran mayor número de productos vendidos
SELECT Productos.Nombre as Venta_dia
FROM Productos
LEFT JOIN Ventas ON Clientes.ID = Ventas.ID_Cliente
WHERE Ventas.ID IS NULL;

-- 4. Identificar los tres (o más) clientes que registran mayores ventas.
SELECT Clientes.Nombre as Nombre_Cliente, 
FROM Clientes
JOIN Ventas ON Clientes.ID = Ventas.ID_Cliente
GROUP BY Clientes.Nombre
HAVING No_Mayor_Compra_Diferentes > 1
ORDER BY No_Mayor_Compra_Diferentes DESC;

-- 5. Identificar los programas por facultades
SELECT Curso.facultad, as Cursos.Nombre
HAVING Total_facultad > (SELECT AVG(Facultad* Programa) 

-- 6. Identificar los estudiantes matriculados en cursos del programa Ingeniería de Software
SELECT Cursos.Nombre as Nombre_Curso, COUNT(DISTINCT Matricula.ID_Estudiante) as No_Estudiantes_Matriculados 
FROM Matricula 
JOIN Clases ON Matricula.ID_Clase = Clases.ID 
JOIN Cursos ON Clases.ID_Curso = Cursos.ID 
GROUP BY Cursos.Nombre;

-- 7. Identificar los programas que tiene estudiantes sin cursos matriculados 
SELECT Programa.Nombre as Nombre_Programa 
FROM Programa 
WHERE NOT EXISTS (SELECT * FROM Matricula JOIN Clases ON Matricula.ID_Clase = Clases.ID JOIN Cursos ON Clases.ID_Curso = Cursos.ID WHERE Programa.ID = Cursos.ID_Programa);

-- 8. Identificar todos los cursos con estudiantes matriculados, este listado debe relacionar el No. de estudiantes por 
curso
SELECT Cursos.Nombre as Nombre_Curso, COUNT(DISTINCT Matricula.ID_Estudiante) as No_Estudiantes_Matriculados 
FROM Matricula 
JOIN Clases ON Matricula.ID_Clase = Clases.ID 
JOIN Cursos ON Clases.ID_Curso = Cursos.ID 
GROUP BY Cursos.Nombre 
ORDER BY No_Estudiantes_Matriculados DESC LIMIT 1;


