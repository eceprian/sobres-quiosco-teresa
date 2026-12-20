# Sobres sorpresa del quiosco de doña Teresa

Hay proyectos serios y luego está esto. ¿Qué esconde esta tierna ancianita en los sobres? Déjate llevar, sucumbe a la tentación. Un guiño a aquellos sobres sorpresa que comprábamos de niños en los quioscos, aquí pasado por el filtro bizarro de la inexistente Factoría Bisturí S.L.: regalos ficticios, vales imposibles y alguna que otra trastada de mostrador.

Entra aquí: usa el enlace de GitHub Pages que aparece en **About** (o visita directamente https://eceprian.github.io/sobres-quiosco-teresa/).

## Finalidad
Ofrecer una experiencia web estática, rápida y sin registro para revivir el suspense del quiosco, sacar un regalo absurdo o un castigo de barra y moverlo por ahí.

## Acciones y flujos principales
1. **Explorar y activar audio:** pulsar `#musicBtn` para alternar la música de fondo (`musica-suave.mp3`).
2. **Destripar un sobre:** tocar o hacer clic en cualquiera de los sobres flotantes en `#skyArea` para disparar la sacudida, el rasgado (`rasgar-sobre.mp3`) y sumar al contador global.
3. **Ver el regalo y la reacción:** abrir `#fortuneModal` con la leyenda `¡Sobre abierto!`, `sobre-abierto.png`, lo que ha salido en `sorpresas.txt`, doña Teresa (`positivo-egb.png` a la izquierda o `negativo-egb.png` a la derecha) y sonido reactivo (`aplauso.mp3` o `abucheo.mp3`).
4. **Seguir rachas:** tras 3 o más resultados seguidos del mismo signo (o al romper una racha mala de 3+ con un positivo), aparece `#streakNote` con frases rotativas en *Special Elite*.
5. **Compartir o copiar:** envío directo por **WhatsApp** (desde el modal, con la racha activa si toca, o desde la portada) y **Copiar frase** (con respaldo de portapapeles) para pegar y compartir en otras redes o apps según el dispositivo.
6. **Repetir o cerrar:** pulsar **¡Abrir otro sobre!**, clic fuera del modal o `Escape`.

## Estructura y dependencias
- `index.html`: interfaz, animaciones, mazo sin repetición inmediata, rachas y compartición.
- `sorpresas.txt`: banco de regalos, vales y trastadas prefijadas con `(+) ` / `(-) ` o `+|` / `-|` (con respaldo interno si falla la carga).
- Recursos multimedia: `titulo.png`, `titulo-movil.png`, `sobre01.png`–`sobre07.png`, `sobre-abierto.png`, `positivo-egb.png`, `negativo-egb.png` y MP3 asociados (`musica-suave.mp3`, `rasgar-sobre.mp3`, `aplauso.mp3`, `abucheo.mp3`).
- Contadores externos: Abacus (`factoriabisturi_sobresquioscoteresa` para `visitas` y `sobres`, con respaldo en `localStorage`).

## Mantenimiento
- **Añadir contenido:** edita `sorpresas.txt` con una entrada por línea usando `(+) ` o `+|` para lo favorable y `(-) ` o `-|` para lo puñetero; si falla la carga del archivo, entrará en juego el respaldo interno del código.
- **Orden y equilibrio:** mantén primero el bloque completo de `(+)` y detrás el de `(-)`, procurando conservar la misma cantidad de entradas en ambos lados.
- **Probar antes de publicar:** ábrelo con un servidor local (no solo con doble clic) para comprobar bien la carga de `sorpresas.txt` y los audios.
- **Publicar:** haz commit del cambio y espera a que GitHub Pages actualice.
