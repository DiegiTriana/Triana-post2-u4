# pedidos-observer-strategy

Proyecto Unidad 4.
Se implementaron los patrones Observer y Strategy en un proyecto Spring Boot
que extiende el sistema de pedidos con notificaciones automaticas basadas en
eventos y un motor de descuentos con algoritmos intercambiables.

## Que hace el proyecto

Cuando un pedido se confirma o cancela, el sistema publica un evento automaticamente
y tres suscriptores independientes reaccionan: uno envia email, otro actualiza el
inventario y otro registra en auditoria. Ademas, el carrito de compras puede aplicar
distintos tipos de descuento (Temporada, VIP, Cupon) que se pueden cambiar en
tiempo de ejecucion sin modificar el codigo del carrito.

## Patrones implementados

### Observer con Spring ApplicationEvents
El problema era que cuando un pedido cambia de estado, varios modulos necesitan
reaccionar (email, inventario, auditoria). Si el GestorPedidosService llamara
directamente a cada modulo, quedaria muy acoplado y dificil de extender.

La solucion fue usar ApplicationEvents de Spring. El GestorPedidosService publica
un evento (PedidoConfirmadoEvent o PedidoCanceladoEvent) sin saber quienes lo
escuchan. Cada suscriptor tiene su propio @Component con metodos @EventListener
que reaccionan automaticamente cuando el evento ocurre.

Para agregar un nuevo suscriptor solo hay que crear un @Component nuevo con
un metodo @EventListener, sin tocar ninguna clase existente.

### Strategy para descuentos
El problema era que el carrito necesitaba calcular descuentos de distintas formas
(porcentaje de temporada, porcentaje VIP, cupon fijo) y poder cambiar entre ellas
sin modificar el codigo del carrito.

La solucion fue crear la interfaz EstrategiaDescuento con tres implementaciones.
Spring inyecta automaticamente todas las implementaciones como una lista en
CarritoService. El metodo activarDescuento() selecciona la estrategia por nombre
en tiempo de ejecucion. Para agregar una nueva estrategia solo se crea un @Service
nuevo que implemente EstrategiaDescuento.

## Como ejecutar

Requisitos: Java 17 y Maven 3.8 o superior.

Compilar y empaquetar:
mvn clean package

Ejecutar la aplicacion:
mvn spring-boot:run

Ejecutar los tests:
mvn test

## Captura de pantalla
![image alt](https://github.com/DiegiTriana/Triana-post2-u4/blob/07fec477d6ffc78666bdbaa787cfef1923ea3ab7/captura%201.png)
![image alt](https://github.com/DiegiTriana/Triana-post2-u4/blob/07fec477d6ffc78666bdbaa787cfef1923ea3ab7/captura2.png)
