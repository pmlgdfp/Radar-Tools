# Radar Tools

Todas as ferramentas num só plugin.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/Radar-Tools-Manual-PT.pdf)

![Radar Tools](images/screen-radar.png)

## Instalar e usar, em resumo

1. Descarrega [`Radar-Tools-Setup.exe`](download/Radar-Tools-Setup.exe?raw=true), fecha o EuroScope e abre o instalador. Escolhe a pasta **Plugins** do pacote da tua vACC.
2. Abre o EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Radar-Tools.dll**. Na mesma janela, passa os teus ecrãs para a lista **Allowed to draw on types**.
3. Fecha e volta a abrir o EuroScope uma vez. As janelas abrem-se em **Shortcut...**, na barra de cima.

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

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Radar-Tools-Setup.exe`](download/Radar-Tools-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`Radar-Tools.zip`](download/Radar-Tools.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Radar-Tools.dll`](download/Radar-Tools.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **Radar-Tools-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **Radar-Tools.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Radar-Tools.dll**.
3. Clica em **Radar Tools** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **Radar-Tools.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **Radar Tools**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

### Que aeroporto

O plugin trabalha com o aeroporto do teu indicativo: com `LPPT_TWR` é Lisboa, com `EGLL_GND` é Heathrow. Se o indicativo não disser (num centro, por exemplo), usa o aeroporto da pista ativa no EuroScope.

Para escolher à mão escreve `.LFRAIRPORT` e o código ICAO, por exemplo `.LFRAIRPORT EGLL`. `.LFRAIRPORT` sozinho volta ao automático.

## No radar

### O radar com o Radar Tools

![O radar com o Radar Tools](images/screen-radar-numbered.png)

## Passo a passo

### Primeira vez

1. Abre o EuroScope. No separador **INFO** da Message Window aparece **Loaded**.
2. Fecha e volta a abrir: as etiquetas passam a ter a letra do radar.
3. Carrega em **Shortcut...**, na barra de cima, para abrir as janelas que queres.

### Trabalhar

1. Clica num avião: abre a Extended Label e passas a poder escrever-lhe.
2. A roda do rato faz zoom. Em cima de uma lista, anda na lista.
3. <kbd>F11</kbd> põe o radar em ecrã inteiro e volta a tirar.

> [!NOTE]
> Cada ferramenta tem o seu manual, no projeto dela.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRDEP` | Departure List. |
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
| `.LFRSEQ` | Fitas da pista. |
| `.LFRARR` | DEP / ARR List. |
| `.LFRTIMER` | Temporizador. |
| `.LFRTRF 315` | Aviões fora do alcance, até FL315. |
| `.LFRSTCA` | Aviso de conflito dos VFR. |
| `.LFRAIRPORT XXXX` | Escolhe o aeroporto. |
| `.LFRTIDY` | Arruma as janelas do radar de solo. |
| `.LFRHELP` | Mostra os comandos todos. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Radar-Tools/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Radar-Tools
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
