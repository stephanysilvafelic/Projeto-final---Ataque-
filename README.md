# Laboratório de Segurança: Autenticação em FTP, Web (DVWA) e SMB

Documentação prática desenvolvida para o desafio da **DIO**, realizada em ambiente virtual isolado (rede *Host-Only* no VirtualBox) com **Kali Linux** e **Metasploitable 2** (`192.168.56.101`).

> Este projeto tem finalidade exclusivamente educacional. Todos os testes e capturas foram realizados em máquinas virtuais locais e intencionalmente vulneráveis, sem acesso a redes ou sistemas externos.

## Ambiente do Laboratório

- **Máquina de análise:** Kali Linux (`kali@kali`)
- **Alvo intencionalmente vulnerável:** Metasploitable 2 (`192.168.56.101`)
- **Rede:** VirtualBox *Host-Only* (isolada da internet)
- **Ferramentas observadas:** Medusa v2.3, cliente FTP, DevTools do navegador e `smbclient`

---

## Estrutura do Projeto

- `README.md`: documentação principal com os resultados e análises do laboratório
- `images/`: capturas de tela reais obtidas durante a prática
- `docs/mitigacoes.md`: guia de prevenção e fortalecimento dos serviços avaliados
- `wordlists/`: listas simples de teste usadas apenas em ambiente local

---

## Registro dos Testes Realizados

### 1. Serviço FTP (`vsFTPd 2.3.4`)

No primeiro cenário, avaliei a autenticação do serviço FTP no Metasploitable 2 (`192.168.56.101`) usando listas curtas de usuários e senhas locais. A saída do Medusa v2.3 registrou a credencial padrão `msfadmin:msfadmin`.

![Execução no serviço FTP](images/01-medusa-ftp.jpg)

Em seguida, fiz a validação manual pelo cliente `ftp` para confirmar que o acesso funcionava e que o servidor respondia com `230 Login successful.` usando o banner `vsFTPd 2.3.4`.

![Validação manual no FTP](images/02-ftp-validacao.png)

**Observação:** o FTP transmite credenciais em texto claro e, nessa configuração padrão, não aplica bloqueio ou atraso após tentativas malsucedidas.

---

### 2. Formulário Web (DVWA)

Na etapa da aplicação web (`http://192.168.56.101/dvwa/login.php`), usei o DevTools do navegador (aba **Network → Doc → login.php → Payload**) para inspecionar quais campos o formulário envia na requisição de login (`username`, `password` e `Login`).

![Inspeção do Payload no DVWA](images/03-dvwa-payload.jpg)

Durante o teste automatizado, ocorreu um ponto importante de aprendizado: os avisos `WARNING: Invalid method` indicaram que os parâmetros e o módulo informados não correspondiam ao formato esperado pelo módulo `http`. Como consequência, a ferramenta marcou todas as tentativas como `[SUCCESS]` — um **falso positivo clássico**.

![Registro de falso positivo no módulo HTTP](images/04-medusa-http-falso-positivo.jpg)

**Lição aprendida:** nunca confiar apenas na palavra `[SUCCESS]` na saída de uma ferramenta de auditoria. Sempre analisar avisos (`WARNING`), entender o módulo adequado (no caso do Medusa, formulários HTML exigem o módulo `web-form` com sinal de negação bem definido) e validar o acesso manualmente.

---

### 3. Listagem de Compartilhamentos SMB (`Samba 3.0.20-Debian`)

No cenário de SMB, utilizei o `smbclient -L //192.168.56.101 -U msfadmin` para listar os compartilhamentos disponíveis no servidor (`METASPLOITABLE`, grupo `WORKGROUP`).

![Listagem de compartilhamentos com smbclient](images/05-smbclient-listagem.png)

Entre os recursos exibidos aparecem `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e o diretório `msfadmin` (`Home Directories`). Também chama atenção a mensagem `Reconnecting with SMB1 for workgroup listing.`, evidenciando o uso de um protocolo antigo e inseguro no ambiente vulnerável.

---

## Resumo dos Riscos e Mitigações

| Serviço | Principal Fraqueza Observada | Recomendação Defensiva |
| --- | --- | --- |
| **FTP (porta 21)** | Credencial padrão, texto claro e ausência de limite de tentativas | Substituir por SFTP/SSH com chave pública, desativar contas padrão e usar Fail2Ban |
| **Web / DVWA (porta 80)** | Ausência de *rate limiting*, HTTP sem TLS e falta de MFA | Usar HTTPS (`POST`), *rate limiting*, proteção CSRF, hash forte (Argon2/bcrypt), MFA e mensagens de erro genéricas |
| **SMB (portas 139/445)** | Suporte a SMBv1, compartilhamentos expostos e reutilização de senha | Desabilitar SMBv1 e sessões anônimas, exigir SMBv3, aplicar bloqueio de conta e monitorar logs de falha |

Mais detalhes de hardening estão disponíveis em [`docs/mitigacoes.md`](docs/mitigacoes.md).

---

## Reflexões Finais

- A validação manual fez toda a diferença neste laboratório: tanto para confirmar o acesso legítimo no FTP quanto para identificar o falso positivo no teste HTTP.
- Manter credenciais padrão e protocolos legados (como FTP e SMBv1) amplia bastante a superfície de exposição mesmo em redes internas.
- A defesa efetiva depende de múltiplas camadas: senhas fortes, autenticação multifator, limitação de tentativas, segmentação de rede e monitoramento de logs.

---

## Referências

- [Kali Linux — Site Oficial](https://www.kali.org/)
- [Medusa — Repositório Oficial](https://github.com/jmk-foofus/medusa)
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Nmap — Manual Oficial](https://nmap.org/book/man.html)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
