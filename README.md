# Sistemas Operativos — Modern Operating Systems (5.ª Edición)

Compendio de estudio en español basado en *Modern Operating Systems* (5.ª Edición) de **Andrew S. Tanenbaum** y **Herbert Bos**.

> Elaborado a partir de resúmenes propios de materias universitarias y secciones resumidas y estructuradas con herramientas de IA.

---

## Qué incluye este material

* **Cobertura completa:** Desarrollo teórico de los **12 capítulos** del libro + un **Anexo de Repaso** con fórmulas y glosario de siglas.
* **Enfoque práctico:** Tablas comparativas, diagramas, figuras explicadas, autoevaluación con ejercicios resueltos al final de cada capítulo.

---

## Actualizaciones sobre el libro:

El material **moderniza** incorporando estándares actuales:

* **Linux:** Nuevos planificadores (**EEVDF**), gestión de memoria (**SLUB**, 5 niveles), E/S multihilo (**`blk-mq`**) y aislamiento de procesos (**`namespaces`**, **`seccomp-bpf`**).
* **Android:** APIs modernas (**WorkManager**, `memfd`), arquitectura modular (**Project Treble**) y cifrado/arranque seguro (**FBE**, **AVB**, **TrustZone**).
* **Windows 11:** Cambios en el kernel (**HAL** fusionada, **ARM64EC**), subsistemas (**WSL 2**, baja de **WSA**) y seguridad basada en hipervisor (**VBS/HVCI**, **CET**).
* **Seguridad y Hardware:** Mitigaciones de CPU y canales laterales (**Spectre/Meltdown**, **KPTI**, **Retpoline**, **Evict+Time**), proteccion de memoria (**PAC/MTE**, **Intel CET**, **SMEP/SMAP**, **TEEs**, **`Safe-Linking`**) y arranque medido/E/S (**TPM 2.0**, **IOMMU** contra ataques **DMA**).
* **General:** Almacenamiento flash (**NVMe**, **F2FS**), virtualización ligera (**Firecracker**, **gVisor**, **SR-IOV**), notación **IEC** y protocolos web modernos (**HTTPS**, **HTTP/3**).



---

## Índice de capítulos

1. **Introducción:** Historia, hardware, llamadas al sistema y estructuras de kernel.
2. **Procesos e Hilos:** Hilos, servidores por eventos, sincronización, IPC (RCU, semáforos) y planificación.
3. **Administración de Memoria:** Memoria virtual, paginación multinivel, TLB y reemplazo de páginas.
4. **Sistemas de Archivos:** *i-nodes*, FAT, *journaling*, LFS, F2FS, VFS y respaldos.
5. **Entrada / Salida:** DMA, discos HDD/RAID, SSD/NVMe, relojes y gestión energética.
6. **Interbloqueos (*Deadlocks*):** Condiciones de Coffman, Algoritmo del Banquero, prevención y *livelock*.
7. **Virtualización y la Nube:** Hipervisores Tipo 1/2, VT-x/AMD-V, EPT, SR-IOV y contenedores.
8. **Sistemas Multiprocesador:** UMA/NUMA, coherencia de cachés, sincronización y *middleware*.
9. **Seguridad:** TCB, ACLs vs. capacidades, criptografía, Spectre/Meltdown y endurecimiento.
10. **Caso de Estudio 1 (UNIX, Linux y Android):** Kernel Linux (`task_struct`, *buddy/slab*) y arquitectura Android (ART, Binder, Doze).
11. **Caso de Estudio 2 (Windows 11):** Arquitectura NT, Object Manager, IRPs, NTFS y VBS/HVCI.
12. **Diseño de Sistemas Operativos:** Mecanismo vs. política, portabilidad y rendimiento.
13. **Anexo de Repaso:** Fórmulas, algoritmos clave y glosario de siglas.
---

## Créditos
* **Libro:** *Modern Operating Systems* (5th Edition) — Andrew S. Tanenbaum & Herbert Bos.
