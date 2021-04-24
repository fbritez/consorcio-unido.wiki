# Arquitectura básica de la aplicación

![](https://github.com/fbritez/consorcio-unido/blob/main/united-consortium-doc/architecture/architecture-diagram.png)

## FRONTEND

### ExpensesReceiptView
* Vista que muestra todos los recibos mensuales de gastos de un consorcio.

### ExpensesReceiptService
* Servicio encargado de hacer llamados a los servicios del backend, construir los objetos de modelo y proveerle la data a la view.

## BACKEND

### ExpensesReceiptAPI
* Define todo los endpoint relacionado al los recibos de expensas.

### ExpensesReceiptService
* Servicio de interactua entre la API y el objeto de control de base de datos. Define la estructura de la query para ser utilizada con la DB

### ExpensesReceiptDAO
Objeto encargado del manejo de datos entre la DB y el modelo de objetos. Ejecuta las queries necesarias con los datos parametrizado desde el servicio.

## Base De Datos
* Base de datos de documentos Mondo DB

