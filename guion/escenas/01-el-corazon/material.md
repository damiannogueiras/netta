# 01. Presentación — material de sonido

> **Qué es este fichero.** Lo que en la escena 01 **se oye y se ve**: los sonidos, los vídeos y
> las variaciones de música, con sus números, y los prompts para el agente que construye.
> **Es de la sesión de Ableton.** El texto de la escena es `libreto.md`, y es de Guion. Nadie
> toca el fichero del otro.
>
> **Creado el 2026-10-02** al separar el material por escena. Antes vivía en
> `recursos/audiovideo.md`, que desde ahora es solo el método: vocabulario, reglas de numeración,
> arquitectura del Set y el panel.

## Estado

**La escena está en `revisada`** (2026-10-13, primera por la puerta). Texto cerrado, no se toca.
Los números de abajo **existen**: son los primeros que se gastan en la obra.

- **Cinco efectos `S-01`–`S-05`**, en orden del libreto. `S-01` suena dos veces (abre y vuelve
  tras la RCP): mismo sonido = mismo código, **una sola fila**.
- **Una variación `M[01-02]`** (`01` = «Avivas el fuego»; `vv=01` reservado al original sin
  tocar, así que la primera construida es la `02`).
- **Ningún `V-nn`.** El `** fade muy suave en la pantalla del lateral **` es **luz, sin
  sonido**: no es un vídeo, no gasta número.
- **La voz del titiritero es en vivo** (micro, grupo `voz`): sin clip, sin número.
- **Ningún prompt de este fichero se ha ejecutado.** Están preparados para el agente con Live
  delante; se escriben para que no se pierdan.

## Qué suena

| En el libreto | Código | Qué es | Pista | Launch Mode | Estado |
|---|---|---|---|---|---|
| `>> un latido` (abre, antes de que entre nadie) | **S-01** | el corazón del titiritero consigo mismo. **Suena también en la 11** (espejo): una sola fila, escenas `01 y 11` | `latido-suyo` | Repeat + parada propia | sin construir |
| `>> un latido de niño` | **S-02** | «más vivo y divertido»: más rápido, más ligero | `latido-niño` | Repeat + parada propia | sin construir |
| `>> un latido techno` | **S-03** | «tipo techno, con mucha marcha». **No es un cuerpo: es una máquina** | `latido-joven` | Repeat + parada propia | sin construir |
| `>> un pitido de parada` | **S-04** | tono continuo de monitor hospitalario. **El único que no es un latido** | `latido-parada` | Repeat + parada propia | sin construir |
| `>> el latido que vuelve` (tras la RCP) | **S-01** | el mismo sonido que abre: se relanza, no se gasta número | `latido-suyo` | — (es S-01) | — |
| `>> un latido que se enamora` | **S-05** | «empieza lento y luego se acelera»: rampa de velocidad **dentro del clip** | `latido-chica` | Repeat + Repitch + parada propia | sin construir |
| `>> ♪ «todo menos las voces»` | **M[01-02]** | la música tal cual, sin voces; entra casi con la escena, de fondo y suave, con el latido debajo, y queda durante el monólogo | `mus-guitar` + `mus-bajo` + `mus-percusion` + `mus-palos` + `mus-aire` (cadena: un clip por pista, lanzamiento conjunto) | Trigger + parada propia | sin construir |
| el titiritero habla | — | voz en vivo, micro al grupo `voz`. Sin clip | `voz-titiritero` | — | decidido: en vivo |

### Los cinco corazones se quedan sonando

Decidido por el autor el **2026-09-30**: *cinco clips de latidos, van sonando según el operador,
quedan en bucle hasta que el operador los para*.

- **`Launch Mode: Repeat` en los cinco** (S-04 incluido: el pitido de monitor es un tono
  continuo), y **un botón de parada por clip**. No puede ser global: en la parada hay que dejar
  sonar el pitido mientras **vuelve** S-01, y en la 11 el latido crece mientras suena.
- **Un clip en bucle tiene que entrar en bucle de verdad.** La cola del prototipo eran 5–7 s;
  en bucle, esa cola **se enrolla** sobre el siguiente latido y suena a *flam*. Por tanto **el
  largo del clip lo fija el tempo** —un número entero de tiempos— y la cola tiene que terminar
  antes del siguiente golpe.
- **Un bucle tiene que ser aburrido a propósito.** El público tiene que poder dejar de oírlo. Un
  sonido en bucle que se vuelve interesante se nota, y se nota en la 01, que es donde está el
  fuego.
- **S-05 es el motivo vivo del Repitch** (decidido 2026-09-30, por la chica): el operador sube el
  pitch mientras ella se enamora. El acelerón sigue a la actuación, no al reloj. Verificar en la
  máquina el comportamiento de `Repeat` combinado con `Repitch`.

### El estetoscopio es un envío, no un bus

El aparato es **de mentira**: nunca lee el corazón de nadie, y **todos los latidos salen de
Ableton**. No hay micro de público ni ninguna fuente real. Aun así explica de dónde sale el
sonido: la membrana se come los agudos y deja el «lub-dub».

En el Set eso es el envío al Return `Dentro`, **uno por pista**:

- S-01, S-02 y S-05 mandan al `Dentro` (corazones de verdad).
- S-03 y S-04 con el envío a cero: se oyen en la sala —el estetoscopio **miente, y a propósito**,
  porque el techno ya no es un cuerpo y por un estetoscopio una parada se oiría como silencio,
  no como pitido.

`TODO(preguntar):` **si la membrana se levanta en esos dos o no.** Las dos respuestas cuestan un
knob, no una reconstrucción.

## Qué se ve

- **`** fade muy suave en la pantalla del lateral **` — luz.** Aparece el titiritero. No es un
  vídeo (`V-nn` no existe aquí), no lo dispara el operador del sonido, no gasta número.
- **El negro.** Como la imagen es una proyección, tiene que poder cortarse a negro igual que
  todo el sonido se calla, y con el ruido de un proyector detrás el negro tiene que ser un negro
  de verdad, no el gris de la lámpara.

## La música

**Una variación, del «Avivas el fuego» (pista 01):** *«todo menos las voces»*. La música tal
cual sin voces —decisión del autor 2026-10-13—, no «solo las guitarras»: esa propuesta anterior
queda anulada (y con ella la pregunta del comp `_7`/`_8` y la de qué guitarra es la «limpia»).

```
M[01-02]   tt = 01, del «Avivas el fuego»   ·   primera variación construida (01 = original)
```

**El material: 47 stems** (todo `recursos/musicas/Avivas el Fuego - files/` **menos las 28
tomas de voz**: 12 de `ALEX*`, 12 de `TANIA*`, 4 de `IAGO*`). Reparto por pista:

| Pista | Qué entra |
|---|---|
| `mus-guitar` | `GUIT 440/441/8 440/LINE/ROOM L/ROOM R` + `ACU V44` |
| `mus-bajo` | `BASS DI`, `BASS PEDALES` |
| `mus-percusion` | `KICK ×4`, `CAJA`, `DARBOUKA`, `TOM 1/2`, `SHAKER ×4`, `RIDE`, `SNR ×2`, `HH` |
| `mus-palos` | `Palmas`, `Palmas combinado` |
| `mus-aire` | `ROOM L/R 040`, `ROOM 58`, `GOLIAT`, `OH L/R`, `Audio 164` |

**Un código, varios clips:** `M[01-02]` no es un clip, es el sonido; se construye como cadena —
un clip por pista lanzados juntos— y su parada es propia. La mezcla (nivel contra el latido, que
va debajo) no se cierra hasta tener la escena delante: es decisión de mezcla, no de sonido.

## Los prompts

Ninguno ejecutado. Para el agente con Live 12 y el Set desplegado (`recursos/audiovideo.md`).

### S-01–S-05 — los latidos de bombo — preparado

> Copia y pega tal cual:
>
> ```
> Voy a construir cinco clips de latido en este Set de Ableton Live 12. Contexto antes de nada.
>
> En nuestra documentación, FILA es lo que el manual llama "Scene" (fila de la Session View).
> ESCENA es una escena de la obra y no tiene nada que ver. Un CLIP es un sonido; su identificador
> (S-nn) es el NOMBRE del clip en la Session View, no un código de libro.
>
> La escena 01 de la obra está en `revisada` (texto cerrado). Sus cinco latidos son de BOMBO
> (decisión del autor 2026-10-13). Duda abierta que NO resuelves tú: si el bombo sale de los
> stems KICK (`KICK 8 640 / KICK IN e912 / KICK PAR / KICK ROOM - Comp A combinado_11.wav`,
> en `recursos/musicas/Avivas el Fuego - files/`) o se fabrica. Si los stems sirven, úsalos; si
> no dan un corazón «dentro de un cuerpo», dilo y para antes de gastar trabajo.
>
> Lo que hay que crear (un clip por pista, Launch Mode: Repeat, nombre del clip = código):
>
> 1. `S-01` en `latido-suyo`: corazón normal dentro de un cuerpo, con envío al Return `Dentro`.
>    Es el que abre la obra y el que suena en la escena 11: no lo dupliques.
> 2. `S-02` en `latido-niño`: más rápido y ligero que S-01, con envío a `Dentro`.
> 3. `S-03` en `latido-joven`: tipo techno, con marcha. No es un cuerpo: es una máquina. Envío
>    a `Dentro` a cero (suena en la sala).
> 4. `S-04` en `latido-parada`: pitido continuo de monitor hospitalario, NO un latido. Envío a
>    cero. Se parece a lo que pide el libreto («un pitido como cuando hay una parada cardíaca»),
>    no a una alarma bonita.
> 5. `S-05` en `latido-chica`: corazón con `Repitch`, con envío a `Dentro`. El operador acelera
>    en vivo mientras ella se enamora. Verifica cómo se comporta `Repeat` combinado con `Repitch`.
>
> Reglas de construcción:
>
> - Cada clip entra en bucle de verdad: largo de un número entero de tiempos, cola terminada
>   antes del siguiente golpe (nada de flam). Aburrido a propósito: a los cinco minutos el
>   público tiene que haber dejado de oírlo.
> - Cada clip con su forma de pararse desde el panel (un botón de parada por clip, nunca global:
>   el pitido tiene que seguir sonando mientras vuelve S-01).
> - Cómo se distinguen las cinco variantes (tempo/timbre) queda a tu oído con la escena delante;
>   la rampa de S-05 es del operador, no tuya.
>
> Lo que quiero de vuelta: los cinco clips con pista, Launch Mode y material usado (stem o
> fabricado), qué no se pudo hacer y por qué, y si el bombo de los stems valió o hay que
> fabricarlo.
> ```

### M[01-02] — «todo menos las voces» — preparado

> Copia y pega tal cual:
>
> ```
> Voy a construir una variación musical en este Set de Ableton Live 12. Contexto antes de nada.
>
> En nuestra documentación, FILA es lo que el manual llama "Scene". ESCENA es una escena de la
> obra. `M[01-02]` es un SONIDO (tt = pista 01 del disco, «Avivas el fuego»; 02 = primera
> variación construida, 01 reservado al original). No es un clip: es una cadena de clips, uno
> por pista, lanzados juntos. El nombre de cada clip lleva el código.
>
> La escena 01 está en `revisada`. La variación es «todo menos las voces» (decisión del autor
> 2026-10-13): la música tal cual, sin voces. Entra casi con la escena, de fondo y suave, con
> el latido debajo, y queda durante el monólogo.
>
> Material: `recursos/musicas/Avivas el Fuego - files/`, TODO menos las voces. Excluye las 28
> tomas de voz (`ALEX*` ×12, `TANIA*` ×12, `IAGO*` ×4). Entran 47 stems, repartidos así:
> `mus-guitar`: GUIT 440/441/8 440/LINE/ROOM L/ROOM R + ACU V44; `mus-bajo`: BASS DI + BASS
> PEDALES; `mus-percusion`: KICK ×4, CAJA, DARBOUKA, TOM 1/2, SHAKER ×4, RIDE, SNR ×2, HH;
> `mus-palos`: Palmas ×2; `mus-aire`: ROOM L/R 040, ROOM 58, GOLIAT, OH L/R, Audio 164.
>
> Reglas:
>
> - Un clip por pista, lanzamiento conjunto, Launch Mode Trigger, y una forma de pararlo todo
>   desde el panel. La variación dura lo que se construya; la escena dura menos que los stems.
> - Nada que no le toca: las 28 voces no se abren. La mezcla (nivel contra el latido, hueco en
>   el medio para que el latido viva debajo) NO se cierra: se deja pendiente con la escena
>   delante y una oreja al otro lado.
> - El grupo `musica` lleva su compresor de red de seguridad; el ducking lo hace el operador con
>   los dedos (faders `latido` y `musica` en el panel).
>
> Lo que quiero de vuelta: los clips creados por pista, duración de la variación, qué stems
> quedaron fuera y por qué, y el nivel provisional contra S-01.
> ```

## TODO(preguntar) de esta escena

- **¿El bombo sale de los stems o se fabrica?** Hay cuatro micros de bombo (`KICK 8 640 / IN
  e912 / PAR / ROOM`); si no dan un corazón dentro de un cuerpo, se fabrica. Lo decide el oído
  con el sonido delante. Los números ya están gastados; esto es receta, no puerta.
- **¿Cómo se distinguen las cinco variantes?** Tempo y timbre los pone quien construye con la
  escena delante. La rampa de S-05 es del operador (Repitch), no de la construcción.
- **¿La membrana se levanta en S-03 y S-04?** Propuesta: envío a cero (suenan en sala). Un knob.
- **El nivel del latido contra M[01-02].** «Debajo» es palabra de la ficción; en la PA el latido
  tiene que ir por encima de los graves o no se oye. Decisión de mezcla con la escena delante.
- **Anuladas por la decisión del autor:** «solo las guitarras», comp `_7`/`_8`, qué guitarra es
  la «limpia», voz seca / «la voz sola» (la voz es en vivo).
