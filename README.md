# Buscador de pasajes Smiles (millas)

Herramienta personal para buscar pasajes con millas en **Smiles** (programa de GOL).

Se construye en dos etapas:

1. **CLI de Smiles** generado con [Printing Press](https://github.com/mvanhorn/cli-printing-press)
   a partir de un HAR capturado del navegador (Smiles no tiene API pública).
2. **App en Python 3.12** que usa ese CLI por debajo, busca en **aeropuertos cercanos**,
   junta los resultados y permite **filtrar** por millas, clase, escalas, horario, duración y aerolínea.

> 🚧 En construcción. Estado actual: **FASE 0** (setup + captura de HAR).
> Mirá **[`SETUP.md`](./SETUP.md)** para instalar el generador y capturar el HAR.

## Estructura (en progreso)

```
capturas/      # acá va tu smiles.har (NO se versiona — es secreto)
SETUP.md       # instalación, captura de HAR, manejo de credenciales
```
