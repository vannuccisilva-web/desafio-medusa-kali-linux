# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto prático desenvolvido para o desafio da DIO, com o objetivo de compreender como ataques de força bruta e *password spraying* funcionam em diferentes serviços, utilizando o Kali Linux e a ferramenta Medusa em um ambiente controlado e isolado.

> **Aviso:** todos os testes foram realizados em laboratório, em máquinas virtuais próprias e rede interna (*host-only*). Nenhum sistema real ou de terceiros foi acessado. As técnicas descritas aqui têm finalidade exclusivamente educacional e de auditoria de segurança autorizada.

## Objetivos de aprendizagem

- Compreender ataques de força bruta em diferentes serviços (FTP, Web e SMB);
- Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente controlado;
- Documentar processos técnicos de forma clara e estruturada;
- Reconhecer vulnerabilidades comuns e propor medidas de mitigação;
- Utilizar o GitHub como portfólio técnico para compartilhar documentação e evidências.

## Ambiente utilizado

| Item | Descrição |
|---|---|
| Máquina atacante | Kali Linux (máquina virtual no VirtualBox) |
| Máquina alvo | Metasploitable 2 (máquina virtual no VirtualBox) |
| Aplicação web vulnerável | DVWA — Damn Vulnerable Web Application |
| Rede | Interna / *host-only*, isolada da rede real |
| IP do alvo no meu laboratório | `192.168.56.101` |
| Ferramentas | Medusa, Nmap, enum4linux |

## Estrutura do repositório

```text
.
├── README.md
├── wordlists/
│   ├── usuarios.txt
│   └── senhas.txt
└── images/
    └── (capturas de tela dos testes)
```

## Wordlists utilizadas

Foram criadas listas simples, apenas para fins didáticos:

**`wordlists/usuarios.txt`**
```text
user
msfadmin
service
admin
```

**`wordlists/senhas.txt`**
```text
password
123456
Welcome123
msfadmin
```

No Kali, elas podem ser criadas com:

```bash
echo -e "user\nmsfadmin\nservice\nadmin" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

## Etapa 1 — Reconhecimento do alvo

Antes dos testes, os serviços ativos no alvo foram identificados com o Nmap:

```bash
nmap -sV 192.168.56.101
```

**Resultado obtido:** o alvo respondeu ao ping (3 pacotes enviados, 3 recebidos, 0% de perda) e o Nmap identificou 23 portas TCP abertas em 12,25 segundos. Entre os serviços encontrados estão FTP na porta 21 (vsftpd 2.3.4) e também na 2121 (ProFTPD 1.3.1), SSH na 22, Telnet na 23, HTTP na 80 (Apache httpd 2.2.8) e na 8180 (Apache Tomcat/Coyote JSP engine 1.1), SMB nas portas 139 e 445 (Samba smbd 3.X – 4.X, workgroup WORKGROUP), MySQL na 3306 e PostgreSQL na 5432. São versões antigas, típicas de um ambiente intencionalmente vulnerável.

![Reconhecimento com Nmap](imagens/images/01-nmap.jpg)

![Continuação do resultado do Nmap](imagens/images/01b-nmap.jpg)

## Etapa 2 — Força bruta em FTP

Com o serviço FTP identificado, foi executado um teste de força bruta com o módulo `ftp` do Medusa:

```bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp
```

- `-h`: endereço do alvo;
- `-U`: arquivo com a lista de usuários;
- `-P`: arquivo com a lista de senhas;
- `-M ftp`: módulo do serviço testado.

**Resultado obtido:** após testar as 16 combinações (4 usuários x 4 senhas), o Medusa encontrou uma credencial válida: `ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]`. Ou seja, o usuário `msfadmin` usa como senha o próprio nome de usuário, uma credencial fraca e previsível. Os demais usuários testados (`user`, `service` e `admin`) não tiveram nenhuma senha da lista aceita.

![Teste de força bruta em FTP](imagens/images/02-ftp-medusa.jpg)

![Continuação do teste em FTP](imagens/images/02b-ftp-medusa.jpg)

## Etapa 3 — Automação de tentativas em formulário web (DVWA)

Neste cenário, o alvo foi o formulário de login do DVWA, uma aplicação web intencionalmente vulnerável, usada apenas para estudo. O teste automatiza o envio de combinações de usuário e senha ao formulário, observando a resposta de falha de login para identificar uma tentativa bem-sucedida.

```bash
medusa -h 192.168.56.101 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M web-form \
  -m FORM:/dvwa/login.php \
  -m DENY-SIGNAL:"Login failed" \
  -m FORM-DATA:"post?username=^USER^&password=^PASS^&Login=Login"
```

> O caminho do formulário e os nomes dos campos podem variar conforme a instalação do DVWA. Ajuste conforme o seu ambiente e confira as opções do módulo com `medusa -M web-form -q`.

Antes do teste, o endereço do formulário foi confirmado no navegador do Kali (`http://192.168.56.101/dvwa/login.php`) e a mensagem exibida em uma tentativa com senha errada foi **"Login failed"**, que é o sinal usado pelo Medusa (`DENY-SIGNAL`) para reconhecer uma tentativa recusada.

![Tela de login do DVWA](imagens/images/03-dvwa-login.jpg)

![Mensagem de falha de login do DVWA](imagens/images/03b-dvwa-login-failed.jpg)

**Resultado obtido até aqui:** o módulo `web-form` do Medusa parou na primeira tentativa porque o DVWA responde ao envio do formulário com um redirecionamento HTTP 302, que esse módulo não trata. Como o desafio permite adaptar as ferramentas, o cenário web foi continuado com o Hydra, que lida com esse redirecionamento. Na primeira execução do Hydra, nenhum acesso foi encontrado; ao investigar com `curl`, foi identificado que o símbolo `&` dos campos do formulário estava sendo alterado para `6` ao colar o comando no terminal da máquina virtual, ou seja, o servidor recebia os campos errados. O login manual com o usuário `admin` e a senha padrão `password` foi confirmado no navegador, abrindo a página inicial do DVWA, o que mostra que a credencial fraca existe e que a falha estava na montagem do comando, não no alvo. Contornando o problema do símbolo, o Hydra foi executado novamente e encontrou a credencial: `login: admin  password: password`, com o resumo `1 valid password found` após 16 tentativas. Isso confirma, de forma automatizada, que o DVWA aceita a credencial padrão `admin` / `password`, uma senha presente em qualquer wordlist básica.

![Erro do Medusa diante do redirecionamento 302 do DVWA](imagens/images/03c-dvwa-medusa-erro302.jpg)

![Validação manual do login no DVWA](imagens/images/03d-dvwa-logado.jpg)

![Hydra encontrando a credencial do DVWA](imagens/images/03e-dvwa-hydra.jpg)

## Etapa 4 — Password spraying em SMB com enumeração de usuários

Primeiro, os usuários e grupos do alvo foram enumerados com o enum4linux:

```bash
enum4linux 192.168.56.101 > enum4_output.txt
```

A enumeração revelou, sem precisar de senha, o workgroup `WORKGROUP`, que o servidor aceita sessões nulas (usuário e senha vazios) e a lista de contas do sistema, incluindo `user`, `msfadmin` e `service`. Também foram identificados os compartilhamentos `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`; o compartilhamento `tmp` permitiu mapeamento e listagem sem autenticação.

![Usuários enumerados com enum4linux](imagens/images/04a-enum4linux-usuarios.jpg)

![Compartilhamentos enumerados com enum4linux](imagens/images/04b-enum4linux-compartilhamentos.jpg)

Com base nos usuários enumerados, foi realizado um *password spraying*: poucas senhas comuns testadas contra alguns usuários, em vez de muitas senhas contra um único usuário. Essa abordagem reduz o risco de bloqueio de conta e simula uma técnica comum em ataques reais.

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

- `-M smbnt`: módulo SMB;
- `-t` e `-T`: quantidade de tentativas em paralelo.

**Resultado obtido:** o Medusa encontrou uma credencial válida: `ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]`. É a mesma credencial fraca encontrada no FTP, o que mostra também o risco de reutilização da mesma senha em vários serviços. Os usuários `user`, `service` e `admin` não tiveram nenhuma senha da lista aceita no SMB.

![Password spraying em SMB](imagens/images/04c-smb-medusa.jpg)

![Continuação do password spraying em SMB](imagens/images/04d-smb-medusa.jpg)

## Validação dos acessos

Quando uma credencial válida foi encontrada, o acesso foi confirmado manualmente no serviço correspondente, apenas dentro do laboratório, para validar o resultado antes de registrá-lo como evidência.

- **FTP:** a credencial `msfadmin` / `msfadmin` encontrada pelo Medusa foi validada manualmente com o cliente `ftp`. O servidor respondeu `230 Login successful.` e o comando `ls` listou o diretório `vulnerable`, confirmando o acesso.

![Validação manual do acesso FTP](imagens/images/02c-validacao-ftp.jpg)

- **DVWA:** o login manual com `admin` / `password` abriu a página inicial do DVWA, confirmando o uso da credencial padrão da aplicação.
- **SMB:** o próprio Medusa confirmou o acesso ao compartilhamento administrativo, com a mensagem `ADMIN$ - Access Allowed` para `msfadmin` / `msfadmin`.

## Vulnerabilidades observadas e medidas de mitigação

| Vulnerabilidade | Mitigação recomendada |
|---|---|
| Senhas fracas, padrão ou reutilizadas | Política de senhas fortes, troca de credenciais padrão e autenticação multifator (MFA) |
| Ausência de bloqueio após tentativas repetidas | Bloqueio temporário de conta (*account lockout*) e limitação de taxa (*rate limiting*) |
| Serviços antigos e sem atualização (ex.: SMB antigo) | Atualizar sistemas e serviços, desativar protocolos obsoletos |
| Enumeração de usuários exposta | Restringir sessões anônimas e revisar permissões de compartilhamentos |
| Formulário de login sem proteção contra automação | CAPTCHA, MFA, monitoramento de tentativas e alertas |
| FTP sem criptografia | Migrar para SFTP/FTPS e desativar acessos desnecessários |

## Conclusão e aprendizados

O aprendizado foi de bom conhecimento. Na prática, foi possível ver como senhas fracas e padrão, como `msfadmin` e `password`, são encontradas em poucos segundos com listas pequenas, e como a mesma credencial reutilizada abre mais de um serviço. Também ficou claro que documentar cada etapa, inclusive os erros encontrados no caminho, faz parte do trabalho de segurança.

## Referências

- Kali Linux — site oficial: https://www.kali.org
- DVWA — Damn Vulnerable Web Application: https://github.com/digininja/DVWA
- Medusa — documentação: https://github.com/jmk-foofus/medusa
- Nmap — manual oficial: https://nmap.org/book/man.html
