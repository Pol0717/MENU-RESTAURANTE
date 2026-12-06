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
    nombre = producto[0]
    categoria = producto[1]
    precio_base = producto[2]

    if categoria == categoria_objetivo and precio_base > umbral:
        precio_final = precio_base - (precio_base * descuento)
    else:
        precio_final = precio_base

    return precio_final


print("MENU DEL RESTAURANTE")
print("-----------------------------------")

for producto in menu:
    nombre = producto[0]
    precio_base = producto[2]

    precio_final = calcular_precio(producto)

    print("Producto:", nombre)
    print("Precio base: $", precio_base)
    print("Precio final: $", int(precio_final))
    print("-----------------------------------")
