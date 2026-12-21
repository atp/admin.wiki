# Projetos atuais
* Incertezas em medidas educacionais
* Medidas como intervenções
* Site e material do MEXI 

# Servidor

Após ser expulso da nuvem da USP pelo STI, consegui um pequeno VM na infraestrutura do CCIFUSP. Por agora vai servir um site estática do grupo ATP e um Jupyterhub. 

## Configuração inicial (2026-12-18)
* 16G, 4 vCPU, debian 13, 40G no /, 100G no /srv 
* O acesso ssh é somente a partir da rede do IF
  * -> use algo assim no seu .ssh/config:
```
Host atp
ForwardAgent yes
ProxyCommand ssh -4 mestre.if.usp.br -W143.107.131.60:22
```
* Mudei senha de root e fiz o ssh um pouco mais seguro: https://serverkueche.de/en/tutorials/harden-ssh/. Agora só pode entrar com chave ssh.
* Instalei unattended-upgrades e configurei segundo as recomendações aqui https://serverkueche.de/en/tutorials/unattended-upgrades-automatic-updates/
* Apache configurado para servir /var/www/atp.if.usp.br no raiz (a minha ideia é criar uma página estática lá), com um reverse proxy que manda atp.if.usp.br/jhub para 127.0.0.1:8080
* node 26 instalado via https://nodesource.com/products/distributions. Mas deu problema imediatamente: a 1a atualização de segurança não rodou neste VM. Tirei e instalei 20 via o apt install nodejs npm mesmo (isso traz 800MB de pacotes, mas paciência).
* JupyterHub instalado num venv em /opt/jupyterhub. Coloquei num service do systemd e deve sobreviver reboots.

## Jupyterhub e Jupyterlab
No venv principal, que roda o Jupyterhub, instalo (como root) os principais pacotes que serão compartilhados por todos os usuários do hub:
```
numpy
matplotlib
pandas
scipy
statsmodels
seaborn
pyarrow
``