2025-01-04 21:40

Status: #concluido

Tags: [[Ataques-Web]] | [[subdomain-enumeration-hacking]] | [[cyber-security]]

---- 
# O que é Enumeração de Subdomínio

 consiste e encontra os subdomínios de um domínio, por exemplo  
  
![[Captura de tela 2025-01-05 221141.png]]

 e o domínio principal  é o nome exclusivo que identifica um endereço IP na internet que  pode possuem viários subdomínios  

![[Captura de tela 2025-01-05 221853.png]]

 um subdomínio é  endereço que faz parte de um domínio principal, mas que é usado para separar uma seção do site.
 a técnica de  Enumeração de subdomínio  consiste e coletar  todos subdomínio de uma aplicação  

## Por Que Utilizamos Enumeração de subdomínio

  A enumeração de subdomínios pode revelar muitos domínios/subdomínios que estão no escopo de uma avaliação de segurança, o que por sua vez aumenta as chances de encontrar vulnerabilidades
- Encontrar aplicativos em execução em subdomínios ocultos e esquecidos pode levar à descoberta de vulnerabilidades críticas
- Muitas vezes, as mesmas vulnerabilidades tendem a estar presentes em diferentes domínios/aplicações da mesma organização
 

## Técnicas de Enumeração de Subdomínios 

#### Enumeração usando mecanismos de busca
   consiste em utilizar mecanismo de busca o principal e mais utilizado e google 


 ![[Captura de tela 2025-01-06 151411.png]]
   utilizando o operador 'site:' como o domínio o mecanismos de busca  entregar uma lista de principais subdomínios  vinculados a um servidor web e indexados 
![[Captura de tela 2025-01-06 152811.png]]

  Embora muitas vezes falhe em descobrir uma longa lista de subdomínios, ela fornece uma visão geral rápida dos principais 

#### Certificate Transparency
  É um padrão de segurança da internet  para   garantir que o site seja legítimo e que a chave de criptografia do site seja válida  isso gerar um log publico litando todos os certificado emitidos possibilitando termos acesso  podemos utilizar vários mecanismos de busca para consultar esse logs 
- **[Pesquisa de Certificados (crt)](https://crt.sh/)**

![[Captura de tela 2025-01-06 161107.png]]


- **[Transparência do Certificado](https://developers.facebook.com/tools/ct/)** 
![[Captura de tela 2025-01-06 161122.png]]

## Força Bruta 
 A enumeração de subdomínios por força bruta é usada para descobrir subdomínios ativos de um domínio principal diferente Certificate Transparency a qual não temos certeza que os subdomínios ainda estão ativos  e necessário preparar uma lista de possíveis nomes de subdomínios teremos uma  enxurrada de solicitações e suposições para obter acesso ou revelar informações que, de outra forma, poderiam estar ocultas isso pode colocar o sei ip em uma lista negra use com cuidado 

--- 
# Referencias 
° https://www.vaadata.com/blog/subdomain-enumeration-techniques-and-tools/

° https://www.blackhatethicalhacking.com/articles/a-hackers-guide-to-subdomain-enumeration/

° https://medium.com/disruptive-labs/a-penetration-testers-guide-to-sub-domain-enumeration-7d842d5570f6