Durante la reunión se plantearon 3 puntos:


1. Arreglar el modelo conceptual del proyecto
2. Arreglar los casos de uso
3. Diseñar las Uris para los mensajes

1.	Diagrama de clases modificado: 

-	Se agregaron las clases de conjunto residencial, central yale, supervisor yale. 
-	Se modificaron las relaciones y multiplicidades. 

![Diagrama modelo de clases][logo]

[logo]: https://www.dropbox.com/s/6khv32w9lpuhanc/Modelo%20de%20Clases.png?dl=0

##### [1. Modelo Conceptual: Diagrama](https://www.dropbox.com/s/6khv32w9lpuhanc/Modelo%20de%20Clases.png?dl=0)


2.	Casos de uso modificados: 
-	Se modificaron casos existentes 
-	Se incluyeron casos para la gestión de las unidades, residencias, hubs, cerraduras y usuarios.
![](https://www.dropbox.com/s/eftdwctf1p1kdfe/Casos1.png?dl=0)
![](https://www.dropbox.com/s/6jir40ojczvymvn/Casos%202.png?dl=0)

3.	Diseñar las Uris para los mensajes:

-	Para esto se estableció que va existir 1 solo topic para la gestión del inmueble por el cual llegaran los mensajes. 

-	Se tendrán en cuenta 4 tipos de mensaje: Fallo, puerta abierta, apertura no permitida y apertura sospechosa.

-	Uri: protegemos/apt515/hub/cerradura1/alerta
