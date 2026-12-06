#MENU RESTAURANTE

menu = [
    ["Hamburguesa", "Comida rapida", 18000],
    ["Pizza", "Comida rapida", 25000],
    ["Limonada", "Bebidas", 8000],
    ["Jugo natural", "Bebidas", 12000],
    ["Perro caliente", "Comida rapida", 15000],
    ["Ensalada", "Saludable", 20000]
]


categoria_objetivo = "Comida rapida"
umbral = 15000
descuento = 0.15


def calcular_precio(producto, cantidad):
    categoria = producto[1]
    precio_base = producto[2]

    subtotal = precio_base * cantidad

    if categoria == categoria_objetivo and subtotal > umbral:
        precio_final = subtotal - (subtotal * descuento)
    else:
        precio_final = subtotal

    return precio_final


print("====== MENU DEL RESTAURANTE ======")

for i in range(len(menu)):
    print(i + 1, "-", menu[i][0],
          "| Categoria:", menu[i][1],
          "| Precio: $", menu[i][2])


total_compra = 0
continuar = "si"

print("\n====== SELECCION DE PRODUCTOS ======")

while continuar == "si":

    opcion = int(input("\nSeleccione el numero del producto: "))

    if opcion >= 1 and opcion <= len(menu):

        producto = menu[opcion - 1]

        cantidad = int(input("Ingrese la cantidad que desea comprar: "))

        if cantidad > 0:

            precio_base = producto[2]

            subtotal = precio_base * cantidad

            precio_final = calcular_precio(producto, cantidad)

            total_compra = total_compra + precio_final

            print("\n====== DETALLE DE COMPRA ======")
            print("Producto:", producto[0])
            print("Cantidad:", cantidad)
            print("Precio base: $", precio_base)
            print("Subtotal: $", subtotal)

            if precio_final < subtotal:
                print("Descuento aplicado: 15%")
            else:
                print("Descuento aplicado: No")

            print("Total del producto: $", int(precio_final))

        else:
            print("La cantidad debe ser mayor a cero")

    else:
        print("Opcion no valida, seleccione un producto del menu")

    continuar = input("\nDesea agregar otro producto? (si/no): ").lower()


print("\n====== FACTURA FINAL ======")
print("Total de la compra: $", int(total_compra))
print("Gracias por su compra")
