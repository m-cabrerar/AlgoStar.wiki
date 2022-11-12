## Entrega 1
---
Estado: Aprobada 

⚠️ **Importante** ⚠️\
Esta entrega que no posee código afectará a la nota final
En caso de repetirse esta situación, la entrega quedará desaprobada. 

### Asistencia ✅ ❌ 
- Camila Gonzales  ✅
- Ana Victoria Zarate Cruz ✅
- Mateo Cabrera Rodriguez ✅
- Pilar Paz Blanco ✅

### Casos de usos

**Caso de uso 1**\
Criadero se inicia con 3 larvas, se consume una para engendrar un zángano, le quedan 2 y después de 1 turno vuelve a tener 3 larvas. Lo mismo al consumir 2 y las 3 larvas, verificar que se regeneren acorde a los tiempos estipulados.

**Caso de uso 2**\
Verificar que cada edificio / construcción tarde en construirse lo que dice que tarda y que recién están “operativos” cuando ya se terminaron de construir.

**Caso de uso 3**\
Verificar que solo Asimilador y extractor se puedan construir sobre el gas.

**Caso de uso 4**\
Verificar que extractor sin zánganos trabajando no genera gas. Verificar que con 1 saca 10, con 2 20, con 3 30 y que no puede recibir a un 4to zángano porque está lleno. Verificar que el Asimilador recoge gas una vez construido según lo estipulado.

**Caso de uso 5**\
Verificar que no se puedan construir edificios fuera del rango de un pilon o fuera del moho.

**Caso de uso 6**\
Verificar el crecimiento del moho acorde a lo estipulado.

**Caso de uso 7**\
Verificar la recolección de minerales para ambas razas.

**Caso de uso 8**\
Verificar que sino se tienen los recursos no se pueden construir los edificios (Para cada edificio para cada raza).

**Caso de uso 9**\
Verificar que un edificio protoss sigue operativo si le destruyen un pilon que lo energiza pero aún está dentro del rango de otro que también lo energiza.

**Caso de uso 10**\
Verificar que al dañar una construcción zerg, la misma recupera la vida por turnos hasta volver a tener el 100%.

**Caso de uso 11**\
Verificar que al dañar una construcción protoss sin quitarle todo el escudo, la misma recupera su escudo por turnos hasta volver a tener el 100% del mismo

**Caso de uso 12**\
Verificar que al dañar una construcción protoss quitandole todo el escudo y parte de la vida la misma recupera SOLO su escudo por turnos hasta volver a tener el 100% del mismo.

**Caso de uso 13**\
Se destruye un criadero e igual se puede seguir construyendo sobre el moho que dejó.

**Caso de uso 14**\
Un pilón no puede energizar en un área ya cubierta por moho (Es decir las construcciones protoss no se pueden hacer sobre moho, por más que estén dentro del alcance de un pilón).\
El moho se puede expandir por un área no ocupada (es decir que no tenga un  edificio ya construido) aunque ésta esté energizada por un pilón.

**Caso de uso 15**\
Verificar que no se sigan recolectando ni gas ni mineral una vez agotados los recursos del nodo mineral o del volcán.

**Caso de uso 16**\
Verificar que no se pueda construir sobre un volcán con una edificación ya existente (propia o del enemigo)\
Verificar que no se pueda construir un nexo mineral si hay un zángano trabajando en él y viceversa (zángano no puede extraer mineral si ya tiene un nexo construido sobre el nodo).

**Caso de uso 17**\
Verificar las “correlativas” de construcción.

### Observaciones

✅ Bien el diagrama
✅ Bien los test y los asserts
❌ Falta código que validen los test...