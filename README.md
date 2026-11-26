# Auditoria de Segurança: Ataques de Força Bruta com Kali Linux e Medusa

## 1. Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático da plataforma DIO, com o objetivo de compreender e executar testes de auditoria de autenticação em um ambiente controlado.

Foram utilizados Kali Linux, Medusa e Metasploitable2 para estudar diferentes técnicas de ataques de força bruta, enumeração de serviços e identificação de credenciais vulneráveis.

O projeto também apresenta medidas de mitigação para reduzir os riscos de acessos não autorizados.

## 2. Objetivos

- Compreender ataques de força bruta, Password Spraying e Credential Stuffing.
- Conhecer e utilizar ferramentas de auditoria disponíveis no Kali Linux.
- Identificar serviços e portas abertas utilizando Nmap.
- Realizar testes controlados de autenticação em FTP, Web e SMB.
- Utilizar o Medusa para testar combinações de usuários e senhas.
- Identificar possíveis vulnerabilidades e propor medidas de mitigação.
- Documentar os procedimentos e resultados técnicos.

## 3. Ambiente utilizado

Os testes foram realizados em máquinas virtuais utilizando Oracle VirtualBox.

| Componente | Configuração |
|---|---|
| Sistema de auditoria | Kali Linux |
| Máquina de testes | Metasploitable2 |
| Aplicação Web | DVWA |
| Virtualização | Oracle VirtualBox |
| Rede | Host-only |
| IP do Kali Linux | 192.168.56.102 |
| IP do Metasploitable2 | 192.168.56.101 |
| Rede local do laboratório | 192.168.56.0/24 |

A rede Host-only foi utilizada para permitir a comunicação entre as máquinas virtuais e o computador hospedeiro, mantendo o laboratório separado da rede externa.

O Metasploitable2 foi utilizado como sistema intencionalmente vulnerável para fins educacionais.

## 4. Principais conceitos estudados

### Brute Force

Técnica que consiste em testar diversas combinações de senhas contra uma conta até encontrar uma credencial válida.

### Password Spraying

Consiste em testar uma ou poucas senhas comuns contra várias contas diferentes.

Diferentemente do Brute Force tradicional, o objetivo é evitar um grande número de tentativas concentradas em uma única conta.

### Credential Stuffing

Utiliza combinações de usuários e senhas previamente expostas em vazamentos para tentar autenticação em outros serviços.

Essa técnica explora principalmente a reutilização de senhas entre diferentes plataformas.

## 5. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional utilizado no laboratório |
| Nmap | Identificação de portas, serviços e versões |
| Medusa | Auditoria de autenticação em serviços de rede |
| enum4linux | Enumeração de informações de sistemas Windows e Samba |
| smbclient | Consulta e acesso a compartilhamentos SMB |
| FTP | Protocolo utilizado no teste de autenticação |
| DVWA | Aplicação Web vulnerável para treinamento |
| Brave DevTools | Inspeção das requisições HTTP do formulário Web |

## 6. Desenvolvimento dos testes

### 6.1. Reconhecimento e enumeração com Nmap

Inicialmente, foi realizada a identificação dos serviços disponíveis no Metasploitable2.

Comando utilizado:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

Descrição dos parâmetros:

- `-sV`: identifica os serviços e tenta determinar suas versões.
- `-p`: define as portas que serão verificadas.
- `21`: FTP.
- `22`: SSH.
- `80`: HTTP.
- `445`: SMB.
- `139`: SMB sobre NetBIOS.

A enumeração permitiu identificar os serviços disponíveis para as etapas seguintes.

**Evidência:** `images/03-enumeracao-nmap.png`

**Resultado detalhado:** preencher com os serviços, portas e versões efetivamente apresentados pelo Nmap.

### 6.2. Teste de autenticação FTP

Foi realizada uma conexão inicial com o serviço FTP:

```bash
ftp 192.168.56.101
```

Em seguida, foram preparadas duas listas de teste:

**users.txt**

```text
user
msfadmin
admin
root
```

**pass.txt**

```text
123456
password
qwerty
msfadmin
```

As listas foram utilizadas no exercício de auditoria de autenticação FTP.

Comando apresentado na aula:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

Descrição:

- `-h`: endereço do alvo.
- `-U`: arquivo de usuários.
- `-P`: arquivo de senhas.
- `-M ftp`: módulo FTP.
- `-t 6`: quantidade de tarefas paralelas.

O conjunto de quatro usuários e quatro senhas representa até 16 combinações possíveis.

**Evidência:** `images/04-teste-ftp.png`

**Resultado:** registrar as combinações efetivamente identificadas pelo Medusa, sem presumir que todas as tentativas foram bem-sucedidas.

### 6.3. Auditoria de autenticação Web com DVWA

Foi utilizada a aplicação DVWA disponível no Metasploitable2:

```text
http://192.168.56.101/dvwa/login.php
```

O navegador Brave foi utilizado para inspecionar as requisições do formulário por meio das ferramentas de desenvolvedor (F12), na aba Network.

Foram observados os campos de autenticação:

- `username`: campo de usuário.
- `password`: campo de senha.
- `Login`: campo associado ao botão de envio.

Durante a demonstração, a professora realizou o acesso manual à aplicação utilizando as credenciais de treinamento `admin` e `password`.

O exercício também demonstrou que os resultados apresentados por ferramentas automatizadas precisam ser confirmados manualmente. Foram observados possíveis resultados positivos do Medusa que não correspondiam necessariamente a autenticações válidas no DVWA.

Essa situação demonstra a importância de analisar as respostas HTTP e evitar falsos positivos na auditoria.

**Evidência:** `images/05-teste-dvwa.png`

### 6.4. Enumeração SMB com enum4linux

Na sequência, foi realizada uma enumeração do serviço SMB.

Comando utilizado:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

O parâmetro `-a` solicita as enumerações simples disponibilizadas pela ferramenta.

O comando `tee` permite visualizar a saída no terminal e salvá-la simultaneamente no arquivo `enum4_output.txt`.

Para consultar o conteúdo salvo:

```bash
less -R enum4_output.txt
```

Durante a análise foram observadas informações relacionadas a RIDs e identificadores de contas do sistema.

A enumeração SMB pode revelar informações como:

- Usuários.
- Grupos.
- Compartilhamentos de rede.
- Identificadores relativos (RIDs).
- Informações do sistema.
- Políticas de senha, quando disponíveis.

O arquivo de saída foi preservado para consulta e documentação.

**Evidências:**
- `images/06-enumeracao-smb.png`
- `resultados/enum4_output.txt`

### 6.5. Password Spraying e auditoria SMB com Medusa

Após a enumeração, foram preparadas as listas de usuários e senhas para o exercício de autenticação SMB.

Foram utilizados os arquivos:

- `smb_users.txt`: usuários identificados durante a enumeração.
- `senhas_spray.txt`: conjunto de senhas de teste.

Comando apresentado na aula:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

O módulo `smbnt` é utilizado para testes de autenticação SMB/NTLM.

Durante o exercício, o Medusa apresentou resultados identificados como `FOUND`, indicando uma possível combinação válida de usuário e senha.

**Importante:** o resultado da ferramenta deve ser analisado em conjunto com uma confirmação de autenticação no serviço correspondente.

**Evidência:** `images/07-medusa-smb.png`

### 6.6. Consulta aos compartilhamentos SMB com smbclient

Após a etapa de enumeração e autenticação, foi utilizado o smbclient para consultar os compartilhamentos disponibilizados pelo servidor.

Comando utilizado:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

O parâmetro `-L` solicita a listagem dos compartilhamentos disponíveis no servidor.

Essa etapa permite verificar quais recursos de rede podem ser apresentados pelo serviço SMB.

**Resultado:** preencher com os compartilhamentos efetivamente exibidos durante o exercício.

**Evidência:** `images/08-smbclient.png`

## 7. Considerações sobre o uso de Inteligência Artificial

Durante a aula também foi discutido o potencial da Inteligência Artificial na automação de ataques de autenticação.

A IA pode ser utilizada de maneira abusiva para analisar informações expostas, identificar padrões e auxiliar na criação de tentativas mais direcionadas.

Entre os fatores que podem aumentar os riscos estão:

- Reutilização de senhas.
- Informações pessoais publicamente disponíveis.
- Senhas previsíveis.
- Dados presentes em vazamentos anteriores.
- Padrões de acesso que podem ser explorados por atacantes.

Por outro lado, tecnologias de IA também podem ajudar equipes de segurança a identificar comportamentos suspeitos, detectar padrões anormais de autenticação e priorizar alertas.

O uso dessas tecnologias reforça a necessidade de proteção das credenciais e monitoramento contínuo dos acessos.

## 8. Vulnerabilidades identificadas e medidas de mitigação

Os exercícios demonstraram como serviços com autenticação fraca ou informações excessivamente expostas podem representar riscos à segurança.

Entre as principais medidas de proteção estão:

**Políticas de senhas**

- Utilizar senhas longas e exclusivas.
- Evitar senhas comuns ou previsíveis.
- Não reutilizar a mesma senha em serviços diferentes.
- Utilizar gerenciadores de senhas.

**Autenticação**

- Implementar autenticação multifator (MFA).
- Monitorar tentativas de autenticação malsucedidas.
- Aplicar limitação de tentativas e mecanismos de atraso.
- Detectar tentativas distribuídas entre várias contas.

**Segurança SMB**

- Desabilitar protocolos SMB antigos e inseguros quando não forem necessários.
- Restringir o acesso aos compartilhamentos.
- Aplicar permissões seguindo o princípio do menor privilégio.
- Desabilitar acessos anônimos desnecessários.
- Monitorar conexões e autenticações no serviço.

**Monitoramento**

- Registrar eventos de autenticação.
- Investigar padrões anormais de acesso.
- Detectar tentativas repetidas em várias contas.
- Monitorar origens, horários e dispositivos de acesso.

## 9. Conclusão

O desenvolvimento deste laboratório permitiu compreender, na prática, como funcionam diferentes técnicas de ataques contra mecanismos de autenticação.

A utilização do Nmap possibilitou identificar serviços disponíveis, enquanto o enum4linux auxiliou na obtenção de informações sobre o ambiente SMB.

Com o Medusa, foi possível acompanhar testes de autenticação em serviços FTP e SMB, além de estudar os desafios de interpretação dos resultados em aplicações Web.

O projeto também demonstrou a importância da confirmação manual dos resultados, da documentação técnica e da aplicação de medidas preventivas.

A atividade reforçou que a segurança não depende apenas de senhas fortes, mas também de políticas de autenticação, controle de acesso, monitoramento e conscientização dos usuários.

## 10. Escopo e responsabilidade

Todos os testes descritos neste projeto foram desenvolvidos em um ambiente virtualizado de laboratório, utilizando máquinas intencionalmente vulneráveis para fins educacionais.

O laboratório foi configurado em rede Host-only, sem autorização para testar sistemas externos ou serviços de terceiros.

As ferramentas e técnicas apresentadas devem ser utilizadas somente em ambientes próprios ou mediante autorização expressa.

## 11. Referências

- [Kali Linux – Documentação de ferramentas](https://www.kali.org/tools/)
- [Nmap – Guia de Referência](https://nmap.org/book/man.html)
- [Medusa – Documentação oficial](https://jmk-foofus.github.io/medusa/medusa.html)
- [enum4linux – Documentação do Kali Linux](https://www.kali.org/tools/enum4linux/)
- [DVWA – Repositório oficial](https://github.com/digininja/DVWA)
- [Metasploitable 2 – SourceForge](https://sourceforge.net/projects/metasploitable/)

---

**Projeto desenvolvido para fins educacionais como parte do desafio de Cybersecurity da DIO.**
