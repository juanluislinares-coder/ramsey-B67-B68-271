# El número de Ramsey de libros R(B_67, B_68) es 271

Juan Luis Linares O. (ORCID https://orcid.org/0009-0007-6510-8409) · 26 de diciembre de 2026 · S1N · Versión en español del 28 de diciembre de 2026

B_k es el libro de k páginas, es decir, k triángulos que comparten una arista. Este paquete da una coloración en rojo y azul de K_270 sin B_67 rojo ni B_68 azul. Junto con la cota superior R(B_{n-1}, B_n) <= 4n-1 de Rousseau y Sheehan (1978), esto demuestra que R(B_67, B_68) = 271, el caso n = 68. Se sabía que el valor era 270 o 271.

| Archivo | Contenido |
|---|---|
| Ramsey270_es.pdf, Ramsey270_es.tex | Nota de dos páginas con la construcción y una comprobación con 67 desigualdades enteras |
| Ramsey270.pdf, Ramsey270.tex | La misma nota en inglés |
| README.md | Esta página en inglés |
| A_R204165_m135.txt, B_CERO_270.txt | Los dos conjuntos de residuos módulo 135 (la primera letra es un rótulo) |
| verify.py | Comprobación independiente en Python, sin dependencias |
| verificar.s1n | Comprobación exhaustiva independiente en S1N-PROG |
| Ramsey270.lean | Demostración en Lean 4 de las dos cotas |
| SHA256SUMS.txt | Sumas de control de los archivos |

## Comprobación rápida

    python3 verify.py
    shasum -a 256 -c SHA256SUMS.txt

El programa necesita Python 3.10 o posterior y tarda alrededor de un segundo. Construye la coloración y examina las 36 315 aristas. Los conteos esperados son 18 090 aristas rojas con a lo sumo 66 páginas y 18 225 aristas azules con a lo sumo 67 páginas.

## Demostración formal

Ramsey270.lean importa Mathlib y contiene los dos conjuntos y todas las definiciones. El entorno verificado usó Lean 4.29.1 y la revisión 5e932f97dd25535344f80f9dd8da3aab83df0fe6 de Mathlib. Desde un proyecto de Lean con esa revisión de Mathlib compilada, ejecutar

    lake env lean /ruta/a/Ramsey270.lean

Para ver las dependencias, agregar la línea siguiente a una copia de trabajo y ejecutar Lean de nuevo. Los axiomas esperados son propext, Classical.choice y Quot.sound.

    #print axioms ramsey_B67_B68_eq_271

El teorema enuncia directamente las dos cotas consecutivas. Una coloración simétrica con 270 vértices evita ambos libros, y toda coloración simétrica con 271 vértices tiene una arista roja con al menos 67 páginas rojas o una arista azul con al menos 68 páginas azules. La cota superior es de Rousseau y Sheehan. El archivo la demuestra de nuevo en vez de suponerla. La demostración compilada también se comprobó con leanchecker.

## Procedencia

Juan Luis Linares O. dirigió el trabajo con su sistema S1N. La asistencia de inteligencia artificial fue de Claude, Gemini y OpenAI Codex. La coloración se halló con una búsqueda por computador en una GPU. La demostración no depende de la búsqueda.

Casos relacionados del mismo autor: R(B_63, B_64) = 255 (https://doi.org/10.5281/zenodo.25422277) y R(B_64, B_65) = 259 (https://doi.org/10.5281/zenodo.25432296).

Licencia: CC BY 4.0.
