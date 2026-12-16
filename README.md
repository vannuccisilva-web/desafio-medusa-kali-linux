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
| IP do alvo no meu laboratório | `192.168.56.102` |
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
nmap -sV 192.168.56.102
```

**Resultado obtido:** `[descrever os serviços e portas encontrados, ex.: FTP na porta 21, SMB nas portas 139/445, HTTP na porta 80]`

![Reconhecimento com Nmap](images/01-nmap.png)

## Etapa 2 — Força bruta em FTP

Com o serviço FTP identificado, foi executado um teste de força bruta com o módulo `ftp` do Medusa:

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp
```

- `-h`: endereço do alvo;
- `-U`: arquivo com a lista de usuários;
- `-P`: arquivo com a lista de senhas;
- `-M ftp`: módulo do serviço testado.

**Resultado obtido:** `[preencher com o que apareceu no seu terminal; se uma credencial foi encontrada, o Medusa mostra uma linha ACCOUNT FOUND]`

![Teste de força bruta em FTP](images/02-ftp-medusa.png)

## Etapa 3 — Automação de tentativas em formulário web (DVWA)

Neste cenário, o alvo foi o formulário de login do DVWA, uma aplicação web intencionalmente vulnerável, usada apenas para estudo. O teste automatiza o envio de combinações de usuário e senha ao formulário, observando a resposta de falha de login para identificar uma tentativa bem-sucedida.

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M web-form \
  -m FORM:/dvwa/login.php \
  -m DENY-SIGNAL:"Login failed" \
  -m FORM-DATA:"post?username=^USER^&password=^PASS^&Login=Login"
```

> O caminho do formulário e os nomes dos campos podem variar conforme a instalação do DVWA. Ajuste conforme o seu ambiente e confira as opções do módulo com `medusa -M web-form -q`.

**Resultado obtido:** `[preencher com o resultado do seu teste]`

![Teste no formulário do DVWA](images/03-dvwa-medusa.png)

## Etapa 4 — Password spraying em SMB com enumeração de usuários

Primeiro, os usuários e grupos do alvo foram enumerados com o enum4linux:

```bash
enum4linux 192.168.56.102 > enum4_output.txt
```

A saída listou usuários e grupos do Metasploitable (identificados pelos seus SIDs). Na seção de impressoras, nenhum item foi retornado (`No printers returned`).

Com base nos usuários enumerados, foi realizado um *password spraying*: poucas senhas comuns testadas contra alguns usuários, em vez de muitas senhas contra um único usuário. Essa abordagem reduz o risco de bloqueio de conta e simula uma técnica comum em ataques reais.

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

- `-M smbnt`: módulo SMB;
- `-t` e `-T`: quantidade de tentativas em paralelo.

**Resultado obtido:** `[preencher com o resultado do seu teste; credenciais válidas aparecem como ACCOUNT FOUND]`

![Password spraying em SMB](images/04-smb-medusa.png)

## Validação dos acessos

Quando uma credencial válida foi encontrada, o acesso foi confirmado manualmente no serviço correspondente, apenas dentro do laboratório, para validar o resultado antes de registrá-lo como evidência.

`[descrever como você validou cada acesso encontrado]`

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

`[escrever com suas palavras o que você aprendeu: por exemplo, como senhas fracas facilitam o acesso indevido, a diferença entre força bruta e password spraying, e a importância de documentar cada etapa do teste]`

## Referências

- Kali Linux — site oficial: https://www.kali.org
- DVWA — Damn Vulnerable Web Application: https://github.com/digininja/DVWA
- Medusa — documentação: https://github.com/jmk-foofus/medusa
- Nmap — manual oficial: https://nmap.org/book/man.html
