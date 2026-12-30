# residuo-suma-digitos
# Descomposición del residuo cuadrático de la suma de dígitos en base $b$

*Autor:* Juan Sebastián Valencia Chara  
*Licencia:* [CC BY 4.0](https://creativecommons.org)  

[![DOI](https://zenodo.org)](https://doi.org/10.5281/zenodo.25801311)
[![LaTeX](https://shields.io)](https://latex-project.org)

https://doi.org/10.5281/zenodo.25801311

---

## Resumen

Este repositorio contiene el artículo matemático, el código fuente en LaTeX y los apuntes originales donde se establece un puente entre la *geometría de los espacios euclidianos* y la *teoría elemental de números*. 

Al representar un entero no negativo $N = \sum_{i=0}^n d_i b^i$ como un producto interno en $\mathbb{R}^{n+1}$, se combinan la *identidad de Lagrange* y la *desigualdad de Cauchy-Schwarz* con la fórmula aritmética clásica de partes enteras para deducir una identidad cerrada que cuantifica exactamente el residuo geométrico-aritmético total ($E_{\text{Total}}$) de la suma de dígitos $s_b(N)$.

---

## Resultado Principal

Para todo $N \in \mathbb{Z}{\ge 0}$ con representación en base $b \ge 2$, la suma de sus dígitos $s_b(N) = \sum{i=0}^n d_i$ satisface:

$$s_b(N) = \frac{1}{b-1}\left(\frac{N^2}{S} + E_{\text{Total}}\right) \ge \frac{N^2}{(b-1)S}$$

donde $S = \sum_{i=0}^n b^{2i} = \frac{b^{2n+2}-1}{b^2-1}$ y el residuo total $E_{\text{Total}} = \varepsilon + \sum_{i=0}^n \varepsilon_{d_i} \ge 0$ queda determinado exclusivamente en función de $N$, $b$ y $n$ mediante:

$$E_{\text{Total}} = (b-1)\left(N - (b-1)\sum_{k=1}^n \left\lfloor \frac{N}{b^k} \right\rfloor\right) - \frac{N^2(b^2-1)}{b^{2n+2}-1}$$

---

## Contenido del Repositorio

* 📄 *descomposicion_residuo_digitos.pdf*: Artículo completo con demostraciones paso a paso y ejemplo numérico ($N=25, b=10$).
* 📝 *main.tex*: Código fuente en LaTeX del documento.
* 🖼️ *pizarras/*: Fotografías del desarrollo manuscrito original.

---

## Desarrollo Original en Pizarra

El planteamiento nació al conectar la cota proyectiva de Cauchy-Schwarz con las holguras individuales de los dígitos y cerrar la igualdad mediante series geométricas y función piso:

| 1. Planteamiento vectorial y cota de Cauchy-Schwarz | 2. Cierre algebraico y serie geométrica |
| :---: | :---: |
| ![Planteamiento vectorial](pizarras/pizarra1.jpg) | ![Cierre algebraico](pizarras/pizarra2.jpg) |

---

## Cómo citar este trabajo

Si deseas referenciar esta nota matemática, puedes utilizar la siguiente entrada BibTeX (actualiza el DOI con el enlace generado en Zenodo):

bibtex
@misc{valencia2026residuo,
  author       = {Valencia Chara, Juan Sebastián},
  title        = {Descomposición del residuo cuadrático de la suma de dígitos en base b},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25801311},
  url          = {https://doi.org/10.5281/zenodo.25801311}
}
