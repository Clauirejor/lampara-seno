# Lámpara Seno, piezas para imprimir

La lámpara mide 1200 mm y tiene dos ondas desfasadas. La base es de PETG negro y el difusor de PETG blanco.
Todas las piezas caben en la cama de la Bambu Lab A1 (256 mm) y se imprimen tal cual, **sin soportes**.

## Qué imprimir

| Archivo | Color | Copias |
|---|---|---|
| base_tramo.stl | Negro | 18 |
| base_medio_inicio.stl | Negro | 2 |
| base_medio_final.stl | Negro | 2 |
| difusor.stl | Blanco | 10 |
| tapa_extremo.stl | Negro | 4 |
| separador.stl | Negro | 4 |
| separador_cuelgue.stl | Negro | 4 |
| separador_cuelgue_cable.stl | Negro | 1 |

La onda 2 se hace con las mismas piezas que la onda 1. Al colgarla, se gira 180°.

## Ajustes en Bambu Studio

- **Base (negro):** capa de 0,2, 3 paredes, relleno del 15 %, sin soportes. Cabe una tanda de 4 tramos por placa.
- **Difusor (blanco):** capa de 0,2, 3 paredes y **brim de 5 mm**, porque apoya poco en la cama. Las paredes exteriores, lentas. Sin soportes.
- No cambies la orientación de las piezas. Ya están preparadas para no necesitar soportes.
- **Antes de imprimirlo todo:** saca un base_medio_inicio y comprueba con tu tira y tus tornillos que todo encaja.

## Material

- 20 tornillos M3×16 negros y 20 tuercas M3.
- 3 m de tira COB de 24 V, de 8-12 mm de ancho, 2700 K y CRI de 90 o más. Cada onda lleva unos 1,28 m.
- Cinta de aluminio.
- Driver de 24 V y 60 W con regulación 1-10 V, por ejemplo un Mean Well HLG-60H-24B.
- 2 kits de cable de acero para colgar, con casquillo de crimpar.
- Cable de 2×0,75 desde el florón y cable de silicona fino (22 AWG) para el interior.
- Pegamento: epoxi o cianocrilato con activador.

## Montaje de cada onda

1. Coloca las mitades delanteras (5 base_tramo) en fila sobre la mesa.
2. Encima pon las traseras **desplazadas medio tramo**, en este orden: base_medio_inicio, 4 base_tramo y base_medio_final. Así las juntas de un lado quedan tapadas por piezas enteras del otro y la onda sale rígida.
3. Pega cinta de aluminio y la tira COB en el techo interior, por debajo.
4. Mete los 5 difusores en las ranuras y cierra las dos mitades con los tornillos: la cabeza en un lado y la tuerca en el otro. Si un día cambias la tira, solo hay que desatornillar.
5. Pega una tapa_extremo en cada punta.

## Unir las dos ondas y colgar

1. Gira la onda 2 180° y colócala detrás de la onda 1, con 16 mm de separación. Vista de frente, se tienen que cruzar.
2. En cada cruce (9 en total) pega un separador entre las dos ondas, 5 mm por debajo del borde superior. Se alternan así:
   - En los cruces de las uniones de tramos (a 120, 360, 600, 840 y 1080 mm) van los de cuelgue. En el de 120 mm va el **separador_cuelgue_cable**, con su paso de cables alineado con las muescas de las piezas base_medio. En los otros cuatro van **separador_cuelgue**.
   - En los cruces intermedios (a 240, 480, 720 y 960 mm) van los **separador** lisos.
3. Pasa una cuerda por el agujero de 2,2 mm de cada separador de cuelgue (5 cuerdas) y remátala debajo con un casquillo o un nudo.
4. El cable de corriente entra por el agujero de 6,6 mm del separador del cable. Desde ahí reparte 2 hilos a cada onda por las muescas.
5. Cuelga la lámpara a 70-75 cm sobre la mesa.

## Cambiar las medidas

Edita `generar.py` y vuelve a ejecutarlo:

- `N`: número de tramos (5 = 1,2 m, 6 = 1,44 m).
- `A`: amplitud de la onda.
- `GAP`: separación entre las dos ondas.

```
pip install manifold3d trimesh numpy scipy
python generar.py
```

---

# Caja del techo (elevación con motor)

Las piezas van en la carpeta `caja-techo/` del paquete de piezas protegido con contraseña. Son todas de PETG negro y ninguna necesita soportes.

| Archivo | Copias | Notas |
|---|---|---|
| carcasa_tramo_1 … 5 | 1 de cada | Cada tramo es distinto: lleva las ranuras de las cuerdas y las rejillas en su sitio. Se imprimen con el fondo en la cama. |
| soporte_rodamiento | 4 | Llevan un rodamiento 608ZZ a presión. Van en las uniones a 250, 500, 750 y 1000 mm. |
| soporte_motor | 1 | Va en el extremo a 0 mm. El motor N20 se sujeta a la bandeja con bridas. |
| soporte_anillo_rozante | 1 | Va en el extremo a 1250 mm y sujeta el cuerpo del anillo rozante (Ø12,5). |
| tapa_extremo_caja | 2 | Se pegan por fuera de los soportes de los extremos. |
| tambor_cuerda | 5 | Imprímelos con 4 paredes y relleno del 40 %. |
| tambor_cable | 1 | |
| caja_230V | 1 | Se imprime boca abajo y luego se atornilla abierta contra el techo. |
| placa_electronica | 1 | Lleva el ESP32, el DRV8871 y el reductor de 12 a 5 V, sujetos con bridas. |

## Dónde va cada cosa (en mm, desde el inicio de la lámpara)

- **0-100:** motor N20, unido a la varilla de 8 mm con un acoplador flexible de 3 a 8 mm. Al lado va la electrónica.
- **120, 360, 600, 840, 1080:** tambores de las cuerdas, justo encima de los cuelgues de la lámpara. Se fijan a la varilla con un prisionero M3.
- **540-700:** driver atornillado al techo, pegado a la pared lateral de la caja. Forra con cinta de aluminio la parte de la carcasa que queda debajo.
- **770-900:** caja de 230 V, con la fuente IRM-20-12 y las Wago dentro.
- **1110-1190:** tambor del cable de 24 V. Al lado va el anillo rozante; une el rotor con el final de la varilla usando un trozo de tubo de silicona.
- **La varilla de 8 mm** va de 70 a 1195 mm y se apoya en los 4 rodamientos.

## Montaje

1. Atornilla los 6 soportes al techo con tacos de 6 mm, alineados y separados 250 mm entre sí. Usa una cuerda tensada o un láser para alinearlos.
2. Mete los rodamientos, pasa la varilla con los tambores ensartados y aprieta los prisioneros en su sitio.
3. Atornilla al techo el driver, la caja de 230 V y la placa de electrónica. Haz el cableado siguiendo `esquema_electrico.pdf`.
4. Ata cada cuerda en el agujero de anclaje de su tambor y enróllala hacia el mismo lado en los 5 tambores.
5. Con la lámpara en el suelo, ata las 5 cuerdas de forma que queden igual de largas. Haz la primera subida despacio.
6. Pon los tramos de carcasa desde abajo con tornillos M3 a los soportes (son 4 por unión) y pega las tapas de los extremos.

## Material extra para la caja

- Motor N20 de 12 V con reductor sin fin, de 30-60 rpm, mejor con encoder
- Acoplador flexible de 3 a 8 mm
- Varilla lisa de acero de 8 mm × 1,13 m (corta una de 1,5 m) y 4 rodamientos 608ZZ
- Anillo rozante de cápsula de 12,5 mm, 2 vías, 2 A
- 1 m de tubo de silicona de 8 mm
- 20 tornillos M3 × 10 para la carcasa y 6 prisioneros M3 × 6
- 16 tacos de 6 mm con tornillos de 4 × 40
