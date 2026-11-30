# Bisturí y Farabeuf

*Departamento de Diagnóstico Genómico*

Identificación y comparación de operones de procariontes a partir de archivos GFF.

> "Todos mienten... pero las coordenadas del GFF no."

- **Bisturí** (`bisturi.sh`): el caso de un solo paciente. Hace un inventario de features, calcula la longitud de los CDS e infiere operones putativos.
- **Farabeuf** (`farabeuf.sh`): el diagnóstico diferencial. Compara un lote de genomas contra una referencia y clasifica cada operón y cada gen como exacto o no exacto.

**Equipo médico:** Belén Cortés y Mateo Gallo

---

## Antes de entrar a quirófano (requisitos)

- Bash 4 o superior
- `awk`, `grep`, `sed`, `sort`, `uniq`, `cut`, `wc`, `mktemp`, `date`
- `column` (opcional): Farabeuf lo usa para alinear las tablas en consola
- Archivos GFF, GFF3 o GTF de 9 columnas separadas por tabulador

Dar permisos de ejecución (una sola vez):

```bash
chmod +x bisturi.sh farabeuf.sh
```

---

## Uso

**Bisturí**

```bash
./bisturi.sh archivo.gff
```

Si no se indica el archivo, el script lo pide por teclado.

**Farabeuf**

```bash
./farabeuf.sh referencia.gff cepa1.gff [cepa2.gff ...]
```

El primer archivo es la referencia (el caso de control). Se necesita la referencia y al menos un genoma más.

---

## Criterio de diagnóstico: ¿qué es un operón?

Ambos scripts usan la misma regla. Un operón putativo es un grupo de 2 o más CDS consecutivos que cumplen:

1. Están en la misma secuencia y la misma hebra.
2. La distancia entre un gen y el anterior (inicio − fin previo) es de 50 pb o menos.
3. En modo avanzado, no hay un promotor o terminador entre ellos.

Si el archivo tiene features `promoter` o `terminator` en la columna 3, el script trabaja en **modo avanzado** (distancia, hebra y regulación). Si no los tiene, trabaja en **modo estándar** (solo distancia y hebra).

Columnas del GFF que se usan: 1 (secuencia), 3 (tipo), 4 y 5 (inicio y fin), 7 (hebra) y 9 (atributos: `gene=`, `product=`, `locus_tag=`, `ID=`).

---

## Bisturí: el paciente

### Exámenes que se le practican

1. **Inventario de features (hemograma):** cuenta cada tipo de la columna 3 con su porcentaje.
2. **Longitud de CDS (medidas):** total, promedio, máximo y mínimo en pb.
3. **Operones putativos (diagnóstico):** lista cada operón con su secuencia, hebra, número de genes y las coordenadas y tamaño de cada gen. Al final da el total de operones y de genes agrupados.

El nombre de cada gen sale de `locus_tag`; si existe `gene=`, este lo reemplaza.

### Salida

- Resumen en consola.
- Historia clínica completa en `<nombre_del_gff>_reporte_integral.txt`.
<img width="1065" height="146" alt="TF Grupo08" src="https://github.com/user-attachments/assets/b0482586-840a-4997-b426-5281d6c14bd5" /><img width="600" height="333" alt="TF Grupo08 (1)" src="https://github.com/user-attachments/assets/1c309d1a-5a71-4529-8db5-e32b23ca1cad" />

<img width="537" height="129" alt="TF Grupo08 (2)" src="https://github.com/user-attachments/assets/a83c144e-66dc-4110-b68a-a90f77435d52" /><img width="857" height="156" alt="TF Grupo08 (3)" src="https://github.com/user-attachments/assets/e89bdc45-e029-471e-b08f-8707e58ee785" />
<img width="491" height="242" alt="TF Grupo08 (4)" src="https://github.com/user-attachments/assets/1f880a0e-3893-4050-b39c-24aa1a5ab6d0" />


---

## Farabeuf: el diagnóstico diferencial

### Exámenes que se le practican

1. **Inventario numérico paralelo:** por genoma, CDS totales, número de operones y porcentaje en hebra positiva y negativa.
2. **Operones compartidos (core):** cruza cada cepa con la referencia y separa operones exactos de no exactos.
3. **Operones únicos y específicos:** operones exclusivos de la cepa y operones exclusivos de la referencia.

### Salida

Se crea la carpeta `Farabeuf_resultados_<referencia>/` con:

| Archivo | Contenido |
|---|---|
| `Global_Comparativo.tsv` | Una fila por genoma, con inventario y conteos de la comparación |
| `Operones_Comparados.tsv` | Una fila por operón, con su categoría y el detalle de la diferencia |
| `Genes_Comparados.tsv` | Una fila por gen, con tamaño en cepa y referencia, diferencia en pb y estado |

En consola también muestra las tablas de los tres análisis y los primeros 15 genes cuyo tamaño difiere de la referencia.
<img width="1096" height="389" alt="TF Grupo08 (5)" src="https://github.com/user-attachments/assets/ecf74d03-7e2e-4af8-b907-a53ca51b02e3" />
<img width="876" height="494" alt="TF Grupo08 (6)" src="https://github.com/user-attachments/assets/4ac1400d-3d6d-47da-92fd-d8e57ecb476c" />
<img width="939" height="78" alt="TF Grupo08 (7)" src="https://github.com/user-attachments/assets/a56861c6-cedd-4933-aa4a-2b44cf74e54e" />
<img width="939" height="322" alt="TF Grupo08 (8)" src="https://github.com/user-attachments/assets/e4b74f76-d56e-4241-8995-1c9bad18b119" />

### Categorías de operón

| Categoría | Significado |
|---|---|
| `EXACTO` | Mismos genes, mismo orden y mismos tamaños |
| `NO_EXACTO_TAMANO` | Mismos genes y orden, pero algún gen con tamaño distinto |
| `NO_EXACTO_ORDEN` | Mismos genes en distinto orden |
| `NO_EXACTO_COMPOSICION` | Comparten genes, pero faltan o sobran |
| `UNICO_CEPA` | Ningún gen está en un operón de la referencia |
| `UNICO_REFERENCIA` | Operón de la referencia sin contraparte en la cepa |

### Estados de gen

| Estado | Significado |
|---|---|
| `EXACTO` | Mismo tamaño que en la referencia |
| `DIFIERE_TAMANO` | Está en la referencia, pero con tamaño distinto |
| `SOLO_CEPA` | No existe en la referencia |
| `AUSENTE_EN_CEPA` | Está en un operón de la referencia, pero falta en la cepa |

### Detalles clínicos

- El modo es avanzado solo si todos los archivos del lote tienen promotores o terminadores, para que la comparación sea justa.
- Los genes se comparan entre genomas por `gene=`; si no existe, por `product=` (si no es genérico) y, si tampoco, por `locus_tag`.
- Los genes se listan en orden de transcripción: en hebra negativa se invierten, así un operón invertido en otra cepa sigue siendo comparable.
- El script se detiene con error si falta un archivo, si algún archivo no tiene CDS o si no se infiere ningún operón en la referencia.
- Avisa si hay claves de gen repetidas (parálogos, transposasas), porque esos genes pueden compararse de forma ambigua.

---

## Estructura

```
proyecto/
├── bisturi.sh
├── farabeuf.sh
├── README.md
├── <genoma>_reporte_integral.txt          (salida de Bisturí)
└── Farabeuf_resultados_<referencia>/      (salida de Farabeuf)
    ├── Global_Comparativo.tsv
    ├── Operones_Comparados.tsv
    └── Genes_Comparados.tsv
```

---

## Caso clínico de ejemplo

```bash
./bisturi.sh ecoli_K12.gff
./farabeuf.sh ecoli_K12.gff cepa1.gff cepa2.gff
```

Formato de la historia clínica de Bisturí:

```
=========== REPORTE INTEGRAL DEL BISTURÍ ===========
Archivo analizado: ecoli_K12.gff
Modo de inferencia: ESTÁNDAR

--- ANÁLISIS 3: OPERONES PUTATIVOS (modo ESTÁNDAR, distancia <= 50 pb) ---

[Operón 1] (Seq: <secuencia> | Hebra: + | Genes: <n>)
  -> Gen: <nombre> [Coordenadas: <inicio>-<fin>] (<tamaño> pb)
  -> Gen: <nombre> [Coordenadas: <inicio>-<fin>] (<tamaño> pb)

Resumen General:
  - Total de operones putativos identificados: <N>
  - Total de genes CDS agrupados: <N>
```

---

## Notas

- Los operones son putativos: se infieren por distancia, hebra y, si existen, promotores y terminadores. No están validados experimentalmente. Que el diagnóstico sea convincente no lo hace definitivo.
- El umbral de 50 pb está en la variable `UMBRAL` al inicio de cada script y se puede modificar.

---

*Belén Cortés y Mateo Gallo · Diagnóstico Genómico*
