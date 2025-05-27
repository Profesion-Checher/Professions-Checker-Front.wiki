# Testeo del Frontend de Professions Checker

Cada página o componente tiene su propio test para garantizar que la información se muestra correctamente y que la aplicación funciona según lo esperado.

## Tests por Página

### `ProfessionList.vue`
Este componente es responsable de mostrar la lista de profesiones. Se realizaron los siguientes tests:

- **Muestra `"Cargando..."` mientras se obtienen los datos.**  
  *Este test verifica que se muestre un indicador de carga mientras los datos aún no están disponibles.*
  
- **Muestra la lista de profesiones después de cargar los datos.**  
  *Este test garantiza que, una vez que los datos son recuperados, se renderiza correctamente la lista de profesiones.*

- **Verifica que los salarios actuales sean correctos.**  
  *Este test comprueba que los valores de salario se muestran en el formato adecuado.*

---

## Tests por Componente

### `ProfessionCard.vue`
Este componente muestra información detallada sobre una profesión. Se validaron los siguientes aspectos:

- **Muestra la información correcta de la profesión.**  
  *Se comprueba que los datos pasados como `props` se muestran correctamente en el componente.*
  
  - Nombre de la profesión.
  - Salario actual en formato de moneda.
  - Nivel de experiencia.

### `ProfessionBarView.vue`
Este componente representa una barra con información resumida de una profesión. Los tests incluyen:

- **Renderiza la información correcta.**  
  *Verifica que los `props` pasados al componente se reflejan correctamente en la UI.*
  
  - Nombre de la profesión.
  - Salario actual en formato de moneda.

---
## Cómo ejecutar los tests
Desde la raíz del proyecto:
```bash
npm run test
```
Resultados:
```bash
✓ ProfessionList.vue › Muestra "Cargando..." mientras se obtienen los datos
✓ ProfessionList.vue › Muestra la lista de profesiones después de cargar los datos
✓ ProfessionList.vue › Verifica que los salarios actuales sean correctos
✓ ProfessionCard.vue › Muestra la información correcta de la profesión
✓ ProfessionBarView.vue › Renderiza la información correcta

Test Files  3 passed (3)
      Tests  5 passed (5)
   Start Time  14:22:01
   Duration    1.46s
```



