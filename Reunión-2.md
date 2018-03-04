Durante la reunión se plantearon 3 puntos:


1. Arreglar el modelo conceptual del proyecto
2. Arreglar los casos de uso
3. Diseñar las Uris para los mensajes

1.	Diagrama de clases modificado: 

-	Se agregaron las clases de conjunto residencial, central yale, supervisor yale. 
-	Se modificaron las relaciones y multiplicidades. 
![](https://drive.google.com/file/d/1GKCEl-oGt1DafM-zbJ4RmkyNT5LxaSvq/view?usp=sharing)

2.	Casos de uso modificados: 
-	Se modificaron casos existentes 
-	Se incluyeron casos para la gestión de las unidades, residencias, hubs, cerraduras y usuarios.
![](https://drive.google.com/open?id=1PYwxsLguUzkMzOJnHel0DHRsWNz4lQ44)
![](https://drive.google.com/open?id=1piGdqGNT0Y-A7KKB2GAg_a_k21hy68Qm)

3.	Diseñar las Uris para los mensajes:

-	Para esto se estableció que va existir 1 solo topic para la gestión del inmueble por el cual llegaran los mensajes. 

-	Se tendrán en cuenta 4 tipos de mensaje: Fallo, puerta abierta, apertura no permitida y apertura sospechosa.

-	Uri: protegemos/apt515/hub/cerradura1/alerta
