2025-02-18 20:50

Status: #Em-desenvolvimento 

Tags: [[Sistemas-Operacionais]] | [[Linux]] 

---- 
# 1-O que e o shell  

 o shell é um software que expõem  serviços e recursos para um usuário ou para outro programa
ele pode ser apresentado de duas formas **Cli**(command line interface ) ou **GUI** (grafico user interface)  no Linux existem diferente tipos de shell
# 2-Alterando o shell

você pode utilizar o comando **chsh**

````
$chsh -s caminho do shell 
````

## 3-1**Principais Tipos de Shell e Diferenças**

| Shell                                 | Caminho         | Características                                          |
| ------------------------------------- | --------------- | -------------------------------------------------------- |
| **Bash** (Bourne Again Shell)         | `/bin/bash`     | O mais usado, suporta scripts avançados e autocompletar. |
| **Sh** (Bourne Shell)                 | `/bin/sh`       | Simples e rápido, base para scripts portáveis.           |
| **Zsh** (Z Shell)                     | `/bin/zsh`      | Avançado, suporte a plugins e melhor autocompletar.      |
| **Fish** (Friendly Interactive Shell) | `/usr/bin/fish` | Fácil de usar, cores, sugestões automáticas.             |
| **Csh** (C Shell)                     | `/bin/csh`      | Inspirado na sintaxe do C, menos comum.                  |
| **Tcsh** (TENEX C Shell)              | `/bin/tcsh`     | Versão melhorada do `csh`, tem histórico mais avançado.  |
| **Dash** (Debian Almquist Shell)      | `/bin/dash`     | Muito rápido e leve, usado no boot do sistema.           |

## 3-2**Comparação entre Bash, Zsh e Fish**

| Recurso             | **Bash**     | **Zsh**          | **Fish**                |
| ------------------- | ------------ | ---------------- | ----------------------- |
| Autocompletar       | ✅ Simples    | ✅ Avançado       | ✅ Automático e colorido |
| Plugins/Temas       | ⚠️ Limitado  | ✅ Oh My Zsh      | ✅ Oh My Fish            |
| Suporte a Scripts   | ✅ Sim        | ✅ Sim            | ⚠️ Sintaxe diferente    |
| Histórico Melhorado | ⚠️ Básico    | ✅ Avançado       | ✅ Sugestões ao digitar  |
| Facilidade de Uso   | ✅ Popular\|✅ | ✅ Personalizável | ✅ Melhor UX             |
# 4-Variáveis de ambiente e de shell


----- 
# Referencias 
 - https://www.youtube.com/watch?v=zskFbzsZu8s