# Radar Tools

Todas as ferramentas num só plugin.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Radar-Tools/releases/latest) · [Manual em PDF](manual/Radar-Tools-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Radar-Tools/total?label=downloads)

![Radar Tools](images/screen-radar.png)

## Instalar e usar, em resumo

1. Descarrega [`Radar-Tools-Quick.exe`](https://github.com/pmlgdfp/Radar-Tools/releases/latest/download/Radar-Tools-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. Fecha e volta a abrir o EuroScope uma vez. As janelas abrem-se em **Shortcut...**, na barra de cima.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Para o package de uma vACC

Tudo num só ficheiro, sem instalador: [**Radar-Tools-codigo.zip**](https://github.com/pmlgdfp/Radar-Tools/raw/main/download/Radar-Tools-codigo.zip). Traz a `Radar-Tools.dll`, que é a única coisa que é preciso pôr no package, o código dela e um LEIA-ME. O código também se vê aqui, em [`src`](src).

## Introdução

### O que é

O **Radar Tools** é o plugin do LPPC Tools sozinho: todas as listas, janelas e avisos num só ficheiro, para qualquer aeroporto e qualquer vACC. Quem controla em Faro usa antes o projeto **LPPC-Tools**, que traz o mesmo plugin com os mapas, a letra e os perfis.

### Para que serve

- Ter tudo com um só ficheiro para instalar.
- Abrir só as janelas de que precisas.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Radar-Tools/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Radar-Tools-Quick.exe`](https://github.com/pmlgdfp/Radar-Tools/releases/latest/download/Radar-Tools-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Radar-Tools-Setup.exe`](https://github.com/pmlgdfp/Radar-Tools/releases/latest/download/Radar-Tools-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Radar-Tools.zip`](https://github.com/pmlgdfp/Radar-Tools/releases/latest/download/Radar-Tools.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Radar-Tools.dll`](https://github.com/pmlgdfp/Radar-Tools/releases/latest/download/Radar-Tools.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Radar-Tools-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Radar Tools** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Radar-Tools-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Radar-Tools-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Radar-Tools.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Linhas das definições

Só à mão. O rápido e o instalador já as juntam.

Assim não ficas com janelas repetidas do TopSky e do Ground Radar, o aviso de conflito tem som e o botão direito abre o Radar Menu.

| Ficheiro | Onde | O que escrever |
|---|---|---|
| `TopSkySettingsLocal.txt` (pasta do TopSky) | No princípio | `Shortcut_RadarMenu_Combo=0x00` `Shortcut_RadarMenu=0x87` `Window_Clock=0` `Window_MsgIn=0` `Window_NOTAM=0` `List_Lost_Auto=0` `STCA_AlertSound=1` `STCA_Uncontrolled=1` `STCA_UseCFL=0` `STCA_LinPred_PredictionTime=80` |
| `GRpluginSettingsLocal.txt` (pasta do Ground Radar) | No princípio | `Window_METAR=0` |
| `GRpluginSettingsLocal.txt` (pasta do Ground Radar) | No fim, para cada aeroporto | `[LPFR]` `List_Arrival=0` |

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Radar-Tools.dll**.
3. Clica em **Radar Tools** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Radar-Tools-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Radar-Tools-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Radar Tools**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

### Que aeroporto

O plugin trabalha com o aeroporto do teu indicativo: com `LPPT_TWR` é Lisboa, com `EGLL_GND` é Heathrow. Se o indicativo não disser (num centro, por exemplo), usa o aeroporto da pista ativa no EuroScope.

Para escolher à mão escreve `.LFRAIRPORT` e o código ICAO, por exemplo `.LFRAIRPORT EGLL`. `.LFRAIRPORT` sozinho volta ao automático.

## No radar

### O radar com o Radar Tools

![O radar com o Radar Tools](images/screen-radar-numbered.png)

## Tudo o que traz

O plugin traz estas ferramentas todas. Cada uma também tem um projeto só dela, com manual e instalador.

### Listas

| Ferramenta | O que faz | Descargas |
|---|---|---|
| [Departure List](https://github.com/pmlgdfp/Departure-List) | A lista de partidas do teu aeroporto | ![Departure-List](https://img.shields.io/github/downloads/pmlgdfp/Departure-List/total?label=) |
| [ETWR List](https://github.com/pmlgdfp/ETWR-List) | Voos que vão entrar no teu setor | ![ETWR-List](https://img.shields.io/github/downloads/pmlgdfp/ETWR-List/total?label=) |
| [Sector List](https://github.com/pmlgdfp/Sector-List) | Todos os voos do teu setor numa lista | ![Sector-List](https://img.shields.io/github/downloads/pmlgdfp/Sector-List/total?label=) |
| [Traffic Management List](https://github.com/pmlgdfp/Traffic-Management-List) | Sequência das chegadas, com hora e espera | ![Traffic-Management-List](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Management-List/total?label=) |
| [Uncontrolled List](https://github.com/pmlgdfp/Uncontrolled-List) | Voos que não são de ninguém | ![Uncontrolled-List](https://img.shields.io/github/downloads/pmlgdfp/Uncontrolled-List/total?label=) |
| [Lost List](https://github.com/pmlgdfp/Lost-List) | Voos que perderam o sinal de radar | ![Lost-List](https://img.shields.io/github/downloads/pmlgdfp/Lost-List/total?label=) |

### Aviões e etiquetas

| Ferramenta | O que faz | Descargas |
|---|---|---|
| [Radar Labels](https://github.com/pmlgdfp/Radar-Labels) | As etiquetas dos aviões com uma letra fácil de ler | ![Radar-Labels](https://img.shields.io/github/downloads/pmlgdfp/Radar-Labels/total?label=) |
| [Extended Label](https://github.com/pmlgdfp/Extended-Label) | Tudo sobre um voo numa caixa preta | ![Extended-Label](https://img.shields.io/github/downloads/pmlgdfp/Extended-Label/total?label=) |
| [CPDLC Labels](https://github.com/pmlgdfp/CPDLC-Labels) | Ver no indicativo quem está ligado por CPDLC | ![CPDLC-Labels](https://img.shields.io/github/downloads/pmlgdfp/CPDLC-Labels/total?label=) |
| Always Callsign | O indicativo sempre à vista na etiqueta |  |
| [Traffic Beyond Range](https://github.com/pmlgdfp/Traffic-Beyond-Range) | Ver aviões para lá do alcance do EuroScope | ![Traffic-Beyond-Range](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Beyond-Range/total?label=) |
| [Conflict Alert](https://github.com/pmlgdfp/Conflict-Alert) | Aviso de conflito entre dois aviões | ![Conflict-Alert](https://img.shields.io/github/downloads/pmlgdfp/Conflict-Alert/total?label=) |

### Mapas, rotas, cores e letra

| Ferramenta | O que faz | Descargas |
|---|---|---|
| [Second Radar](https://github.com/pmlgdfp/Second-Radar) | Um segundo mapa dentro do radar | ![Second-Radar](https://img.shields.io/github/downloads/pmlgdfp/Second-Radar/total?label=) |
| [Routes and Vectors](https://github.com/pmlgdfp/Routes-and-Vectors) | Rota com horas, vetores e diretos no mapa | ![Routes-and-Vectors](https://img.shields.io/github/downloads/pmlgdfp/Routes-and-Vectors/total?label=) |
| VFR Routes | A rota dos voos VFR, com horas |  |

### Janelas, barra, rato e teclado

| Ferramenta | O que faz | Descargas |
|---|---|---|
| [Message Window](https://github.com/pmlgdfp/Message-Window) | As mensagens todas numa janela com separadores | ![Message-Window](https://img.shields.io/github/downloads/pmlgdfp/Message-Window/total?label=) |
| METAR Bar | METAR, TAF e letra do ATIS na barra de cima |  |
| NOTAM Window | Os NOTAM dos aeroportos dentro do radar |  |
| [Airport ATIS](https://github.com/pmlgdfp/Airport-ATIS) | O ATIS de qualquer aeroporto, feito e atualizado sozinho | ![Airport-ATIS](https://img.shields.io/github/downloads/pmlgdfp/Airport-ATIS/total?label=) |
| [Radar Clock](https://github.com/pmlgdfp/Radar-Clock) | O relógio do radar, em UTC | ![Radar-Clock](https://img.shields.io/github/downloads/pmlgdfp/Radar-Clock/total?label=) |
| [Active Positions](https://github.com/pmlgdfp/Active-Positions) | Posições ligadas e as frequências delas | ![Active-Positions](https://img.shields.io/github/downloads/pmlgdfp/Active-Positions/total?label=) |
| [Sensor Status](https://github.com/pmlgdfp/Sensor-Status) | Estado dos radares e dos outros sensores | ![Sensor-Status](https://img.shields.io/github/downloads/pmlgdfp/Sensor-Status/total?label=) |
| [Full Screen](https://github.com/pmlgdfp/Full-Screen) | O EuroScope em ecrã inteiro com a tecla F11 | ![Full-Screen](https://img.shields.io/github/downloads/pmlgdfp/Full-Screen/total?label=) |
| [Radar Mouse](https://github.com/pmlgdfp/Radar-Mouse) | O rato como num sistema de radar | ![Radar-Mouse](https://img.shields.io/github/downloads/pmlgdfp/Radar-Mouse/total?label=) |
| Radar Keys | As teclas F como num teclado de radar |  |

### Torre e solo

| Ferramenta | O que faz | Descargas |
|---|---|---|
| [Runway Sequence](https://github.com/pmlgdfp/Runway-Sequence) | Fitas eletrónicas para a torre: os parados numa lista, os que mexem na outra | ![Runway-Sequence](https://img.shields.io/github/downloads/pmlgdfp/Runway-Sequence/total?label=) |
| [DEP ARR List](https://github.com/pmlgdfp/DEP-ARR-List) | Partidas e chegadas no radar de solo | ![DEP-ARR-List](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-List/total?label=) |
| [DEP ARR Timer](https://github.com/pmlgdfp/DEP-ARR-Timer) | Segundos até cada chegada e desde cada partida | ![DEP-ARR-Timer](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-Timer/total?label=) |

Estas mudam ficheiros da tua vACC, por isso instalam-se à parte: [Aircraft Symbols](https://github.com/pmlgdfp/Aircraft-Symbols), [Ground Traffic Filter](https://github.com/pmlgdfp/Ground-Traffic-Filter), [Altitude Alert](https://github.com/pmlgdfp/Altitude-Alert), [TopSky Fonts](https://github.com/pmlgdfp/TopSky-Fonts), Radar Colours, [Radar Font](https://github.com/pmlgdfp/Radar-Font), Airline Callsigns.

## Passo a passo

### Primeira vez

1. Abre o EuroScope. No separador **INFO** da Message Window aparece **Loaded**.
2. Fecha e volta a abrir: as etiquetas passam a ter a letra do radar.
3. Carrega em **Shortcut...**, na barra de cima, para abrir as janelas que queres.

### Trabalhar

1. Clica num avião: abre a Extended Label e passas a poder escrever-lhe.
2. A roda do rato faz zoom. Em cima de uma lista, anda na lista.
3. <kbd>F11</kbd> põe o radar em ecrã inteiro e volta a tirar. Deixa de aproximar o mapa: para isso usa a roda.

> [!NOTE]
> Cada ferramenta tem o seu manual, no projeto dela.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRDEP` | Departure List. |
| `.LFRGDL` | Global Departure List: partidas de aeródromos sem torre. |
| `.LFRSECT` | Sector List. |
| `.LFRETWR` | ETWR List. |
| `.LFRTML` | Traffic Management List. |
| `.LFRUNC` | Uncontrolled List. |
| `.LFRLOST` | Lost List. |
| `.LFRCLOCK` | Relógio. |
| `.LFREXT` | Extended Label. |
| `.LFRSENSOR` | Sensor Status. |
| `.LFRPOS` | Posições ligadas. |
| `.LFR2ND` | Segundo radar. |
| `.LFRMSG` | Message Window. |
| `.LFRMET` | METAR e TAF. |
| `.LFRNOTAM` | Botão dos NOTAM. |
| `.LFRSEQ` | RWY Sequence: fitas dos aviões a mexer. |
| `.LFRDSEQ` | DEP Sequence: fitas das partidas paradas. |
| `.LFRVL` | Botões V e L nas chegadas e T/O nas partidas da RWY Sequence. |
| `.LFRARR` | DEP / ARR List. |
| `.LFRTIMER` | Temporizador. |
| `.LFRTRF 315` | Aviões fora do alcance, até FL315. |
| `.LFRSTCA` | Aviso de conflito dos VFR. |
| `.LFRAIRPORT XXXX` | Escolhe o aeroporto. |
| `.LFRTIDY` | Arruma as janelas do radar de solo. |
| `.LFRSYNC` | Liga ou desliga a partilha com os outros controladores. |
| `.LFRHELP` | Mostra os comandos todos. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Radar-Tools/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Radar-Tools
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
