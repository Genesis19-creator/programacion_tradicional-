# programacion_tradicional-
tradicional.py
"""
Desarrolle una solución utilizando variables y funciones. En este programa no se deben utilizar clases ni objetos
"""

def solicitar_datos_mascota() -> tuple[str, str, int]:
    """Solicita por teclado el nombre, la especie y la edad de una mascota."""
    while True:
        nombre = input("Ingrese el nombre de la mascota: ").strip()
        if nombre:
            break
        print("Aviso: el nombre no puede estar vacío. Intente nuevamente.")

    while True:
        especie = input("Ingrese la especie (ej. perro, gato, ave): ").strip()
        if especie:
            break
        
        print("Aviso: la especie no puede estar vacía. Intente nuevamente.")

    while True:
        entrada_edad = input("Ingrese la edad en años (número entero): ").strip()
        try:
            edad = int(entrada_edad)
            if edad >= 0:
                break
            print("Aviso: la edad no puede ser negativa.")
        except ValueError:
            print("Aviso: debe ingresar un número entero válido.")

    return nombre, especie, edad

def mostrar_ficha_mascota(nombre: str, especie: str, edad: int) -> None:
    """Muestra en consola los datos registrados de forma ordenada."""
    etiqueta_edad = "año" if edad == 1 else "años"
    print("\n" + "=" * 36)
    print("       FICHA DE MASCOTA REGISTRADA")
    print("=" * 36)
    print(f"Nombre  : {nombre.title()}")
    print(f"Especie : {especie.capitalize()}")
    print(f"Edad    : {edad} {etiqueta_edad}")
    print("=" * 36)

def main() -> None:
    """Función principal que coordina el registro y la visualización."""
    print("=== Registro Básico de Mascotas (Programación Tradicional) ===")
    nombre, especie, edad = solicitar_datos_mascota()
    mostrar_ficha_mascota(nombre, especie, edad)


if __name__ == "__main__":
    main()
