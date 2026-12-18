# Projetos atuais
* Incertezas em medidas educacionais
* Medidas como intervenções

# Servidor

Após ser expulso da nuvem da USP pelo STI, consegui um pequeno VM na infraestrutura do CCIFUSP. 

## Configuração inicial (2026-12-18)
* 16G, 4 vCPU, debian 13
* O acesso ssh é somente a partir da rede do IF
  * -> use algo assim no seu .ssh/config:
```
Host atp
ForwardAgent yes
ProxyCommand ssh -4 mestre.if.usp.br -W143.107.131.60:22
```
* Mudei senha de root e fiz o ssh um pouco mais seguro: https://serverkueche.de/en/tutorials/harden-ssh/. Agora só pode entrar com chave ssh.
* Instalei unattended-upgrades e configurei segundo as recomendações aqui https://serverkueche.de/en/tutorials/unattended-upgrades-automatic-updates/
* Apache configurado para servir /var/www/atp.if.usp.br no raiz, reverse proxy manda /hub para 127.0.0.1:8080
* node 26 instalado via https://nodesource.com/products/distributions
* JupyterHub instalado via 