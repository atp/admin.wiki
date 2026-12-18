# Projetos atuais
* Incertezas em medidas educacionais
* Medidas como intervenções

# Servidor

Após ser expulso da nuvem da USP pelo STI, consegui um pequeno VM na infraestrutura do CCIFUSP. 

## Configuração inicial (2026-12-18)
* 16G, 4 vCPU, debian 13
* mudei senha de root, acesso ssh somente a partir da rede do IF e via chave ssh
  * -> use algo assim no seu .ssh/config:
```
Host atp
ForwardAgent yes
ProxyCommand ssh -4 mestre.if.usp.br -W143.107.131.60:22
```
(o -4 aqui é porque aparentemente o servidor mestre do IF não permite acesso via IPv6? tenho também isso:
```
Host mestre
AddressFamily inet
Hostname mestre.if.usp.br
```
)
* Apache configurado para servir /var/www/atp.if.usp.br no raiz, reverse proxy manda /hub para 127.0.0.1:8080
* node 26 instalado via https://nodesource.com/products/distributions
* JupyterHub instalado via 