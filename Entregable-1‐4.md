## 1. Logo equipo 

<img width="500" height="500" alt="logocarNest-removebg-preview" src="https://github.com/user-attachments/assets/2b00c9b9-6aee-409d-8d2a-63d03df0ab24" />

## 2. Modelo verbal definitivo
### 2.1. Descripción
CarNest es una plataforma web de compra y venta de vehículos usados desarrollada con Django. El sistema permite a usuarios particulares publicar sus vehículos para que una concesionaria los evalúe, adquiera y luego los ponga a disposición del público general a través de un catálogo en línea. La plataforma centraliza todo el proceso: desde la publicación inicial del vehículo por parte del vendedor, pasando por la gestión interna de la concesionaria, hasta la compra final por parte del cliente.

### 2.2. Alcance
El proyecto contempla las siguientes funcionalidades:

* Registro y autenticación de usuarios con roles diferenciados (cliente y administrador)
* Publicación de vehículos por parte de usuarios, con información detallada como marca, modelo, año, kilometraje, tipo de combustible, transmisión, color e imágenes
* Gestión de inventario por parte de la concesionaria, con estados de seguimiento por cada vehículo: publicado por usuario, comprado por la concesionaria, en venta y vendido
* Catálogo público con búsqueda y filtrado de vehículos disponibles
* Carrito de compras para que los clientes seleccionen vehículos de interés
* Módulo de anuncios gestionado por administradores
* Panel de administración para la gestión completa del sistema

### 2.3. Actores Involucrados
* Cliente / Vendedor particular: Usuario registrado en la plataforma. Puede publicar su vehículo para que la concesionaria lo evalúe y compre, y también puede navegar el catálogo y adquirir vehículos disponibles.
* Administrador / Concesionaria: Gestiona el inventario completo, cambia el estado de los vehículos, publica anuncios y tiene acceso al panel de administración de Django. Es el intermediario entre vendedores y compradores.
* Visitante: Usuario no registrado que puede explorar el catálogo de vehículos disponibles pero no puede realizar transacciones ni publicar vehículos.

### 2.4. Beneficio
CarNest resuelve un problema común en el mercado de vehículos usados: la desconfianza y la falta de un proceso estructurado de intermediación. Al centralizar la operación en una concesionaria que verifica, adquiere y republica los vehículos, se le ofrece al comprador final una garantía de calidad que no existe en las transacciones directas entre particulares. Para el vendedor, el beneficio es la simplicidad: en lugar de gestionar individualmente la venta, publica su vehículo y la plataforma se encarga del resto. Para la concesionaria, el sistema digitaliza y organiza toda su operación en un solo lugar, eliminando el manejo manual de inventario.

## 3. Diagrama de clases y flujo

### 3.1. Diagrama de clases
<img width="402" height="674" alt="image" src="https://github.com/user-attachments/assets/944ba149-f464-4606-98f1-a1da776579aa" />

### 3.2. Diagrama de flujo
<img width="262" height="849" alt="image" src="https://github.com/user-attachments/assets/1d085d91-7eb3-4154-bbab-f0a86bd26d6e" />

## 4. Diagrama arquitectura

<img width="940" height="253" alt="image" src="https://github.com/user-attachments/assets/4ddb887c-ec78-41c9-b47e-866dd66c691e" />