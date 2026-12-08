# sixmoon 2

**[English](#english)** · **[Português (Brasil)](#português-brasil)** · **[Español](#español)**

---

## English

**sixmoon 2** is **srmoon**'s compatibility layer that runs Xbox Series games on PC, from your own dump. It is the new generation of [sixmoon](https://github.com/srmooon/sixmoon): a new engine underneath, with everything from sixmoon on top.

- **Download:** `sixmoon-setup.exe` from this repository's [Releases](https://github.com/srmooon/sixmoon2/releases/latest). It is only the installer: it fetches the newest sixmoon 2 from the project's own releases at https://git.gtahub.st/Srmoon/sixmoon/releases and installs it.
- **Code:** https://git.gtahub.st/Srmoon/sixmoon
- **Discord:** [discord.gg/bxB7v6ghkU](https://discord.gg/bxB7v6ghkU): report bugs, ask for help, follow the news and talk to srmoon directly.

### Numbers

Same save, RTX 5090 + Ryzen 9 9950X3D, NVIDIA only:

| | sixmoon 1.3 | sixmoon 2.0 |
|---|---|---|
| 1440p, DLSS Quality, no frame generation | 34 fps | **55 fps** |
| 4K output, DLSS Quality, no frame generation, ray tracing on | | **37.8 fps** |
| game RAM | 27 GB | **~10 GB** |
| video memory (4K) | | **~10 GB** |

### What it has

- **Much faster and much less memory** than sixmoon 1.x.
- **The game's own ray tracing:** shadows, reflections, light and water.
- **Shaders are prepared before the game opens**, in a progress window, so the game never stops to make them. The first start of each version takes a while (33 min from scratch on the test PC); later ones, seconds.
- **In the game:** F1 menu (every setting, live), F3 performance panel, F4 cheats, achievements (the notification shows the achievement's name and picture), F8 to mark a bug with a picture.
- **DLSS and frame generation** (NVIDIA), up to 6x on an RTX 50.
- **Your saves:** on its first start, sixmoon 2 copies sixmoon 1.x's saves; 1.x keeps its own untouched. Both can be installed side by side.

### How to install

1. Download `sixmoon-setup.exe` from [Releases](https://github.com/srmooon/sixmoon2/releases/latest) and open it.
2. It downloads the newest sixmoon 2 and installs it, with a "sixmoon 2" shortcut in the Start menu (and on the desktop if you want).
3. Open sixmoon 2, pick your copy of the game on **Home** and press **PLAY**.

### The launcher, page by page

#### Home
Play, the Discord, installing sixmoon 2 on this PC and picking your copy of the game (the folder of your own dump).

![Home](shots/en/home.png)

#### Settings
The modes at the top set everything at once: **Quality** (best picture), **Balanced** (picked for your PC), **Performance** (most fps), **Max performance** (lowest ray-traced shadows for even more fps), **Portwatch test** (the settings the Portwatch site asks for) and **Custom** (you pick every setting). Below, each setting explained: DLSS, frame generation, MFG Unlocker for RTX 40, frame rate cap, console profile, picture size, DLSS model, the LIGHT options (ray tracing) and SYSTEM. **Apply recommended** sets what fits your PC. It is the same as the F1 menu.

![Settings](shots/en/settings.png)

#### Controls
Mouse and keyboard or pad, the key layout, keyboard driving, mouse sensitivity, and the **DualSense** options: adaptive triggers, trigger strength, light bar and HD haptics.

![Controls](shots/en/controls.png)

#### Saves
Back up the save with one click, open the save and backups folders, back up before every start (keeps the last 10) and go back to any kept backup.

![Saves](shots/en/saves.png)

#### Requirements
What your PC needs, what this PC has, and the downloads the game uses: NVIDIA DLSS (from NVIDIA) and Microsoft's newer Direct3D 12 (Agility SDK, from nuget.org). MFG Unlocker is built in.

![Requirements](shots/en/require.png)

#### Before you play
When something is missing, the launcher says what and where to sort it out before the game opens.

![Before you play](shots/en/checks.png)

#### Tools
Open the logs, **send the log to srmoon** (it goes to the Discord's staff channel), report a bug, the language of the launcher and the F1 menu (Português, English, Español), shortcuts, and shortcuts that play straight away.

![Tools](shots/en/tools.png)

#### Mods
Load .dll and .asi mods from the mods folder, turn each one on or off. With a mod on, achievements are off.

![Mods](shots/en/mods.png)

#### Achievements
The list of achievements, which ones you earned and when. They are kept on this PC and in a copy in Documents, so uninstalling does not lose them. Cheats and mods turn them off for that save.

#### Cheats
Every cheat is on F4 while playing; here you pick which are already on when the game starts (player, vehicle, weapons, world). The lists come with sixmoon: nothing to download.

![Cheats](shots/en/cheats.png)

#### About
The version, the Discord, the project's page, the releases and Send log. Open source (GPL-3.0): nothing of the game comes with sixmoon, you use your own copy.

![About](shots/en/about.png)

### Requirements

- An NVIDIA GeForce RTX graphics card. AMD and Intel cards are not supported.
- Windows 10/11, 64-bit.
- 16 GB of RAM at least, 32 GB recommended.
- Your own dump of the game (not included).

**Process name:** `sixmoon.exe`

---

## Português (Brasil)

O **sixmoon 2** é a camada de compatibilidade do **srmoon** que roda jogos de Xbox Series no PC, a partir do seu próprio dump. É a nova geração do [sixmoon](https://github.com/srmooon/sixmoon): um motor novo por baixo, com tudo do sixmoon por cima.

- **Download:** o `sixmoon-setup.exe` nas [versões (Releases)](https://github.com/srmooon/sixmoon2/releases/latest) deste repositório. Ele é só o instalador: baixa o sixmoon 2 mais novo das versões do próprio projeto em https://git.gtahub.st/Srmoon/sixmoon/releases e instala.
- **Código:** https://git.gtahub.st/Srmoon/sixmoon
- **Discord:** [discord.gg/bxB7v6ghkU](https://discord.gg/bxB7v6ghkU): mande bugs, peça ajuda, acompanhe as novidades e fale direto com o srmoon.

### Números

Mesmo save, RTX 5090 + Ryzen 9 9950X3D, só NVIDIA:

| | sixmoon 1.3 | sixmoon 2.0 |
|---|---|---|
| 1440p, DLSS Qualidade, sem geração de quadros | 34 fps | **55 fps** |
| Saída 4K, DLSS Qualidade, sem geração de quadros, ray tracing ligado | | **37,8 fps** |
| RAM do jogo | 27 GB | **~10 GB** |
| Memória de vídeo (4K) | | **~10 GB** |

### O que ele tem

- **Muito mais rápido e com muito menos memória** que o sixmoon 1.x.
- **O ray tracing do próprio jogo:** sombras, reflexos, luz e água.
- **Os shaders são preparados antes de o jogo abrir**, numa janela de progresso, então o jogo nunca para pra fazê-los. A primeira abertura de cada versão demora (33 min do zero no PC de teste); as outras, segundos.
- **No jogo:** menu F1 (todas as configurações, ao vivo), painel F3 de desempenho, cheats no F4, conquistas (o aviso mostra o nome e a foto da conquista), F8 pra marcar um bug com foto.
- **DLSS e geração de quadros** (NVIDIA), até 6x numa RTX 50.
- **Seus saves:** na primeira abertura, o sixmoon 2 copia os saves do sixmoon 1.x; o 1.x fica com os dele intactos. Dá pra ter os dois instalados lado a lado.

### Como instalar

1. Baixe o `sixmoon-setup.exe` nas [versões](https://github.com/srmooon/sixmoon2/releases/latest) e abra.
2. Ele baixa o sixmoon 2 mais novo e instala, com o atalho "sixmoon 2" no menu Iniciar (e na área de trabalho, se você quiser).
3. Abra o sixmoon 2, escolha a sua cópia do jogo em **Início** e aperte **JOGAR**.

### O launcher, página por página

#### Início
Jogar, o Discord, instalar o sixmoon 2 neste PC e escolher a sua cópia do jogo (a pasta do seu dump).

![Início](shots/pt/home.png)

#### Configurações
Os modos no topo ajustam tudo de uma vez: **Qualidade** (melhor imagem), **Equilibrado** (escolhido pro seu PC), **Desempenho** (mais fps), **Desempenho máximo** (sombras de ray tracing no mínimo, pra ainda mais fps), **Teste do Portwatch** (as configurações que o site Portwatch pede) e **Personalizado** (você escolhe cada uma). Embaixo, cada configuração explicada: DLSS, geração de quadros, MFG Unlocker pra RTX 40, limite de fps, perfil do console, tamanho da imagem, modelo do DLSS, as opções de LUZ (ray tracing) e SISTEMA. **Aplicar recomendado** põe o que combina com o seu PC. É o mesmo que o menu F1.

![Configurações](shots/pt/settings.png)

#### Controles
Mouse e teclado ou controle, o layout das teclas, dirigir no teclado, sensibilidade do mouse e as opções do **DualSense**: gatilhos adaptáveis, força dos gatilhos, luz e vibração HD.

![Controles](shots/pt/controls.png)

#### Saves
Copie o save com um clique, abra as pastas do save e das cópias, faça cópia antes de cada abertura (guarda as 10 últimas) e volte pra qualquer cópia guardada.

![Saves](shots/pt/saves.png)

#### Requisitos
O que o seu PC precisa, o que este PC tem e os downloads que o jogo usa: NVIDIA DLSS (da NVIDIA) e o Direct3D 12 mais novo da Microsoft (Agility SDK, do nuget.org). O MFG Unlocker já vem embutido.

![Requisitos](shots/pt/require.png)

#### Antes de jogar
Quando falta alguma coisa, o launcher diz o quê e onde resolver antes de o jogo abrir.

![Antes de jogar](shots/pt/checks.png)

#### Ferramentas
Abrir os logs, **enviar o log para o srmoon** (vai pro canal da equipe no Discord), reportar um bug, o idioma do launcher e do menu F1 (Português, English, Español), atalhos e atalhos que já abrem o jogo direto.

![Ferramentas](shots/pt/tools.png)

#### Mods
Carrega mods .dll e .asi da pasta de mods; ligue ou desligue cada um. Com um mod ligado, as conquistas ficam desligadas.

![Mods](shots/pt/mods.png)

#### Conquistas
A lista de conquistas, quais você ganhou e quando. Elas ficam neste PC e numa cópia em Documentos, então desinstalar não apaga. Cheats e mods desligam as conquistas daquele save.

#### Cheats
Todos os cheats ficam no F4 durante o jogo; aqui você escolhe quais já começam ligados quando o jogo abre (jogador, veículo, armas, mundo). As listas vêm com o sixmoon: nada pra baixar.

![Cheats](shots/pt/cheats.png)

#### Sobre
A versão, o Discord, a página do projeto, as versões e o Enviar log. Código aberto (GPL-3.0): nada do jogo vem com o sixmoon, você usa a sua cópia.

![Sobre](shots/pt/about.png)

### Requisitos

- Uma placa de vídeo NVIDIA GeForce RTX. Placas AMD e Intel não são suportadas.
- Windows 10/11, 64 bits.
- 16 GB de RAM no mínimo, 32 GB recomendado.
- O seu próprio dump do jogo (não vem junto).

**Nome do processo:** `sixmoon.exe`

---

## Español

**sixmoon 2** es la capa de compatibilidad de **srmoon** que ejecuta juegos de Xbox Series en PC, desde tu propio dump. Es la nueva generación de [sixmoon](https://github.com/srmooon/sixmoon): un motor nuevo por debajo, con todo lo de sixmoon por encima.

- **Descarga:** `sixmoon-setup.exe` en las [versiones (Releases)](https://github.com/srmooon/sixmoon2/releases/latest) de este repositorio. Es solo el instalador: descarga el sixmoon 2 más nuevo de las versiones del propio proyecto en https://git.gtahub.st/Srmoon/sixmoon/releases y lo instala.
- **Código:** https://git.gtahub.st/Srmoon/sixmoon
- **Discord:** [discord.gg/bxB7v6ghkU](https://discord.gg/bxB7v6ghkU): reporta errores, pide ayuda, sigue las novedades y habla directo con srmoon.

### Números

Misma partida, RTX 5090 + Ryzen 9 9950X3D, solo NVIDIA:

| | sixmoon 1.3 | sixmoon 2.0 |
|---|---|---|
| 1440p, DLSS Calidad, sin generación de fotogramas | 34 fps | **55 fps** |
| Salida 4K, DLSS Calidad, sin generación de fotogramas, ray tracing activado | | **37,8 fps** |
| RAM del juego | 27 GB | **~10 GB** |
| Memoria de vídeo (4K) | | **~10 GB** |

### Qué tiene

- **Mucho más rápido y con mucha menos memoria** que sixmoon 1.x.
- **El ray tracing del propio juego:** sombras, reflejos, luz y agua.
- **Los shaders se preparan antes de abrir el juego**, en una ventana de progreso, así el juego nunca se detiene a crearlos. La primera vez de cada versión tarda (33 min desde cero en el PC de prueba); las siguientes, segundos.
- **En el juego:** menú F1 (todos los ajustes, en vivo), panel F3 de rendimiento, trucos en F4, logros (el aviso muestra el nombre y la imagen del logro), F8 para marcar un error con una imagen.
- **DLSS y generación de fotogramas** (NVIDIA), hasta 6x en una RTX 50.
- **Tus partidas:** la primera vez, sixmoon 2 copia las partidas de sixmoon 1.x; 1.x conserva las suyas intactas. Se pueden tener los dos instalados a la vez.

### Cómo instalar

1. Descarga `sixmoon-setup.exe` de las [versiones](https://github.com/srmooon/sixmoon2/releases/latest) y ábrelo.
2. Descarga el sixmoon 2 más nuevo y lo instala, con el acceso directo "sixmoon 2" en el menú Inicio (y en el escritorio si quieres).
3. Abre sixmoon 2, elige tu copia del juego en **Inicio** y pulsa **JUGAR**.

### El launcher, página por página

#### Inicio
Jugar, el Discord, instalar sixmoon 2 en este PC y elegir tu copia del juego (la carpeta de tu dump).

![Inicio](shots/es/home.png)

#### Ajustes
Los modos de arriba lo ajustan todo de una vez: **Calidad** (la mejor imagen), **Equilibrado** (elegido para tu PC), **Rendimiento** (más fps), **Rendimiento máximo** (sombras de ray tracing al mínimo, para aún más fps), **Prueba de Portwatch** (los ajustes que pide el sitio Portwatch) y **Personalizado** (eliges cada ajuste). Abajo, cada ajuste explicado: DLSS, generación de fotogramas, MFG Unlocker para RTX 40, límite de fps, perfil de consola, tamaño de la imagen, modelo del DLSS, las opciones de LUZ (ray tracing) y SISTEMA. **Aplicar recomendado** pone lo que va con tu PC. Es lo mismo que el menú F1.

![Ajustes](shots/es/settings.png)

#### Controles
Ratón y teclado o mando, la distribución de teclas, conducir con el teclado, sensibilidad del ratón y las opciones del **DualSense**: gatillos adaptativos, fuerza de los gatillos, luz y vibración HD.

![Controles](shots/es/controls.png)

#### Partidas
Copia la partida con un clic, abre las carpetas de la partida y de las copias, haz una copia antes de cada inicio (guarda las 10 últimas) y vuelve a cualquier copia guardada.

![Partidas](shots/es/saves.png)

#### Requisitos
Lo que tu PC necesita, lo que tiene este PC y las descargas que usa el juego: NVIDIA DLSS (de NVIDIA) y el Direct3D 12 más nuevo de Microsoft (Agility SDK, de nuget.org). MFG Unlocker ya viene incluido.

![Requisitos](shots/es/require.png)

#### Antes de jugar
Cuando falta algo, el launcher dice qué y dónde resolverlo antes de abrir el juego.

![Antes de jugar](shots/es/checks.png)

#### Herramientas
Abrir los logs, **enviar el log a srmoon** (va al canal del equipo en Discord), reportar un error, el idioma del launcher y del menú F1 (Português, English, Español), accesos directos y accesos que abren el juego directamente.

![Herramientas](shots/es/tools.png)

#### Mods
Carga mods .dll y .asi de la carpeta de mods; activa o desactiva cada uno. Con un mod activado, los logros quedan desactivados.

![Mods](shots/es/mods.png)

#### Logros
La lista de logros, cuáles ganaste y cuándo. Se guardan en este PC y en una copia en Documentos, así que desinstalar no los borra. Los trucos y los mods desactivan los logros de esa partida.

#### Trucos
Todos los trucos están en F4 mientras juegas; aquí eliges cuáles ya empiezan activados al abrir el juego (jugador, vehículo, armas, mundo). Las listas vienen con sixmoon: nada que descargar.

![Trucos](shots/es/cheats.png)

#### Acerca de
La versión, el Discord, la página del proyecto, las versiones y Enviar log. Código abierto (GPL-3.0): nada del juego viene con sixmoon, usas tu propia copia.

![Acerca de](shots/es/about.png)

### Requisitos

- Una tarjeta gráfica NVIDIA GeForce RTX. Las tarjetas AMD e Intel no son compatibles.
- Windows 10/11, 64 bits.
- 16 GB de RAM como mínimo, 32 GB recomendado.
- Tu propio dump del juego (no incluido).

**Nombre del proceso:** `sixmoon.exe`
