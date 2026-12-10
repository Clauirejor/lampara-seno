# Ondas en el agua: guía de montaje

Tres anillos hexagonales alargados, con la forma de la mesa, escalonados 6 cm como las ondas que deja una gota en el agua. Cuelgan de un florón con 12 cables de acero finos. La lámpara no sube ni baja: la altura se fija al instalarla.

**Medidas:**

| Anillo | Largo (de punta a punta) | Ancho | Altura sobre la mesa |
|---|---|---|---|
| A (grande) | 1200 mm | 560 mm | 82 cm |
| B (mediano) | 900 mm | 420 mm | 76 cm |
| C (pequeño) | 600 mm | 280 mm | 70 cm |

Todas las esquinas son de 120°, así que el nodo de esquina es la misma pieza en los tres anillos.

## Qué imprimir

Todo se imprime sin soportes en la Bambu Lab A1. Los canales salen boca abajo, con el techo en la cama; los difusores, en plano.

| Archivo | Color | Copias |
|---|---|---|
| canal_A_largo_212mm | Negro | 8 |
| canal_A_diagonal_147mm | Negro | 8 |
| canal_B_largo_209mm | Negro | 6 |
| canal_B_diagonal_212mm | Negro | 4 |
| canal_C_largo_204mm | Negro | 4 |
| canal_C_diagonal_132mm | Negro | 4 |
| difusor_… (uno por cada canal, con la misma letra y medida) | Blanco | 42 en total |
| nodo_120 | Negro | 18 |
| tapa_nodo | Negro | 18 |
| placa_union | Negro | 52 |
| floron | Negro | 1 |
| placa_techo | Negro | 1 |

**Ajustes:** capa de 0,2 mm y 3 paredes. Para los difusores, PETG blanco con 2 capas por arriba y 2 por abajo: así queda una lámina fina y translúcida. Las placas de unión llevan dos tetones de 2,5 mm; si te encajan duros, lija un poco.

## Material

- **Tira COB de 24 V**, de 8-10 mm de ancho, 2700 K, CRI de 90 o más, unos 10 W/m. Hacen falta 6,3 m: compra 2 rollos de 5 m.
- **Driver Mean Well LPF-90D-24** (90 W, regulable 1-10 V).
- **Cable de acero de 1,5 mm**, unos 13 m: 12 tramos de aproximadamente 1,0 m. Además, 12 casquillos de crimpar y 12 topes de cable con prisionero (son los que permiten ajustar la altura).
- **Cable de silicona de 2 × 0,5 mm²**, unos 4 m (3 tramos), más cable fino rojo y negro para los puentes entre tiras.
- **Instalación:** 2 tacos de 6 mm con sus tornillos, 4 tornillos M3 × 8, 3 conectores Wago 221 de 5 vías y bridas pequeñas.
- **Pegamento:** cianoacrilato con activador, o epoxi.

## Montaje de cada anillo

1. Pega cinta de aluminio y la tira COB bajo el techo de cada canal. Deja los cables de cada tramo sobresaliendo por los dos extremos.
2. Mete el difusor deslizándolo por las ranuras.
3. Coloca los canales en el suelo, en su forma de hexágono, con un nodo en cada esquina. Pega una placa de unión encima de cada junta, entre canal y canal y entre canal y nodo.
4. Dentro de cada nodo, suelda los puentes de la tira: + con + y − con −. Después pega la tapa del nodo por debajo.
5. Pasa el cable de acero por el agujero pequeño de los 4 nodos de los hombros (las esquinas que no son las puntas) y crimpa el casquillo por dentro, antes de pegar la tapa.
6. Por el agujero grande de uno de los hombros entra el cable de 24 V del anillo.

## Florón y cuelgue

1. Atornilla la placa de techo al techo, justo encima del centro de la mesa, con su lado largo en la dirección de la mesa.
2. Sujeta el driver a la placa con bridas y haz las conexiones siguiendo `esquema_ondas.pdf`.
3. Pasa los 12 cables de acero por los agujeros del florón, en el mismo orden que los nodos: los exteriores para el anillo A y los interiores para el C.
4. Cuelga los anillos y ajusta la altura con los topes que van dentro del florón. El anillo C queda a 70 cm de la mesa, el B 6 cm más arriba y el A otros 6 cm más.
5. Encaja el florón sobre la placa y fíjalo con los 4 tornillos laterales.

## Cambiar las medidas

En `generar_ondas.py` puedes cambiar:

- `A1` y `W1`: largo y ancho del anillo grande.
- `SCALES`: tamaño de los otros dos anillos respecto al grande.
- `SPLIT`: en cuántos tramos se divide cada lado (cada tramo tiene que caber en la cama).

Después ejecuta `python generar_ondas.py`. La parte de 230 V tiene que cumplir el REBT; si no la haces con seguridad, que la conecte un electricista.
