# MENU-RESTAURANTE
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


def calcular_precio(producto):
    categoria = producto[1]
    precio_base = producto[2]

    if categoria == categoria_objetivo and precio_base > umbral:
        precio_final = precio_base - (precio_base * descuento)
    else:
        precio_final = precio_base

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
            precio_final = calcular_precio(producto)

            subtotal = precio_final * cantidad
            total_compra = total_compra + subtotal

            print("\nProducto:", producto[0])
            print("Cantidad:", cantidad)
            print("Precio base: $", precio_base)
            print("Precio con descuento: $", int(precio_final))
            print("Subtotal: $", int(subtotal))

            if precio_final < precio_base:
                print("Descuento aplicado: 15%")
            else:
                print("Descuento aplicado: No")

        else:
            print("La cantidad debe ser mayor a cero")

    else:
        print("Opcion no valida, seleccione un producto del menu")

    continuar = input("\nDesea agregar otro producto? (si/no): ").lower()


print("\n====== FACTURA FINAL ======")
print("Total de la compra: $", int(total_compra))
print("Gracias por su compra")
