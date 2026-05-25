# programa-Python
codigo para menu de restaurante, ejercicio # 2 fase 5

"""
Gestión de precios de un menú de restaurante con promociones.
Cada producto se representa como: [Nombre del Producto, Categoría, Precio Base]
"""


# =============================================================================
# REQUISITO: Matriz con al menos 6 productos de diversas categorías
# =============================================================================
# La matriz (lista de listas) almacena el menú completo del restaurante.
# Cada fila es un producto con tres columnas: nombre, categoría y precio base.

menu = [
    ["Hamburguesa Clásica", "Platos Fuertes", 18000],
    ["Ensalada César", "Ensaladas", 12000],
    ["Pasta Alfredo", "Platos Fuertes", 22000],
    ["Limonada Natural", "Bebidas", 5000],
    ["Brownie de Chocolate", "Postres", 8000],
    ["Sopa de Verduras", "Entradas", 9000],
    ["Jugo de Naranja", "Bebidas", 6000],
]


# =============================================================================
# CONFIGURACIÓN DE LA PROMOCIÓN (parámetros de negocio)
# =============================================================================
# Categoría objetivo: solo los productos de esta categoría pueden recibir descuento.
# Umbral de precio: el precio base debe ser MAYOR a este valor para aplicar la promo.
# Porcentaje de descuento: se resta este porcentaje del precio base cuando aplica.

CATEGORIA_OBJETIVO = "Platos Fuertes"
UMBRAL_PRECIO = 15000
PORCENTAJE_DESCUENTO = 15


# =============================================================================
# REQUISITO: Módulo (función) para calcular el precio final de un producto
# =============================================================================
def calcular_precio_final(nombre, categoria, precio_base):
    """
    Calcula el precio final de un producto aplicando la lógica de promoción.

    Parámetros:
        nombre: Nombre del producto (solo informativo en esta función).
        categoria: Categoría del producto.
        precio_base: Precio original sin descuento.

    Retorna:
        El precio final (con descuento si aplica, o el precio base si no).
    """
    # -------------------------------------------------------------------------
    # REQUISITO: Lógica de negocio
    # -------------------------------------------------------------------------
    # Condición 1: la categoría del producto debe coincidir con la categoría objetivo.
    # Condición 2: el precio base debe ser mayor al umbral definido.
    # Si AMBAS condiciones se cumplen → aplicar 15% de descuento.
    # Si NO se cumplen → mantener el precio base sin cambios.

    cumple_categoria = categoria == CATEGORIA_OBJETIVO
    cumple_umbral = precio_base > UMBRAL_PRECIO

    if cumple_categoria and cumple_umbral:
        descuento = precio_base * (PORCENTAJE_DESCUENTO / 100)
        precio_final = precio_base - descuento
    else:
        precio_final = precio_base

    return precio_final


# =============================================================================
# REQUISITO: Salida — mostrar cada producto con precio base y precio final
# =============================================================================
def mostrar_menu_con_promocion(matriz_menu):
    """
    Recorre la matriz del menú y muestra nombre, precio base y precio final.
    """
    print("=" * 70)
    print("MENÚ DEL RESTAURANTE — PRECIOS CON PROMOCIÓN")
    print("=" * 70)
    print(f"Promoción: {PORCENTAJE_DESCUENTO}% de descuento en '{CATEGORIA_OBJETIVO}'")
    print(f"           cuando el precio base sea mayor a ${UMBRAL_PRECIO:,}")
    print("-" * 70)

    for producto in matriz_menu:
        nombre, categoria, precio_base = producto
        precio_final = calcular_precio_final(nombre, categoria, precio_base)

        # Indicar si se aplicó la promoción o se mantuvo el precio base
        if precio_final < precio_base:
            estado = "PROMOCIÓN APLICADA"
        else:
            estado = "Sin promoción"

        print(f"Producto:      {nombre}")
        print(f"Categoría:     {categoria}")
        print(f"Precio base:   ${precio_base:,.0f}")
        print(f"Precio final:  ${precio_final:,.0f}  ({estado})")
        print("-" * 70)


# =============================================================================
# Punto de entrada del programa
# =============================================================================
if __name__ == "__main__":
    mostrar_menu_con_promocion(menu)
