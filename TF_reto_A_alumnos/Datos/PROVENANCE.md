# Procedencia, licencia y referencias de los datos del reto A (lesiones de piel)

El curso **no ha generado** estos datos. Lo único que ha hecho es construir los conjuntos del
trabajo a partir de ellos: quitar una columna, separar el entrenamiento del test, asignar
identificadores nuevos y reducir las fotos.

**En el trabajo no se puede usar la fuente original ni ningún otro dato externo.** Se cita aquí
porque su licencia lo exige.

| | |
|---|---|
| Conjunto de datos | **PAD-UFES-20**: *a skin lesion dataset composed of patient data and clinical images collected from smartphones* |
| Autoría | Andre G. C. Pacheco, Gustavo R. Lima, Amanda S. Salomão, Breno Krohling, Igor P. Biral, Gabriel G. de Angelo, Fábio C. R. Alves Jr, José G. M. Esgario, Alana C. Simora, Pedro B. C. Castro, Felipe B. Rodrigues, Patricia H. L. Frasson, Renato A. Krohling, Helder Knidel, Maria C. S. Santos, Rachel B. Espírito Santo, Telma L. S. G. Macedo, Tania R. P. Canuto, Luíz F. S. de Barros. Programa de Assistência Dermatológica e Cirúrgica (PAD), Universidade Federal do Espírito Santo, Brasil |
| Repositorio | Mendeley Data, versión 1, <https://doi.org/10.17632/zr7vgbcyr2.1> |
| Licencia | **Creative Commons Atribución 4.0 Internacional (CC BY 4.0)**, <https://creativecommons.org/licenses/by/4.0/> |
| Artículo | Pacheco, A. G. C., y otros. «PAD-UFES-20: A skin lesion dataset composed of patient data and clinical images collected from smartphones». *Data in Brief* 32 (2020): 106221. <https://doi.org/10.1016/j.dib.2020.106221> |

## Qué se ha cambiado respecto al original

- **Filas.** Las 2298 fotos del conjunto, sin quitar ninguna: 1378 en el entrenamiento y 920 en
  el test.
- **Columnas.** Se conservan, con su nombre original, las 21 variables clínicas, los
  identificadores del paciente y de la lesión y el diagnóstico. Se ha retirado la columna
  `biopsed`.
- **Identificadores.** `id`, `patient_id` y `lesion_id` son códigos nuevos. El `id` sustituye al
  `img_id` original y da nombre al fichero de la foto.
- **Fotos.** Se han convertido de PNG a JPEG (calidad 90), sin metadatos. Las que tenían el lado
  mayor de más de 1024 píxeles se han reducido hasta ese tamaño, manteniendo la proporción;
  ninguna se ha ampliado.
- **Valores.** No se ha modificado ni imputado ningún valor de la tabla.

Los autores del conjunto no avalan este trabajo ni el uso que se hace aquí de sus datos.
