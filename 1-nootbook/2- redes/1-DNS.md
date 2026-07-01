2025-01-23 00:09

Status: #Em-desenvolvimento 

Tags: [[Redes]]


---- 
# 1 **Domain Name System**

sabemos que para se conectar com  outro computador precisamos do endereço [[2-Endereços IP| IP]] imagina você ter que saber o  IP de todos os sites que vista seria complicado para isso utilizamos  o DNS que  possibilita acessar informações on-line por meio de nomes de domínio como [www.google.com](https://www.google.com/). O que o DNS faz ele converte os nomes de domínio em endereços IP para os navegadores possam carregar os web sites 

## 2-1 **Hierarquia de Domínio**

![[Pasted image 20250123164859.png]]


### 2-1 **TLD(Domínio de Nível Superior)**


Um TLD é a parte mais à direita de um nome de domínio. Então, por exemplo, o TLD [tryhackme.com](http://tryhackme.com/) é  **.com** . Existem dois tipos de TLD, gTLD (Generic Top Level) e ccTLD (Country Code Top Level Domain). Historicamente, um gTLD era destinado a informar ao usuário o propósito do nome de domínio; por exemplo, um .com seria para fins comerciais, .org para uma organização, .edu para educação e .gov para governo. E um ccTLD era usado para fins geográficos, por exemplo, .ca para sites baseados no Canadá, .co.uk para sites baseados no Reino Unido e assim por diante. Devido a essa demanda, há um influxo de novos gTLDs que variam de .online , .club , .website , .biz e muitos mais. Para uma lista completa de mais de 2000 TLDs,  [clique aqui](https://data.iana.org/TLD/tlds-alpha-by-domain.txt) .
 
### 2-2 **Domínio de Segundo Nível**

Tomando [tryhackme.com](http://tryhackme.com/) como exemplo, a parte .com é o TLD, e tryhackme é o Domínio de Segundo Nível. Ao registrar um nome de domínio, o domínio de segundo nível é limitado a 63 caracteres + o TLD e pode usar apenas az 0-9 e hifens (não pode começar ou terminar com hifens ou ter hifens consecutivos).

### 2-3 **Subdomínio**

Um subdomínio fica no lado esquerdo do Domínio de Segundo Nível usando um ponto para separá-lo; por exemplo, no nome [admin.tryhackme.com](http://admin.tryhackme.com/) a parte admin é o subdomínio. Um nome de subdomínio tem as mesmas restrições de criação que um Domínio de Segundo Nível, sendo limitado a 63 caracteres e pode usar apenas az 0-9 e hifens (não pode começar ou terminar com hifens ou ter hifens consecutivos). Você pode usar vários subdomínios divididos com pontos para criar nomes mais longos, como [jupiter.servers.tryhackme.com](http://jupiter.servers.tryhackme.com/) . Mas o comprimento deve ser mantido em 253 caracteres ou menos. Não há limite para o número de subdomínios que você pode criar para seu nome de domínio.
## 2-4 Tipos de registro DNS

O DNS não é só para sites, e existem vários tipos de registro DNS . Vamos abordar alguns dos mais comuns que você provavelmente encontrará.

**Um registro**

Esses registros resolvem para endereços IPv4, por exemplo 104.26.10.229

**Disco AAAA**

Esses registros são resolvidos para endereços IPv6, por exemplo 2606:4700:20::681a:be5

**Registro CNAME**

Esses registros resolvem para outro nome de domínio, por exemplo, a loja online do TryHackMe tem o nome de subdomínio [store.tryhackme.com](http://store.tryhackme.com/) que retorna um registro CNAME [shops.shopify.com](http://shops.shopify.com/) . Outra solicitação de DNS seria então feita para [shops.shopify.com](http://shops.shopify.com/) para descobrir o endereço IP.

**Registro MX**

Esses registros resolvem para o endereço dos servidores que manipulam o e-mail para o domínio que você está consultando, por exemplo, uma resposta de registro MX para [tryhackme.com](http://tryhackme.com/) seria algo como  [alt1.aspmx.l.google.com](http://alt1.aspmx.l.google.com/) . Esses registros também vêm com um sinalizador de prioridade. Isso informa ao cliente em qual ordem tentar os servidores, o que é perfeito para o caso de o servidor principal cair e o e-mail precisar ser enviado para um servidor de backup.

**Registro TXT**

Registros TXT são campos de texto livre onde qualquer dado baseado em texto pode ser armazenado. Registros TXT têm múltiplos usos, mas alguns comuns podem ser listar servidores que têm autoridade para enviar um e-mail em nome do domínio (isso pode ajudar na batalha contra spam e e-mail falsificado). Eles também podem ser usados ​​para verificar a propriedade do nome de domínio ao se inscrever em serviços de terceiros.

----- 
# Referencias 

- https://www.cloudflare.com/pt-br/learning/dns/what-is-dns/