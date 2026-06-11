### Datasheet del Dataset

```markdown
# Datasheet: Dataset Zoo (UCI Machine Learning Repository)

## Motivación
El dataset fue creado para probar algoritmos de clasificación multiclase.

## Composición
- **Instancias:** 101 animales.
- **Características:** 18 columnas (17 atributos + 1 clase objetivo).
- **Atributos:**
    - `animal_name`: Nombre del animal (identificador).
    - `hair`, `feathers`, `eggs`, `milk`, `airborne`, `aquatic`, `predator`, `toothed`, `backbone`, `breathes`, `venomous`, `fins`, `legs`, `tail`, `domestic`, `catsize`: Características binarias o numéricas (ej. número de patas).
- **Clase objetivo (`class`):** 7 categorías (1: Mamífero, 2: Ave, 3: Reptil, 4: Pez, 5: Anfibio, 6: Insecto, 7: Invertebrado).

## Proceso
- Limpieza: No presenta valores faltantes ni duplicados.
- División: 80% entrenamiento, 20% prueba, con estratificación por clase.