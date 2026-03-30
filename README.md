# notaria-docs

Material documental de referencia para uso interno de la Notaría.

## Descripción

Repositorio centralizado de textos legales y documentos de referencia relevantes para la práctica notarial en México. Los documentos se almacenan en formato de texto plano y corresponden a versiones oficiales publicadas en el Diario Oficial de la Federación (DOF) u otras fuentes gubernamentales.

Este repositorio **no es un proyecto de software** — no contiene código fuente, sistema de construcción ni pruebas automatizadas.

## Inventario de documentos

| Archivo | Descripción | Fuente | Vigencia |
|---------|-------------|--------|----------|
| [`LFPIORPI.txt`](LFPIORPI.txt) | Ley Federal para la Prevención e Identificación de Operaciones con Recursos de Procedencia Ilícita ("Ley Anti-Lavado"). 966 líneas. | DOF, publicada 17-10-2012 | Desde 17-07-2013 |

## Relevancia para la Notaría

Los Fedatarios Públicos (notarios) están expresamente señalados como sujetos obligados por la LFPIORPI. Sus obligaciones principales incluyen:

- Identificar a clientes y Beneficiarios Controladores en actos notariales que constituyan Actividades Vulnerables.
- Presentar Avisos ante el SAT cuando corresponda.
- Llevar registros de operaciones que superen los umbrales monetarios establecidos.
- Restringir pagos en efectivo en actos de compraventa de inmuebles y otros actos notariales conforme a los límites legales.

## Uso

Para consultar disposiciones específicas, buscar por número de artículo o término dentro de los archivos `.txt`:

```
grep -n "Artículo 17" LFPIORPI.txt
```

Los términos definidos se encuentran principalmente en el Artículo 3 de la LFPIORPI.

---

> **Nota:** Los documentos almacenados son copias textuales de fuentes oficiales. Cualquier resumen o interpretación generada por herramientas de IA es de carácter orientativo y no sustituye el texto legal vigente.
