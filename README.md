<div align="center">

<img src="proyecto-completo/villali-logo.png" alt="Logo de Distribuidora Villali" width="180" />

# Distribuidora Villali

### Del campo a la entrega, una operación conectada

Plataforma académica de gestión agropecuaria para organizar productos, inventario, pedidos, distribución y facturación.

**4 sprints** &nbsp; · &nbsp; **20 historias de usuario** &nbsp; · &nbsp; **10 roles**

[Abrir la aplicación](https://villali-staging.onrender.com/) &nbsp; · &nbsp; [Explorar los sprints](sprint/README.md) &nbsp; · &nbsp; [Consultar el código](proyecto-completo/README.md)

---

<img src="proyecto-completo/documentacion/img/vista-pagina-villali.jpg" alt="Portada de Villali con las líneas de nutrición animal y acceso al portal" width="100%" />

<sub>Nutrición animal, atención al productor y seguimiento de la operación en un mismo portal.</sub>

</div>

## Equipo del proyecto

| Estudiantes |
| --- |
| **Brayan Esteban Cruz Arango** |
| **Cesar Johan Casado Calderon** |
| **Cristian Danilo Pineda Ramirez** |

## Explora el proyecto

| Quiero… | Acceso directo |
| --- | --- |
| Ver la plataforma | [Abrir Villali en Render](https://villali-staging.onrender.com/) |
| Entrar con mi cuenta | [Iniciar sesión](https://villali-staging.onrender.com/entrar) |
| Revisar el alcance y los anexos | [Documentación de los cuatro sprints](sprint/README.md) |
| Instalar y ejecutar el programa | [Guía del proyecto completo](proyecto-completo/README.md) |
| Consultar las pruebas automatizadas | [GitHub Actions](https://github.com/braescrus14-cloud/Distribuidora/actions) |
| Comparar las entregas anteriores | [Versiones históricas](proyecto-completo/documentacion/Versiones.md) |

## Un recorrido de cuatro sprints

Cada incremento tiene su documentación, una guía de pruebas y un registro para comprobar los resultados y la aceptación.

| Incremento | Alcance | Documentación | Pruebas | Registro |
| --- | --- | --- | --- | --- |
| **Sprint 1** · HU-01–05 | Acceso, usuarios, catálogo e inventario | [Ver sprint](sprint/sprint-1/README.md) | [Paso a paso](sprint/sprint-1/Guia_Verificacion_Sprint_1.md) | [Verificación](sprint/sprint-1/VERIFICACION.md) |
| **Sprint 2** · HU-06–10 | Proveedores, compras, clientes y pedidos | [Ver sprint](sprint/sprint-2/README.md) | [Paso a paso](sprint/sprint-2/Guia_Verificacion_Sprint_2.md) | [Verificación](sprint/sprint-2/VERIFICACION.md) |
| **Sprint 3** · HU-11–15 | Distribución y evidencia de entrega | [Ver sprint](sprint/sprint-3/README.md) | [Paso a paso](sprint/sprint-3/Guia_Verificacion_Sprint_3.md) | [Verificación](sprint/sprint-3/VERIFICACION.md) |
| **Sprint 4** · HU-16–20 | Facturación, recaudo y cierre | [Ver sprint](sprint/sprint-4/README.md) | [Paso a paso](sprint/sprint-4/Guia_Verificacion_Sprint_4.md) | [Verificación](sprint/sprint-4/VERIFICACION.md) |

## Tecnología y almacenamiento

| Capa | Tecnología |
| --- | --- |
| Interfaz | HTML, CSS y JavaScript |
| Servidor | Python |
| Persistencia en la nube | MongoDB Atlas |
| Alojamiento | Render |
| Integración continua | GitHub Actions |

La facturación DIAN y los pagos PSE utilizan simuladores académicos, sin validez fiscal ni movimientos de dinero real.

## Organización del repositorio

```text
sprint/                  Documentación y verificación por incremento
  sprint-1/
  sprint-2/
  sprint-3/
  sprint-4/
proyecto-completo/       Aplicación integrada de los cuatro sprints
  documentacion/        Entrega, versiones y guía de despliegue
.github/workflows/      Pruebas automatizadas por sprint
render.yaml             Configuración del servicio
```

Las copias históricas de cada cierre están conservadas mediante etiquetas de Git. El programa vigente se encuentra en `proyecto-completo`.

<details>
<summary><strong>Configuración de despliegue en Render</strong></summary>

La carpeta raíz del servicio debe ser `proyecto-completo`. La guía detalla el ajuste y las variables de conexión a MongoDB Atlas para el entorno gratuito.

[Consultar el despliegue paso a paso](proyecto-completo/documentacion/Despliegue_Render.md)

</details>

---

<div align="center">

**Distribuidora Villali** · Proyecto académico

Brayan Esteban Cruz Arango · Cesar Johan Casado Calderon · Cristian Danilo Pineda Ramirez

</div>
