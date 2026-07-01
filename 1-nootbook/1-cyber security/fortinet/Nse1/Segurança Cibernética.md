2026-06-26 22:30

Status: #concluido 

Tags: [[infosec]] | [[security]] | [[Nse1]] | [[fortinet]]


---- 
# Segurança da informação(InfoSec)

A Segurança da Informação (InfoSec) é a prática estratégica de **Prevenir, Detectar e Remediar** ameaças. Um dos maiores erros de estratégia é acreditar que ela vive apenas no ecossistema digital. A segurança vai muito além dos bits e bytes: envolve proteger o dado onde quer que ele esteja, integrando defesas digitais e [[Segurança Física]].

## A Tríade CIA

Toda a base da InfoSec é sustentada por três pilares indispensáveis, conhecidos como a **Tríade CIA**:

- **Confidencialidade:** Garante que o dado seja secreto e acessado apenas por pessoas autorizadas. Na prática, envolve o uso de [[Criptografia]] e [[Gerenciamento de Identidade e Acesso (IAM)]].

- **Integridade:** Assegura que a informação seja confiável, precisa e que não seja alterada no meio do caminho. Um exemplo clássico é evitar que alguém intercepte uma requisição para alterar dados antes de salvar no [[Banco de Dados]].

- **Disponibilidade:** Garante que os sistemas e dados estejam acessíveis sempre que o usuário precisar. Isso exige proteção contra [[Ataques DDoS]], redundância de servidores e políticas rígidas de [[Backup]].

##  A Tríade DAD

Se a Tríade CIA é o objetivo da InfoSec, a **Tríade DAD** é o oposto exato — o cenário de pesadelo que os profissionais de segurança tentam evitar. Cada elemento da DAD quebra diretamente um pilar da CIA:

- **Divulgação (Disclosure) $\rightarrow$ Quebra a Confidencialidade:** Ocorre quando dados confidenciais são expostos a pessoas não autorizadas.
    
    - _Exemplo:_ Um vazamento de banco de dados na internet ou uma credencial `.env` exposta publicamente no GitHub.
        
- **Alteração (Alteration) $\rightarrow$ Quebra a Integridade:** Ocorre quando os dados são modificados, corrompidos ou adulterados de forma maliciosa ou acidental.
    
    - _Exemplo:_ Um ataque de [[SQL Injection]] que muda os saldos de contas de usuários ou altera o valor de um boleto antes do pagamento.
        
- **Destruição ou Negação (Destruction/Denial) $\rightarrow$ Quebra a Disponibilidade:** Ocorre quando o acesso aos dados ou sistemas é interrompido ou completamente apagado.
    
    - _Exemplo:_ Um ataque de [[Ransomware]] que criptografa e destrói os servidores locais, ou um [[Ataque DDoS]] que derruba a API da empresa.

## O Modelo AAA (Controle de Acesso)

Se as tríades definem os _objetivos_, o modelo AAA define os **mecanismos práticos** para controlar quem pode fazer o que dentro de um sistema, seja ele um servidor Linux ou uma API corporativa.

- **Autenticação (Authentication):** É o processo de **verificar a identidade** do usuário ou sistema. Ele responde à pergunta: _"Quem é você?"_.
    
    - _Na prática:_ A tela de login onde você digita usuário e senha, a validação de um token ou a leitura da biometria na portaria.
        
- **Autorização (Authorization):** É o processo de **verificar as permissões** daquela identidade já autenticada. Ele responde à pergunta: _"O que você tem permissão para fazer?"_.
    
    - _Na prática:_ Um usuário comum tentando acessar a rota `/admin` e recebendo um erro `403 Forbidden`. O sistema sabe quem ele é (Autenticação), mas ele não tem o nível de acesso necessário (Autorização).
        
- **Auditoria / Contabilidade (Accounting/Auditing):** É o processo de **rastrear e registrar** tudo o que a identidade fez enquanto esteve no sistema. Ele responde à pergunta: _"O que você fez e quando?"_.
    
    - _Na prática:_ Logs de servidores (`/var/log/auth.log`), trilhas de auditoria no banco de dados registrando quem alterou um registro ou histórico de comandos disparados no terminal.

----- 
# Referencias 

