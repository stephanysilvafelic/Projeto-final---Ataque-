# Guia de Mitigações e Hardening (*Blue Team*)

Este documento complementa o `README.md` com medidas práticas de prevenção, detecção e resposta para os três vetores testados no laboratório: **FTP**, **Formulários Web (DVWA)** e **SMB**.

---

## 1. Mitigações para FTP (Porta 21)

**Riscos observados:**
- Credenciais trafegam em texto claro (passíveis de interceptação/sniffing);
- Ausência de limitação de tentativas;
- Uso de contas padrão ou desnecessárias com senha fraca.

**Como mitigar:**
1. **Substituir FTP por SFTP/SCP (sobre SSH):** criptografa tanto as credenciais quanto os arquivos transferidos.
2. **Usar autenticação por chave pública SSH:** desative `PasswordAuthentication yes` no `/etc/ssh/sshd_config` (`PasswordAuthentication no`).
3. **Instalar e configurar Fail2Ban:** bloqueia automaticamente IPs com muitas falhas consecutivas.
   ```ini
   # Exemplo: /etc/fail2ban/jail.local
   [sshd]
   enabled  = true
   maxretry = 5
   findtime = 10m
   bantime  = 1h
   ```
4. **Desabilitar acesso anônimo:** em servidores `vsftpd`, garanta `anonymous_enable=NO` e restrinja usuários locais permitidos.
5. **Remover serviços não utilizados:** se o serviço FTP não for estritamente necessário, desative-o e feche a porta 21 no firewall.

---

## 2. Mitigações para Formulários Web (DVWA / HTTP)

**Riscos observados:**
- Envio de credenciais via método `GET` (expostas na URL, histórico e logs do servidor);
- Ausência de *rate limiting* e atraso progressivo;
- Falta de proteção anti-CSRF em níveis baixos;
- Armazenamento/uso de credenciais padrão (`admin`/`password`).

**Como mitigar:**
1. **Usar apenas `POST` sobre HTTPS (TLS):** nunca enviar senhas em parâmetros de URL.
2. **Implementar *Rate Limiting* e *Throttling*:** limitar tentativas por IP e por usuário (ex.: módulo `limit_req` no Nginx ou *middleware* na aplicação), aplicando atraso exponencial a cada falha.
3. **Aplicar tokens anti-CSRF únicos por sessão/requisição:** dificulta automação direta de formulários.
4. **Exigir MFA (Autenticação Multifator):** mesmo que uma senha seja descoberta, o acesso é bloqueado sem o segundo fator.
5. **Mensagens de erro genéricas:** retornar sempre `"Credenciais inválidas"` para evitar enumeração de contas válidas.
6. **Proteger cookies de sessão:** definir flags `HttpOnly`, `Secure` e `SameSite=Lax` (ou `Strict`).
7. **Hash forte de senhas no backend:** utilizar **Argon2id**, **bcrypt** ou **scrypt** com *salt* único (nunca MD5/SHA-1 puro).

---

## 3. Mitigações para SMB (Portas 139 e 445)

**Riscos observados:**
- Enumeração de usuários via *null session* (`enum4linux`);
- Exposição de compartilhamentos na rede;
- Vulnerabilidade a *password spraying* com senhas comuns.

**Como mitigar:**
1. **Desabilitar sessões anônimas / *null sessions*:** no Samba (`/etc/samba/smb.conf`), defina `restrict anonymous = 2` e `map to guest = Never`.
2. **Desativar SMBv1 e exigir SMBv3 com criptografia:** protege contra ataques de rede e vulnerabilidades históricas.
3. **Política de senhas e bloqueio de conta (*Account Lockout*):**
   - Exigir senhas longas e únicas (mínimo de 12–14 caracteres ou *passphrases*);
   - Bloquear ou atrasar contas após `N` tentativas inválidas em uma janela de tempo (ex.: 5 tentativas em 15 minutos), com cuidado para evitar negação de serviço (DoS) contra usuários legítimos.
4. **Segmentação e Firewall:** bloquear as portas `139` e `445` em redes públicas/DMZ e permitir acesso apenas entre hosts autorizados.
5. **Monitoramento e Detecção de *Password Spraying*:**
   - Correlacionar eventos de falha de logon (`Event ID 4625` no Windows ou logs `smbd` no Linux);
   - Alertar quando **um único IP** gera falhas de autenticação contra **múltiplas contas diferentes** em curto intervalo de tempo.

---

## 4. Resumo Executivo (Defesa em Profundidade)

| Camada | Controle Recomendado |
| --- | --- |
| **Identidade** | Senhas fortes + bloqueio de senhas vazadas + MFA |
| **Aplicação** | `POST` + HTTPS + CSRF token + *rate limiting* + CAPTCHA adaptativo |
| **Rede** | Firewall restritivo + segmentação + SFTP no lugar de FTP + SMBv3 interno |
| **Operação / SOC** | Logs centralizados (SIEM) + Fail2Ban + alertas de força bruta e *spraying* |
