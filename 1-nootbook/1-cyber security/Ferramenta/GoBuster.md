2025-01-04 21:40

Status: #concluido 

Tags: [[subdomain-enumeration-hacking]] | [[Ferramenta]] | [[cyber-security]]

---- 
# conceitos Gerais 

 ferramenta escrita em Go
Seu objetivo principal é enumerar e descobrir caminhos ocultos em servidores da web,

##  O que é GoBuster
 uma ferramental de  [[Subdomain Enumeration Hacking]] que utiliza a técnica de força bruta, escrita em Go e conhecida por sua velocidade e eficiência na varredura de subdomínios   Sua abordagem simultânea e multithread  permite que ele percorra caminhos rapidamente e descubra conteúdo oculto. ferramenta depende de listas de palavras para forçar diretórios e arquivos. Os usuários podem personalizar essas listas de palavras voce pode utilizar o [[Seclists]] 
## Como instalar GoBuster?
 a ferramenta possui uma dependência em go Lang que e necessário fazer a instalação 
 
 `sudo apt-get install golang`

![[Captura de tela 2025-01-08 144221.png]]
 com as dependências instaladas podemos utilizar o próprio go Lang para fazer a instalação do GoBuster
 
 `go install github.com/OJ/gobuster/v3@latest`


## como utilizar GoBuster
 
  para utilizar o  GoBuster todos os comandos  deve iniciar com `gobuster`  

para ver a lista de comandos `gobuster help` 
  ![[Captura de tela 2025-01-08 161335.png]]
 
   
### Modos do GoBuster 

 a GoBuster possui 5 modos 
1. dir — Modo de enumeração de diretório.
2. dns — Modo de enumeração de subdomínio.
3. fuzz — Modo de difusão.
4. s3 — Modo de enumeração S3.
5. vhost — Modo de enumeração de vhost.
### Compreendendo Gobuster 

Após entrar no modo específico conforme a necessidade, você tem que especificar as opções. A ferramenta Gobuster tem uma longa lista de opções; para explorá-las,

Sinalizadores:
-d, --domain string O domínio de destino
-h, --help ajuda para dns
-r, --resolver string Usar servidor DNS personalizado (formato server.com ou server.com:port)
-c, --show-cname Mostrar registros CNAME (não pode ser usado com a opção '-i')
-i, --show-ips Mostrar endereços IP
--timeout duration Tempo limite do resolvedor DNS (padrão 1s)
--wildcard Forçar operação contínua quando curinga for encontrado

Sinalizadores globais:
--delay duration Tempo que cada thread espera entre solicitações (por exemplo, 1500ms)
--no-color Desativar saída colorida
--no-error Não exibir erros
-z, --no-progress Não exibir progresso
-o, --output string Arquivo de saída para gravar resultados (padrão para stdout)
-p, --pattern string Arquivo contendo padrões de substituição
-q, --quiet Não imprimir o banner e outros ruídos
-t, --threads int Número de threads simultâneas (padrão 10)
-v, --verbose Saída detalhada (erros)
-w, --wordlist string Caminho para a lista de palavras

----- 
# Referencias 

- https://blog.solyd.com.br/gobuster-o-que-e-como-instalar-e-de-que-modo-usar/

- https://github.com/OJ/gobuster

- https://medium.com/bugbountywriteup/exploring-web-directories-with-gobuster-a-comprehensive-guide-8b6efe6e13f4