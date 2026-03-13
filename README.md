# LineaProduccion_IMB
Proyecto de Linea de Producción del curso Lean Tools de IMB Institute
# 🏭 Proyecto PLC Delta SX2 - Línea de Producción V1.0

¡Bienvenido a nuestro primer proyecto de automatización! 🎉 Este repositorio contiene los archivos de programación y documentación para el control de una línea de producción básica utilizando un **PLC Delta SX2**.

## 📋 Contenido del Repositorio

```
📦 PLC-Delta-SX2-Produccion-V1
├── 📁 ISP/                  # Archivos de programa (Ladder)
│   └── LINEA_PRODUCCION_V1.sx2
└── 📁 DPA/                  # Documentación del proyecto
    └── DOCU_LINEA_PRODUCCION_V1.pdf
```

## 🎯 Descripción del Proyecto

Este es nuestro **primer programa** de prueba para el PLC Delta SX2. Hemos creado un sistema de control sencillo pero funcional que simula una línea de producción básica. El programa está desarrollado en **lenguaje Ladder** y es ideal para:

- ✅ Aprender la programación básica de PLCs Delta
- ✅ Probar la comunicación entre sensores y actuadores
- ✅ Implementar un sistema de conteo de producción
- ✅ Validar el funcionamiento del hardware

## 🔧 Componentes del Sistema

### Sensores de Entrada:
| Sensor | Función | Emoji |
|--------|---------|-------|
| **Sensor de Nivel** | Verifica que haya suficiente material (líquido/granel) | 💧 |
| **Sensor Proximidad 1** | Detecta piezas en la entrada de la línea | 📦➡️ |
| **Sensor Proximidad 2** | Detecta piezas en la salida de la línea | ⬅️📦 |
| **Botón de Arranque** | Inicia el proceso manualmente | 🔘 |

### Salidas y Controles:
| Elemento | Función | Emoji |
|----------|---------|-------|
| **Salida de Ciclo** | Indicador luminoso o actuador | 💡 |
| **Contador Interno** | Lleva el conteo de piezas producidas | 🔢 |

## ⚙️ ¿Cómo Funciona?

### Lógica del Programa (Ladder):

1. **🔒 Verificación Inicial**
   - El sistema revisa que el sensor de nivel (💧) esté activo
   - Si no hay nivel suficiente, la línea no arranca

2. **▶️ Puesta en Marcha**
   - Presionamos el botón de arranque (🔘)
   - Se activa la memoria interna que habilita la producción

3. **📦 Detección de Piezas**
   - **Sensor 1** detecta cuando una pieza llega a la entrada
   - **Sensor 2** detecta cuando la pieza llega a la salida

4. **🔢 Conteo de Producción**
   - Cada vez que el Sensor 2 detecta una pieza, el contador suma +1
   - ¡Así sabemos cuántas piezas hemos producido! 🎯

5. **✨ Indicación Visual**
   - Una salida (💡) se enciende cada vez que se completa un ciclo

## 📊 Asignación de Entradas/Salidas (I/O)

```
┌─────────────────────────────────────────────────┐
│  ENTRADAS (X)                                   │
├─────────────────────────────────────────────────┤
│  X0  ──💰── Sensor de Nivel                      │
│  X1  ──📦── Sensor de Proximidad 1 (Entrada)     │
│  X2  ──✅── Sensor de Proximidad 2 (Salida)       │
│  X3  ──🔘── Botón de Arranque                     │
├─────────────────────────────────────────────────┤
│  SALIDAS (Y)                                     │
├─────────────────────────────────────────────────┤
│  Y0  ──💡── Indicador de Ciclo Completado         │
└─────────────────────────────────────────────────┘
```

## 🧪 Guía Rápida de Pruebas

### Para probar el sistema:
1. **Activar sensor de nivel** (💧 X0) - simula que hay material
2. **Presionar botón de arranque** (🔘 X3) - la línea se prepara
3. **Simular llegada de pieza** - activa Sensor 1 (📦 X1)
4. **Simular salida de pieza** - activa Sensor 2 (✅ X2)
5. **¡Ver el conteo!** - el contador (🔢) debe aumentar
6. **Verificar indicador** - la luz (💡 Y0) debe encenderse

## 🚀 Versiones

| Versión | Fecha | Descripción | Estado |
|---------|-------|-------------|--------|
| **v1.0** | Actual | Primer programa funcional - Pruebas iniciales | ✅ Completo |

## 📝 Notas Importantes

- ⚠️ Este es un programa **educativo/de pruebas**
- 🔌 Verificar la correcta conexión de los sensores antes de operar
- 📖 Revisar la documentación DPA para más detalles
- 🤝 Si tienes dudas, ¡no dudes en preguntar!

## 🛠️ Herramientas Necesarias

- Software **ISPSoft** (para programación Delta)
- Cable de programación para PLC Delta SX2
- Conocimientos básicos de Ladder

---

## 👥 Contribuidores

- **Equipo de Automatización** - Primer proyecto grupal 🎓

---

*¡Este es solo el comienzo! Próximamente mejoraremos el programa con más funciones.* 🚀

---
📅 **Última actualización:** Marzo 2026
🏷️ **Tags:** `PLC` `Delta` `SX2` `Automatización` `Ladder` `Industrial`

---

⭐ ¡Si te sirvió este proyecto, no olvides dejar una estrella! ⭐
