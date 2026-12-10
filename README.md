# 🛡️ Estudo Técnico: Ataques de Força Bruta, Ferramenta Medusa e Estratégias de Mitigação

Esse Repositório tem a finalidade parte da atividade prática desenvolvida durante a jornada no bootcamp **Cibersegurança do Zero à Prática** da **Digital Innovation One (DIO)**

---

## 📌1. Fundamentos dos Ataques de Credenciais
Antes de analisar a ferramenta, é fundamental diferenciar as três principais abordagens utilizadas em auditorias de autenticação:

* **Força Bruta Tradicional (Brute Force):** Consiste na tentativa exaustiva de todas as combinações possíveis de caracteres até encontrar a senha correta de um usuário específico. É eficaz contra senhas curtas, mas inviável computacionalmente contra senhas longas e complexas.
* **Ataque de Dicionário (Dictionary Attack):** Utiliza listas pré-compiladas (wordlists) contendo palavras comuns, senhas vazadas anteriormente e padrões previsíveis (ex.: 123456, admin). Reduz drasticamente o tempo de execução em comparação à força bruta pura.
* **Password Spraying:** Técnica em que o atacante testa uma única senha comum contra uma grande lista de usuários simultaneamente. O objetivo é contornar políticas de bloqueio de conta (Account Lockout), pois cada usuário recebe apenas uma tentativa de login por vez.

---

## 🛠️ 2. Anatomia da Ferramenta Medusa

O **Medusa** é uma ferramenta de auditoria de login paralela, modular e de linha de comando, nativa no **Kali Linux**. Sua eficiência está na capacidade de testar múltiplos usuários, hosts ou senhas de forma simultânea (*multithreading*).

### Principais Parâmetros (Flags)

| Parâmetro | Descrição | Exemplo de Uso |
| :--- | :--- | :--- |
| `-h` | Define o endereço IP ou domínio do alvo único. | `-h 172.16.123.1` |
| `-u` / `-U` | Define um usuário único (`-u`) ou um arquivo de wordlist de usuários (`-U`). | `-U wordlists/usuarios.txt` |
| `-p` / `-P` | Define uma senha única (`-p`) ou um arquivo de wordlist de senhas (`-P`). | `-P wordlists/senhas.txt` |
| `-M` | Especifica o módulo do serviço/protocolo a ser auditado. | `-M ftp`, `-M http`, `-M smbnt` |
| `-t` | Define o número de *threads* (conexões simultâneas) para acelerar o teste. | `-t 4` |
| `-m` | Passa parâmetros específicos exigidos por determinados módulos (como formulários HTTP). | `-m DIR:/login.php` |

---

## 🔍 3. Análise Técnica Sobre o Cenário de Ataque

### Enumeração e Password Spraying em SMB
* **Vetores de Vulnerabilidade:** O protocolo SMB (portas `139/TCP` e `445/TCP`) é amplamente utilizado em redes internas para compartilhamento de arquivos e impressoras. Configurações permissivas permitem a enumeração prévia de contas válidas do sistema (via ferramentas como `enum4linux`), expondo nomes de usuários reais.
* **Dinâmica do Ataque:** Com a lista de usuários válidos em mãos, aplica-se o *Password Spraying*, testando uma senha padrão ou fraca contra todos os usuários enumerados utilizando o módulo `smbnt`.
* **Sintaxe de Referência:**
  ```bash
  medusa -h 172.16.123.1 -U wordlists/usuarios.txt -p SenhaPadrao123 -M smbnt
  ```

---

# 🛡️ 4. Medidas de Mitigação e Defesa (Blue Team)
A compreensão ofensiva desses vetores permite implementar camadas eficazes de proteção em ambientes reais:

* **Autenticação Multifator (MFA):** Principal barreira contra ataques de credenciais. Mesmo que o atacante descubra a senha correta via força bruta ou vazamento, o acesso é bloqueado sem o segundo fator (token, aplicativo autenticador ou biometria).
* **Bloqueio Dinâmico de IP (IPS / Fail2Ban):** Implementação de ferramentas como o Fail2Ban em servidores Linux, que monitoram logs de autenticação (FTP, SSH, HTTP) e bloqueiam temporariamente no firewall endereços IP que excedem um limite de falhas em curto intervalo.
* **Políticas de Bloqueio de Conta (Account Lockout):** Configurar o sistema para suspender temporariamente uma conta após um número reduzido de tentativas incorretas (ex.: 5 tentativas em 15 minutos), mitigando ataques de dicionário direcionados.
Rate Limiting e CAPTCHA em Aplicações Web: Limitar a quantidade de requisições por segundo vindas de um mesmo IP e exigir desafios CAPTCHA após falhas consecutivas de login.
* **Substituição de Protocolos Inseguros e Hardening:** Substituir FTP por SFTP (SSH File Transfer Protocol) ou FTPS para garantir criptografia em trânsito.
Desabilitar versões obsoletas do SMB (como SMBv1) e restringir a enumeração anônima de usuários.
* **Aplicar políticas de senhas fortes** (mínimo de 12 caracteres, combinando letras, números e símbolos) e bloquear o uso de senhas presentes em listas públicas de vazamentos.
---

## 💡 Naprática

### 1. Ataque no serviço FTP
* **O que é:** O FTP serve para transferir arquivos, mas é um protocolo antigo que não criptografa as senhas.
* **Comando estudado:**
  ```bash
  medusa -h 172.16.123.1 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
  ```

* admin
* msfadmin
* operador 
* visitante

---

* mudar123
* 123456789
* msfadmin
* acesso123



medusa -h 192.168.56.101 -u admin -P wordlists/senhas.txt -M http -m DIR:/dvwa/vulnerabilities/brute/ -m FORM:"username=&password=&Login=Login" -m DENY-SIGNAL:"Username and/or password incorrect." -m COOKIE:"PHPSESSID=exemplo_cookie; security=low"


```
medusa -h 172.16.123.1 -U wordlists/usuarios.txt -p msfadmin -M smbnt
```
---

