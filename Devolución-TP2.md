**Nota final grupal**: 8 (Se tiene en cuenta la entrega 1.)

Se evaluará diferentes aspectos del Trabajo Práctico N°2 de la materia Algoritmos y Programación III.

#### Rango de notas posibles
> M - R - B - MB

Corrector: Villores Alejo.

### Aspectos a evaluar
---
#### Modelo

B 

**[Leve]** Ciertos nombres de funciones y variables no son descriptivos.\
Ej. boolean estaPorAca(List<Casillero> casilleros);\
Ej. this.vaASer = vaASer;\
**[Medio]** Clase Danio es una clase anémica.\
**[Leve]** casillero.quitarInvisibilidadEnRango(4); --> 4 numero mágico\
**[Leve]** Codigo comentado es codigo muerto
```java
    public void extraerMineral() {
        /*if (ocupada) {
            throw new UnidadOcupada("La unidad ya atacó, se movió o extrajo mineral este turno");
        }*/
        int extraido = this.casillero.extraerMineral(10);
        /*if (!(extraido > 0)) {
            throw new UbicacionInvalida("No hay mineral en este casillero");
        }
        ocupada = true;*/
        this.inventario.agregarMineral(extraido);
    }
```
**[Leve]** private boolean estaEvolucionando --> Se podria delegar a una clase EstadoEnEvolucion, de esta manera podria escalar a varios estados previo a evolucionar.

Extra

Se podría haber hecho una distincion entre unidades terrestres y aéreas. De esa manera se evitaria el unidad.esVoladora() y se utilizaria sobrecarga de métodos
```java
public class CasilleroEspacial extends TipoCasillero {
    @Override
    public void ocupar(UnidadMovil unidad) throws UbicacionInvalida {
        if (unidad.esVoladora()){return;}
        throw new UbicacionInvalida("Ubicacion invalida");
    }

```
Acá se podria aplicar un refactor del tipo
```java
    public void recibirDanio(Danio danio) throws EstaDestruido {
        Danio danioARecibir = visibilidad.danioARecibir(danio);
        try {
            super.recibirDanio(danioARecibir);
        } catch (Exception EstaDestruido){
            this.inventario.unidadAEliminar(this);
            this.inventario.devolverSuministrosUnidad(COSTO_SUMINISTRO);
            throw new EstaDestruido("Unidad destruida");
        }
    }

// Por
    public void recibirDanio(Danio danio) throws EstaDestruido {
        try {
            visibilidad.recibirDanio(this.vida, danio);
        } catch (Exception EstaDestruido){
            this.inventario.unidadAEliminar(this);
            this.inventario.devolverSuministrosUnidad(COSTO_SUMINISTRO);
            throw new EstaDestruido("Unidad destruida");
        }
    }
```
De esa manera la visibilidad es la que dependiendo en que estado se encuentre modifica la vida o no.
#### Test

MB 

#### Informe

MB 

#### Video

MB 

**[Leve]** Falta los padrones y dni de algunos integrantes

#### Interfaz de usuario

B 

**[Medio/Grave]** Faltan instrucciones de como jugar\
**[Leve]** Padding en los bordes
