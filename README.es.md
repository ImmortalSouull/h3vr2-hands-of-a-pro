# H3VR2: Hands of a Pro

[English](README.md) | [Русский](README.ru.md) | [Polski](README.pl.md) | [Deutsch](README.de.md) | **Español**

Animaciones tácticas de manos para **Hot Dogs, Horseshoes & Hand Grenades 2** (la versión de Quest, jugada en PC a través de **Venture**).
Tus manos virtuales sujetan cada arma como un profesional: los dedos se cierran sobre el modelo de esa misma arma, el pulgar
va adelantado o descansa sobre el seguro, la mano de apoyo envuelve la mano de disparo, y las recargas y acciones tienen sus propios movimientos.

![Hands of a Pro](docs/images/00_cover.jpg)

**Versión actual: 0.5.2** (pre-release). Descargas: [Releases](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro/releases) · Nexus Mods (el enlace aparecerá abajo cuando se apruebe la página del juego).

> Este mod se hizo con IA (Claude) bajo la dirección del autor y lo probó el autor. No está afiliado
> con los desarrolladores del juego. Aquí no se guardan ni se distribuyen archivos del juego.

## Qué hace

**Agarre profesional para cada arma**
- Nuevas posturas de dedos para cada arma de fuego del juego, cerradas sobre el modelo de esa arma concreta (sin dedos flotando ni hundiéndose).
- Disciplina de gatillo: si el dedo no está en el gatillo, el índice queda estirado sobre el armazón; toca el gatillo y está ahí al instante.
- Pulgar adelantado sobre el armazón (en la 1911: sobre el seguro; en fusiles: junto al selector de tiro).
- Pistola a dos manos: la mano de apoyo envuelve la mano de disparo, pulgares adelante; revólveres: pulgares cruzados abajo.
- C-clamp en guardamanos con raíles (M4, SCAR...): pulgar por encima, palma en el lateral.
- Agarre libre: guardamanos, bombeo de escopeta, correderas y palancas de carga se pueden coger por cualquier lado; los dedos se adaptan a la pieza.
- Apretón por retroceso según el calibre.

**Recargas y acciones**
- Corredera, bombeo, cerrojo y palanca de carga se agarran con fuerza mientras se mueven; el cerrojo del Mosin se tira con toda la palma.
- Acentos en las propias acciones del juego: suelta del cargador, retén de corredera, martillo, press-check.
- Cargador vacío / corredera trabada atrás: un pequeño tirón y luego el pulgar se va hacia la suelta del cargador.
- Cargadores, cartuchos, speedloaders y peines sujetos como un pro (índice a lo largo del cargador de la pistola).

**Cuchillos y trucos**
- Cuchillos: pulgar sobre el lomo, agarre invertido; el karambit gira en tu dedo como un revólver (mantén A+B / X+Y y gira la muñeca).
- Apuntar y lanzar: señala con la mano libre, lanza el cuchillo con la otra y volará hacia donde señalaste
  (solo ayuda a un lanzamiento que ya va en esa dirección, como mucho 25°, con tu propia velocidad de lanzamiento).
- Moneda rodando por los nudillos, tarjetas de acceso entre dos dedos, herramientas con agarre de trabajo.

**Manos vivas**
- Las manos se preparan antes de agarrar, sueltan de golpe al lanzar y con suavidad al dejar algo.
- Una mano tranquila "lista" en reposo, pequeños gestos sutiles de vez en cuando, señales de mano de fuerzas especiales según la posición real de tus dedos en el mando.
- Reacciones solo en los dedos: un respingo cuando te dan, un temblor con poca vida; en cámara lenta las animaciones se ralentizan.
- Ligeros toques hápticos en los acentos (se pueden desactivar).

**Ajustes en el Mod Manager**
Todo se puede desactivar y ajustar con deslizadores en la página del mod en **H3VR2 Mod Manager**, o en `prohands.cfg`
(el juego lo vuelve a leer cada segundo, los cambios se aplican mientras juegas).

![](docs/images/manager_prohands_settings_es.jpg)

| | |
|---|---|
| ![](docs/images/g1_glock_grab.gif) | ![](docs/images/g3_mosin_bolt.gif) |
| ![](docs/images/g4_shotgun_pump.gif) | ![](docs/images/g5_m4.gif) |

Vanilla al lado de Hands of a Pro (renders de PC con el mismo motor):

![Glock](docs/images/01_glock_two_hands.jpg)
![M4](docs/images/04_m4_trigger.jpg)

## Requisitos

- Tu propia copia comprada de H3VR2, versión del juego **20261210B**, instalada en **Venture 0.3.0 (Alpha)** en un PC con Windows.
- **Solo PC / Venture.** No funciona en un Quest autónomo.
- Funciona junto con nuestros otros mods de H3VR2 (Cursed, H3MP2).

## Instalación

**Opción 1 — Mod Manager con Hands of a Pro (lo más fácil).** Descarga `H3VR2-Mod-Manager-prohands-1.1.8.zip`, descomprímelo, ejecuta el `Setup.exe` de dentro y pulsa
**Install** (Instalar): mete el cargador de mods y Hands of a Pro en tu juego (tu archivo original del juego se conserva). Inicia H3VR2 en Venture.

**Opción 2 — solo el mod.** Descarga `prohands.qmod`. Instala [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager)
(el instalador sin mods) y luego abre `prohands.qmod` con él (doble clic o **Add mod**).

Comprobación: el log de Venture (`%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log`) muestra líneas con `[ProHands]`.

## Limitaciones conocidas

- Ligado a la versión del juego 20261210B: tras una actualización del juego hace falta una nueva build (el Mod Manager te avisa).
- La 0.5.1 corrige los dedos que atravesaban el arma en los agarres de la mano de apoyo, y la 0.5.2 las yemas que se hundían en la empuñadura principal; los trucos con cuchillos y monedas se han probado menos que las armas.
- Las posturas propias del juego para las acciones (suelta del cargador, retén de corredera...) siguen siendo las del juego; el mod solo las complementa.

## Reportar bugs

Comentarios / pestaña Bugs en Nexus Mods, o Discord **immortal_souul**. Adjunta el log de Venture e indica qué arma y qué agarre.

## Cómo se hizo este mod (cómo se usó la IA)

El código del mod lo escribió el asistente de IA **Claude** (Anthropic) bajo mi dirección. Yo definí el estilo
(agarres "a nivel John Wick", una postura nueva para cada arma, C-clamp, nada de acciones automáticas), tomé todas las decisiones de diseño
e hice las pruebas con el visor puesto, con grabaciones después de cada sesión. La IA escribió el mod en C++ y las herramientas offline
que leen los propios modelos y posturas de manos del juego para ajustar los dedos a cada arma, y corrigió lo que encontré en las pruebas.
No se incluye arte, modelos, texturas ni audio generados por IA; las capturas son de mis propias partidas y renders de PC
de los modelos del juego.

## Licencia

© 2026 ImmortalSouull. Todos los derechos reservados — este mod **no es de código abierto**. Solo se publica aquí en GitHub y en
su página de Nexus Mods. Puedes jugarlo, mostrarlo en vídeos y directos (indicando el nombre del mod, su autor ImmortalSouull y la
página de donde lo descargaste, con un enlace) y añadirlo a Nexus Collections. Las resubidas, versiones modificadas, traducciones
y la reutilización del código necesitan mi permiso — Discord: **immortal_souul**. Términos completos: [LICENSE](LICENSE);
componentes de terceros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
