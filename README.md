# Macroproblema 4: Catalogo de peliculas

# Matriz con la informacion de los titulos
peliculas = [
    ["Avatar", 2009, 7.8, "Ciencia ficcion"],
    ["Soul", 2020, 8.0, "Animacion"],
    ["Dune", 2021, 8.5, "Ciencia ficcion"],
    ["Encanto", 2021, 7.9, "Animacion"],
    ["Oppenheimer", 2023, 8.9, "Drama"],
    ["Coco", 2017, 8.4, "Animacion"],
    ["Elementos", 2023, 7.0, "Animacion"]
]

# Criterios de evaluacion
calificacion_minima = 8
anio_limite = 2020

# Funcion para contar los titulos que cumplen
def contar_titulos(matriz, calificacion, anio):
    contador = 0

    for pelicula in matriz:
        if pelicula[2] >= calificacion and pelicula[1] >= anio:
            contador += 1

    return contador

# Llamar la funcion
total = contar_titulos(
    peliculas,
    calificacion_minima,
    anio_limite
)

# Mostrar el resultado
print("CATALOGO DE PELICULAS")
print("Calificacion minima:", calificacion_minima)
print("Anio limite:", anio_limite)
print("Total de titulos que cumplen los criterios:", total)
