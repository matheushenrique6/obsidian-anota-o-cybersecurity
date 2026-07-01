2025-01-23 17:27

Status: #Em-desenvolvimento 

Tags:  [[Redes]] 

---- 
# O Protocolo de Transferência de Hipertexto 
 
 É  um protocolo de comunicação que permite a transferência de de dados pela internet como arquivos HTML, entre um navegador e um servidor.
 
# Protocolo de Transferência de Hipertexto Secura  

funciona da mesma forma que  HTTP pela diferença da adição de um camada de criptografia , o que não só impede que as pessoas vejam os dados que você está recebendo e enviando, mas também lhe dá garantias de que você está falando com o servidor web correto e não com algo que o representa

---- 
## Métodos HTPP
são uma maneira do cliente mostrar sua ação pretendida ao fazer uma solicitação HTTP . Há muitos métodos HTTP

### GET

![[Pasted image 20250125154937.png]]
### POST

### PUT

### PATCH

### DELETE

### HEAD

### OPTIONS

### CONNECT

### TRACE

### LINK

### UNLINK

### PROPFIND (WebDAV)

### MKCOL (WebDAV)

### LOCK / UNLOCK (WebDAV)

---- 
# Códigos de status HTTP

você aprendeu que quando um servidor HTTP responde, a primeira linha sempre contém um código de status informando o cliente sobre o resultado da solicitação e também potencialmente como lidar com isso. Esses códigos de status podem ser divididos em 5 intervalos diferentes:


| **100-199 - Resposta de Informação** | Eles são enviados para dizer ao cliente que a primeira parte da solicitação foi aceita e que ele deve continuar enviando o restante da solicitação. Esses códigos não são mais muito comuns. |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **200-299 - Sucesso**                | Eles são usados ​​para redirecionar a solicitação do cliente para outro recurso. Isso pode ser para uma página da web diferente ou para um site completamente diferente.                     |
| **400-499 - Erros do cliente**       | Usado para informar o cliente que houve um erro em sua solicitação.                                                                                                                          |
| **500-599 - Erros do servidor**      | Isso é reservado para erros que acontecem no lado do servidor e geralmente indicam um problema sério com o servidor que está manipulando a solicitação.                                      |
## Codigos de Status HTTP Mais Comuns 


| **200 - OK**                      | A solicitação foi concluída com sucesso.                                                                                                                                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **201 - Criado**                  | Um recurso foi criado (por exemplo, um novo usuário ou uma nova postagem de blog).                                                                                                                                              |
| **301 - Movido Permanentemente**  | Isso redireciona o navegador do cliente para uma nova página da web ou informa aos mecanismos de busca que a página foi movida para outro lugar e que eles devem procurar lá.                                                   |
| **302 - Encontrado**              | Semelhante ao redirecionamento permanente acima, mas, como o nome sugere, essa é apenas uma alteração temporária e pode mudar novamente em um futuro próximo.                                                                   |
| **400 - Solicitação Ruim**        | Isso informa ao navegador que algo estava errado ou faltando na solicitação. Isso pode ser usado algumas vezes se o recurso do servidor web que está sendo solicitado espera um determinado parâmetro que o cliente não enviou. |
| **401 - Não autorizado**          | No momento, você não tem permissão para visualizar este recurso até que tenha autorização no aplicativo da web, geralmente com um nome de usuário e senha.                                                                      |
| **403 - Proibido**                | Você não tem permissão para visualizar este recurso, esteja você conectado ou não.                                                                                                                                              |
| **405 - Método não permitido**    | O recurso não permite essa solicitação de método, por exemplo, você envia uma solicitação GET para o recurso /create-account quando ele esperava uma solicitação POST.                                                          |
| **404 - Página não encontrada**   | A página/recurso solicitado não existe.                                                                                                                                                                                         |
| **500 - Erro de serviço interno** | O servidor encontrou algum tipo de erro na sua solicitação que ele não sabe como lidar corretamente.                                                                                                                            |
| **503 - Serviço indisponível**    | Este servidor não pode processar sua solicitação porque está sobrecarregado ou indisponível para manutenção.                                                                                                                    |

----

# Cabeçalho HTTP

Cabeçalhos são bits adicionais de dados que você pode enviar ao servidor web ao fazer solicitações.

Embora nenhum cabeçalho seja estritamente necessário ao fazer uma solicitação HTTP , você terá dificuldade em visualizar um site corretamente.
## Cabeçalho de Solicitação
são usados para fornecer informações adicionais ao servidor sobre a solicitação que está sendo feita. Eles desempenham um papel fundamental na comunicação HTTP e podem ser usados para autenticação, controle de cache, definição de tipos de conteúdo e muito mais.
### **Cabeçalhos Gerais**
- **Host**  
    Indica o host e a porta do servidor de destino. Obrigatório em HTTP/1.1.  
    Exemplo: `Host: www.exemplo.com`
    
- **User-Agent**  
    Identifica o cliente (navegador, biblioteca ou dispositivo) que está fazendo a solicitação.  
    Exemplo: `User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)`
    
- **Accept**  
    Especifica os tipos de mídia que o cliente pode processar.  
    Exemplo: `Accept: text/html,application/xhtml+xml`
    
- **Accept-Language**  
    Especifica o idioma preferido pelo cliente.  
    Exemplo: `Accept-Language: en-US,en;q=0.9`
    
- **Accept-Encoding**  
    Indica os métodos de compressão suportados pelo cliente.  
    Exemplo: `Accept-Encoding: gzip, deflate, br`
    
- **Connection**  
    Indica se a conexão será mantida aberta após a resposta.  
    Exemplo: `Connection: keep-alive`

### **Cabeçalhos Relacionados a Conteúdo**
- **Content-Type**  
    Especifica o tipo de mídia do corpo da solicitação.  
    Exemplo: `Content-Type: application/json`
    
- **Content-Length**  
    Indica o tamanho do corpo da solicitação, em bytes.  
    Exemplo: `Content-Length: 349`
    
- **Content-Encoding**  
    Indica a codificação usada no corpo da solicitação, como compressão.  
    Exemplo: `Content-Encoding: gzip`

### **Cabeçalhos de Controle de Cache**

- **Cache-Control**  
    Especifica regras de cache, como validade ou proibição de cache.  
    Exemplo: `Cache-Control: no-cache`
    
- **Pragma**  
    Um cabeçalho legado usado para controle de cache.  
    Exemplo: `Pragma: no-cache`
    
- **If-Modified-Since**  
    Faz a solicitação condicional, retornando o recurso apenas se ele foi modificado desde uma data específica.  
    Exemplo: `If-Modified-Since: Wed, 21 Oct 2023 07:28:00 GMT`
    
- **If-None-Match**  
    Faz a solicitação condicional com base no valor do ETag.  
    Exemplo: `If-None-Match: "abc123"`

###  **Cabeçalhos Relacionados a CORS (Cross-Origin Resource Sharing)**

- **Origin**  
    Indica a origem da solicitação em contextos de CORS.  
    Exemplo: `Origin: https://meuexemplo.com`
    
- **Access-Control-Request-Method**  
    Usado em solicitações pré-flight para indicar os métodos que o cliente deseja usar.  
    Exemplo: `Access-Control-Request-Method: POST`
    
- **Access-Control-Request-Headers**  
    Lista os cabeçalhos personalizados que serão enviados.  
    Exemplo: `Access-Control-Request-Headers: Authorization`
### **Cabeçalhos Personalizados**

Qualquer cabeçalho customizado criado para um sistema específico deve começar com o prefixo `X-` (embora esta prática esteja sendo descontinuada em favor de cabeçalhos não prefixados).

- **X-Requested-With**  
    Indica que a solicitação foi feita via JavaScript (comum em AJAX).  
    Exemplo: `X-Requested-With: XMLHttpRequest`
    
- **X-API-Key**  
    Usado para enviar uma chave de API.  
    Exemplo: `X-API-Key: 12345`

## Cabeçalho de Resposta

fornecem informações sobre a resposta enviada pelo servidor ao cliente. Eles descrevem características do recurso retornado, o status da operação, políticas de cache, entre outros aspectos.

---

### **1. Cabeçalhos Gerais**

- **Date**  
    Indica a data e hora em que a resposta foi gerada pelo servidor.  
    Exemplo: `Date: Sat, 25 Jan 2025 12:00:00 GMT`
    
- **Server**  
    Informa detalhes sobre o servidor HTTP.  
    Exemplo: `Server: Apache/2.4.41 (Ubuntu)`
    
- **Connection**  
    Indica se a conexão será mantida aberta após a resposta.  
    Exemplo: `Connection: keep-alive`
    

---

### **2. Cabeçalhos Relacionados a Conteúdo**

- **Content-Type**  
    Especifica o tipo de mídia do corpo da resposta.  
    Exemplo: `Content-Type: text/html; charset=UTF-8`
    
- **Content-Length**  
    Informa o tamanho do corpo da resposta, em bytes.  
    Exemplo: `Content-Length: 1024`
    
- **Content-Encoding**  
    Indica a codificação usada no corpo da resposta, como compressão.  
    Exemplo: `Content-Encoding: gzip`
    
- **Content-Disposition**  
    Sugere como o conteúdo deve ser tratado pelo cliente (inline ou download).  
    Exemplo: `Content-Disposition: attachment; filename="arquivo.pdf"`
    
- **Content-Language**  
    Especifica o idioma do conteúdo da resposta.  
    Exemplo: `Content-Language: en-US`
    
- **Last-Modified**  
    Informa a última data de modificação do recurso retornado.  
    Exemplo: `Last-Modified: Wed, 21 Oct 2023 07:28:00 GMT`
    
- **ETag**  
    Fornece uma tag de identificação única do recurso, usada para controle de cache.  
    Exemplo: `ETag: "abc123"`
    

---

### **3. Cabeçalhos de Controle de Cache**

- **Cache-Control**  
    Define políticas de cache para o recurso retornado.  
    Exemplos:
    
    - `Cache-Control: no-cache`
    - `Cache-Control: max-age=3600`
- **Expires**  
    Define a data de expiração do recurso retornado.  
    Exemplo: `Expires: Sat, 26 Jan 2025 12:00:00 GMT`
    
- **Pragma**  
    Usado para controlar o cache (herança do HTTP/1.0).  
    Exemplo: `Pragma: no-cache`
    

---

### **4. Cabeçalhos Relacionados a Segurança**

- **Strict-Transport-Security (HSTS)**  
    Indica que o navegador deve se conectar apenas via HTTPS.  
    Exemplo: `Strict-Transport-Security: max-age=31536000; includeSubDomains`
    
- **Content-Security-Policy (CSP)**  
    Define políticas de segurança para recursos da página.  
    Exemplo: `Content-Security-Policy: default-src 'self'`
    
- **X-Content-Type-Options**  
    Previne o navegador de interpretar arquivos como tipos diferentes do especificado.  
    Exemplo: `X-Content-Type-Options: nosniff`
    
- **X-Frame-Options**  
    Controla se o recurso pode ser exibido em iframes.  
    Exemplos:
    
    - `X-Frame-Options: DENY`
    - `X-Frame-Options: SAMEORIGIN`
- **X-XSS-Protection**  
    Configura proteção contra ataques de cross-site scripting (XSS).  
    Exemplo: `X-XSS-Protection: 1; mode=block`
    

---

### **5. Cabeçalhos Relacionados a CORS (Cross-Origin Resource Sharing)**

- **Access-Control-Allow-Origin**  
    Indica quais origens têm permissão para acessar o recurso.  
    Exemplo: `Access-Control-Allow-Origin: https://meuexemplo.com`
    
- **Access-Control-Allow-Methods**  
    Especifica os métodos HTTP permitidos para solicitações CORS.  
    Exemplo: `Access-Control-Allow-Methods: GET, POST`
    
- **Access-Control-Allow-Headers**  
    Lista os cabeçalhos permitidos em solicitações CORS.  
    Exemplo: `Access-Control-Allow-Headers: Content-Type, Authorization`
    
- **Access-Control-Expose-Headers**  
    Indica quais cabeçalhos podem ser expostos ao cliente.  
    Exemplo: `Access-Control-Expose-Headers: X-Custom-Header`
    

---

### **6. Cabeçalhos de Redirecionamento**

- **Location**  
    Indica a URL para onde o cliente deve ser redirecionado.  
    Exemplo: `Location: https://novosite.com`

---

### **7. Cabeçalhos Personalizados**

- **X-Powered-By**  
    Indica a tecnologia usada pelo servidor (geralmente desativado por questões de segurança).  
    Exemplo: `X-Powered-By: PHP/7.4.3`
    
- **X-Ratelimit-Limit**  
    Informa o limite de solicitações permitido em um período de tempo.  
    Exemplo: `X-Ratelimit-Limit: 100`
    
- **X-Ratelimit-Remaining**  
    Indica o número de solicitações restantes antes de atingir o limite.  
    Exemplo: `X-Ratelimit-Remaining: 20`
    

----- 
# Referencias 


 - https://rockcontent.com/br/blog/http/#:~:text=n%C3%A3o%20fazemos%20spam.-,O%20que%20%C3%A9%20HTTP,sites%20que%20acessamos%20na%20Internet.
 - https://www.cloudflare.com/pt-br/learning/ddos/glossary/hypertext-transfer-protocol-http/