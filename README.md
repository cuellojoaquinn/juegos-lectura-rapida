# Juegos de lectura rápida

Juegos en español inspirados en *El libro de la lectura rápida*, de Tony Buzan.

## Percepción 1

Una palabra o un número aparece un instante (de 1 a 0,02 segundos) y hay que escribirlo en el mismo lugar.

- Partidas de 10 intentos con puntaje, o práctica libre.
- Hasta 8 jugadores por turnos, con resultados finales.
- Ranking de los 10 mejores, guardado en el navegador.

Con el botón de arriba a la derecha se cambia entre modo claro y oscuro; la elección queda guardada en el navegador.

## Cómo levantarlo

HTML, CSS y JavaScript, sin dependencias ni compilación:

```
python3 -m http.server 8123 --bind 127.0.0.1
```

Después, abrir http://127.0.0.1:8123/

Para sumar palabras, agregarlas a la lista `PALABRAS` en `index.html`.
