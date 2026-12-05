# Modelos 3D Hiperrealistas (.glb) — Drop-in Automático

Coloca cualquier modelo `.glb` (de **Tripo3D**, **Rodin**, **Meshy.ai**, **Mixamo**, **Poly Haven** o **Sketchfab**) en esta carpeta (`public/models/`) con estos nombres exactos y el juego los cargará automáticamente con sombras, PBR y autoescalado en metros:

| Archivo | Uso en el juego | Altura / Escala automática |
| :--- | :--- | :--- |
| `car_4x4.glb` | Todoterreno 4×4 táctico | ~2.1 m de alto |
| `car_sedan.glb` | Coche Rally N-49 (Valle Alto) | ~1.6 m de alto |
| `car_pickup.glb` | Pickup 4×4 (Granja del Sur) | ~2.0 m de alto |
| `soldier.glb` | Soldados rivales (soporta animaciones Mixamo) | ~1.82 m de alto |
| `drone.glb` | Dron FPV (tuyo y del equipo rival) | ~0.28 m de alto |
| `rifle.glb` | Fusil de asalto M4A1 | vista FPS |
| `sniper.glb` | Rifle de francotirador M24 | vista FPS |
| `pistol.glb` | Pistola táctica M9-S | vista FPS |

Los archivos que no existan aquí usarán automáticamente la geometría procedural de respaldo sin errores.
Después de añadir modelos, ejecuta `npm run build` para incluirlos en `dist/`.

## Árboles: tres niveles de detalle

`tree_pine.glb`, `tree_birch.glb` y `tree_oak.glb` se dibujan en tres escalones según la distancia
(en calidad «Balanceado»):

| Distancia | Qué se ve | De dónde sale |
| :--- | :--- | :--- |
| Hasta ~45 m | **Modelo bueno** | Los objetos del `.glb` |
| ~45 a 130 m | **Más ligero** | Los objetos cuyo nombre contiene `_LOD1`; si no hay ninguno, se genera solo |
| Más de 130 m | **Sprite** | Fotografiado automáticamente del modelo bueno |

Para tus propios modelos:

- Mismo origen (pie del tronco en 0,0,0), mismas unidades (metros) y eje Y arriba.
- La versión ligera va **en el mismo archivo**: duplica los objetos, simplifícalos y añade `_LOD1` al nombre.
- Orientativo: modelo bueno hasta unos 15.000 triángulos; `_LOD1` entre 500 y 1.500.
- Las hojas, como tarjetas con transparencia (`alphaTest`/`BLEND`). La generación automática conserva
  hasta el 70 % de las tarjetas y las agranda; las piezas sólidas se simplifican a la mitad.
