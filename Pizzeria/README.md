# Pizzeria

Proyecto desarrollado con React y Vite para el curso de Desafio Latam.

En este punto del proyecto se completó el hito 4, enfocado en el consumo de datos desde una API y la creación de la vista de detalle de una pizza.

## Tecnologías

- React
- Vite
- Bootstrap
- React Bootstrap
- JavaScript

## Funcionalidades implementadas

- Vista principal con listado dinámico de pizzas.
- Componente de tarjeta para mostrar nombre, ingredientes, imagen y precio.
- Formularios de login y registro con validaciones básicas.
- Vista de carrito con renderizado dinámico de productos.
- Botones para aumentar y disminuir la cantidad de cada ítem del carrito.
- Cálculo del total de la compra.
- Consumo de API para obtener el listado de pizzas.
- Nueva vista de detalle de pizza consumiendo el endpoint de una pizza específica.
- Renderizado dinámico de ingredientes con `map`.

## Estructura principal

```text
src/
  components/
    CardPizza.jsx
    Cart.jsx
    Footer.jsx
    Header.jsx
    Home.jsx
    Login.jsx
    NavBar.jsx
    Pizza.jsx
    Register.jsx
  utils/
    pizzas.js
    validoRegister.js
    valorCL.js
  App.jsx
  main.jsx
```

## Cómo ejecutar el proyecto

```bash
npm install
npm run dev
```

## Estado actual

La vista activa en `App.jsx` corresponde actualmente al detalle de pizza (`Pizza`). El proyecto también cuenta con componentes para `Home`, `Cart`, `Login`, `Register`, `NavBar` y `Footer`.

Para visualizar correctamente los datos del hito 4, la API local se ejecuto en:

```text
http://127.0.0.1:5001/api/pizzas
```

## Autor
Micael Hidalgo Garay.
Proyecto académico realizado en Desafio Latam.
