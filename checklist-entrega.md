# Checklist de Execução e Entrega do Desafio DIO

Use este roteiro para finalizar o projeto com tudo funcionando e pronto para avaliação no seu portfólio do GitHub.

## 1. Assistir às aulas e preparar o ambiente
- [ ] Concluir todas as vídeo-aulas da trilha da DIO.
- [ ] Ter **VirtualBox**, **Kali Linux** e **Metasploitable 2** configurados.
- [ ] Confirmar que ambas as VMs estão em rede **Host-Only** (`192.168.56.x`) e **sem** modo Bridge no Metasploitable 2.
- [ ] Validar conectividade com `ping <IP_METASPLOITABLE>` a partir do Kali.

## 2. Executar os cenários e salvar evidências em `/images`
- [ ] Tirar print da configuração Host-Only → salvar como `images/01-virtualbox-hostonly.png`.
- [ ] Rodar `./scripts/01_recon_nmap.sh <IP_ALVO>` → salvar print como `images/02-nmap-recon.png`.
- [ ] Rodar `./scripts/02_ftp_bruteforce.sh <IP_ALVO>` → salvar print como `images/03-ftp-medusa.png`.
- [ ] Validar acesso com `ftp <IP_ALVO>` e `ls` → salvar print como `images/04-ftp-validacao.png`.
- [ ] Abrir DVWA no navegador, mudar segurança para **Low** → salvar print como `images/05-dvwa-config.png`.
- [ ] Rodar `./scripts/03_dvwa_webform.sh <IP_ALVO> brute <PHPSESSID>` (ou modo `login`) → salvar print como `images/06-dvwa-medusa.png`.
- [ ] Rodar `enum4linux -U <IP_ALVO>` → salvar print como `images/07-smb-enum4linux.png`.
- [ ] Rodar `./scripts/04_smb_enum_and_spray.sh <IP_ALVO> msfadmin` e validar com `smbclient` → salvar print como `images/08-smb-medusa-spray.png`.

## 3. Personalizar a documentação
- [ ] Atualizar os IPs de exemplo no `README.md` (se os do seu VirtualBox forem diferentes).
- [ ] Escrever suas próprias conclusões na seção **Lições Aprendidas e Reflexões** do `README.md`.
- [ ] Verificar se nenhum cookie real ou dado pessoal ficou salvo em arquivos ou prints.

## 4. Publicar no GitHub
1. Crie um repositório **público** no GitHub (ex.: `dio-brute-force-medusa`).
2. Na pasta do projeto, execute:
   ```bash
   git init
   git add .
   git commit -m "docs: projeto pratico de brute force com Kali Linux e Medusa"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/dio-brute-force-medusa.git
   git push -u origin main
   ```
3. Abra o repositório no GitHub e confirme que o `README.md`, o diagrama Mermaid e as imagens da pasta `/images` renderizaram corretamente.

## 5. Entregar na plataforma da DIO
- [ ] Clicar em **Entregar Projeto**.
- [ ] Colar a URL pública do repositório no GitHub.
- [ ] Inserir uma breve descrição:

> **Sugestão de descrição para entrega:**
> *"Projeto prático de segurança ofensiva e defensiva em ambiente isolado (VirtualBox Host-Only) utilizando Kali Linux, Medusa, Nmap, enum4linux e smbclient contra Metasploitable 2 e DVWA. Inclui cenários de força bruta em FTP, automação em formulário web (DVWA), enumeração SMB e password spraying, além de scripts reproduzíveis, wordlists educativas, evidências visuais e guia completo de mitigação (Blue Team)."*
