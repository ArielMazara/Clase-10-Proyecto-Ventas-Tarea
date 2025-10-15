### Parte 1: La Plantilla para crear Productos (`class Producto`) 

Esta es nuestra "fábrica" o molde para crear cualquier producto que queramos vender.

```javascript
class Producto {
    // Un contador que pertenece a la FÁBRICA, no a un producto individual.
    static contadorProductos = 0;

    constructor(nombre, precio) {
        // Cada vez que creamos un producto, el contador sube y le da un ID único.
        this._idProducto = ++Producto.contadorProductos;
        this._nombre = nombre;
        this._precio = precio;
    }

    // ... (getters y setters) ...

    toString() {
        return `idProducto: ${this._idProducto}, nombre: ${this._nombre}, precio: $${this._precio}`;
    }
}
Explicación Sencilla:

class Producto: Es el molde para crear objetos "producto".

static contadorProductos = 0;: Es un contador general que lleva la cuenta de cuántos productos hemos creado en total. Es static porque pertenece a la clase (la fábrica), no a un producto individual.

constructor(nombre, precio): Es el "motor" que se enciende cada vez que creamos un nuevo producto. Le pasamos un nombre y un precio, y él se encarga de:

Aumentar el contadorProductos y asignar ese número como un ID único (_idProducto).

Guardar el nombre y el precio que le dimos.

get y set: Son métodos para obtener (get) o modificar (set) el nombre y el precio de un producto de forma controlada.

toString(): Es un método útil que nos devuelve un resumen en texto de toda la información del producto. ¡Ideal para imprimirlo en pantalla!

Parte 2: La Plantilla para la Orden de Compra (class Orden) 
Esta es nuestra "caja" o "carrito de compras" donde vamos a ir metiendo los productos.

JavaScript

class Orden {
    // Contador general para las órdenes.
    static contadorOrdenes = 0;

    // Una regla fija: máximo 5 productos por orden.
    static get MAX_PRODUCTOS() {
        return 5;
    }

    constructor() {
        // ID único para esta orden.
        this._idOrden = ++Orden.contadorOrdenes;
        // Un arreglo (una lista vacía) para guardar los productos.
        this._productos = [];
    }

    agregarProducto(producto) {
        // Antes de agregar, revisa si todavía hay lugar en la caja.
        if (this._productos.length < Orden.MAX_PRODUCTOS) {
            this._productos.push(producto); // Mete el producto en la lista.
        } else {
            console.log('No se pueden agregar más productos, límite alcanzado.');
        }
    }

    calcularTotal() {
        // Suma el precio de cada producto que está en la lista.
        let totalVenta = this._productos.reduce((total, producto) => total + producto.precio, 0);
        return totalVenta;
    }

    mostrarOrden() {
        // ... (código para armar el "ticket") ...
        console.log(ordenString); // Imprime el ticket final en la consola.
    }
}
Explicación Sencilla:

class Orden: Es el molde para crear un "carrito de compras".

MAX_PRODUCTOS: Es una regla estática que dice que en cada orden solo pueden entrar 5 productos como máximo.

constructor(): Cuando creamos una orden nueva, se le asigna un ID único y se crea una lista vacía (_productos) lista para empezar a recibir productos.

agregarProducto(producto): Este método es clave. Le pasás un objeto producto y, si la lista tiene menos de 5 productos, lo añade a la lista. Si ya está llena, te avisa.

calcularTotal(): Este método recorre la lista de productos y suma todos sus precios para darte el total a pagar.

mostrarOrden(): Arma un ticket de compra en formato de texto. Muestra el número de orden, el total calculado y un detalle de cada producto que contiene, usando el método toString() que creamos antes en la clase Producto.

Parte 3: La Ejecución (VentasTest) 🚀
Esta es la parte donde ponemos las "fábricas" a trabajar y vemos cómo funciona todo junto.

JavaScript

// --- ZONA DE PRUEBAS ---

// 1. Creamos los productos usando el molde "Producto".
let producto1 = new Producto('Pantalón', 200);
let producto2 = new Producto('Camisa', 150);

// 2. Creamos una orden vacía usando el molde "Orden".
let orden1 = new Orden();

// 3. Agregamos los productos a la orden.
orden1.agregarProducto(producto1);
orden1.agregarProducto(producto2);

// 4. Pedimos a la orden que se muestre en la consola.
orden1.mostrarOrden();
Explicación Sencilla:

Creamos los Objetos: Usamos new Producto(...) para fabricar varios productos. Cada uno es un objeto independiente con su propio ID, nombre y precio.

Creamos la Orden: Usamos new Orden() para crear un carrito de compras, que al principio está vacío.

Llenamos la Orden: Llamamos al método orden1.agregarProducto() varias veces para meter los productos que creamos en el carrito.

Mostramos el Resultado: Finalmente, orden1.mostrarOrden() ejecuta toda la lógica para calcular el total e imprimir el ticket final en la consola.