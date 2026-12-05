# MINI PROYECTO 02

**Asignatura:** UCOM250 - Organización y Arquitectura de Computadores  
**Integrantes:** Ricardo Perez, Eduardo Nogales  
**Año:** 2026  
**Fecha:** 04/12/2026

---

## Descripción

### Escenario

Este mini proyecto desarrolla dos programas independientes en lenguaje ensamblador MIPS para simular el procesamiento de datos operativos. El objetivo es aplicar la carga y almacenamiento en memoria, las operaciones aritméticas, la reutilización de registros y las bifurcaciones condicionales, así como analizar la arquitectura del procesador y los factores que influyen en su rendimiento.

**Escenario 1 — Control de producción de una fábrica:** Una planta de componentes electrónicos parte de registros de 24 y 40 unidades. El programa realiza sumas y restas sucesivas, actualiza registros temporales y comprueba una suma de control. Si el resultado es distinto de cero, guarda 303 en la variable `estado`; de lo contrario, guarda 0. Con los datos iniciales documentados, la suma de control es 96 y se almacena 303.

**Escenario 2 — Control de distribución de paquetes:** Una empresa de logística parte de registros de 45 y 60 paquetes. El programa calcula acumulados y diferencias, reutiliza registros y verifica el resultado de una operación final. Si la suma de control es distinta de cero, almacena 505 en `estado`; en caso contrario, almacena 0. Con los datos iniciales documentados, la suma de control es 180 y se almacena 505.

El proyecto comprende cuatro partes:

1. **Modelado e implementación inicial:** descripción y análisis de los escenarios, definición de variables en memoria, implementación de los programas MIPS y documentación de sus resultados.
2. **Análisis estructural del programa:** identificación de instrucciones de formatos R, I y J, análisis de sus campos y efectos sobre el procesador, y descripción de los componentes principales del datapath: PC, memorias, banco de registros, ALU, multiplexores y unidad de control.
3. **Modelos de ejecución y gestión de conflictos:** comparación de la ejecución no segmentada (monociclo) con la ejecución segmentada mediante un pipeline de cinco etapas (IF, ID, EX, MEM y WB). Se analizan las dependencias RAW, WAR, WAW y RAR, los riesgos estructurales y de control, y estrategias como forwarding, stalls, flush, predicción estática de saltos, separación de memorias, doble bombeo y renombramiento de registros. Según las latencias asumidas en el informe, los ciclos de reloj son de 800 ps y 200 ps, respectivamente.
4. **Optimización y patrones de acceso:** mapeo de las instrucciones `lw` y `sw`, cálculo de direcciones efectivas, análisis de la reutilización de registros y de la localidad temporal y espacial. Se comparan las políticas de mapeo directo, completamente asociativo y asociativo por conjuntos de la caché de datos, y se estudia el impacto de las reservas `.space 20` y `.space 28` sobre la distribución de las variables y el aprovechamiento de los bloques de caché.

**Uso:** Abrir [Mipsy Web](https://cgi.cse.unsw.edu.au/~cs1521/mipsy/), cargar o pegar el código MIPS de uno de los escenarios y ejecutarlo. Revisar los registros y la memoria para comprobar las operaciones y el valor final de `estado`. Cada programa se ejecuta por separado. Consultar el informe del proyecto para revisar el análisis teórico de los modelos de ejecución, los riesgos de segmentación, las direcciones de memoria y las políticas de caché.

---

### Referencias utilizadas

1. Bryant, R. E., & O'Hallaron, D. R. (2016). *Computer systems: A programmer's perspective* (3.ª ed.). Pearson.
2. CiteMaker. (s. f.). *CiteMaker CiteWeb | APA 7th Edn.* Chrome Web Store. https://chromewebstore.google.com/detail/citemaker-citeweb-apa-7th/naankklphfojljboaokgfbheobbgenka
3. Harris, S. L., & Harris, D. M. (2022). *Digital design and computer architecture: RISC-V / MIPS edition*. Morgan Kaufmann.
4. Hennessy, J. L., & Patterson, D. A. (2019). *Computer architecture: A quantitative approach* (6.ª ed.). Morgan Kaufmann.
5. Missouri State University. (s. f.). *MARS (MIPS Assembler and Runtime Simulator)*. https://computerscience.missouristate.edu/mars-mips-simulator.htm
6. Normas APA. (s. f.). *Citas APA*. https://normas-apa.org/citas/
7. Patterson, D. A., & Hennessy, J. L. (2020). *Computer organization and design MIPS edition: The hardware/software interface* (6.ª ed.). Morgan Kaufmann.
8. Stallings, W. (2022). *Computer organization and architecture: Designing for performance* (11.ª ed.). Pearson.
9. University of New South Wales. (s. f.). *Mipsy Web - MIPS Simulator*. https://cgi.cse.unsw.edu.au/~cs1521/mipsy/
