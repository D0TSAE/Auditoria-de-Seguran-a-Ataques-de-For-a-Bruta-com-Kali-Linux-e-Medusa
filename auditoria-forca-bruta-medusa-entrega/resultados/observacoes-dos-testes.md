# Registro das observações do laboratório

Este documento separa o que foi observado do que não foi preservado como evidência.

| Atividade | Observação relatada | Evidência textual completa nesta entrega |
|---|---|---|
| Nmap | Foi executada a verificação das portas 21, 22, 80, 445 e 139 do Metasploitable2. | Não |
| FTP | Foi aberta conexão com o serviço e observado o prompt de autenticação. | Não |
| Medusa FTP | O exercício de autenticação FTP foi acompanhado com listas de usuários e senhas. | Não |
| DVWA | Foi inspecionado o formulário pelo Brave DevTools. Na demonstração, o acesso manual foi feito com `admin` / `password`. As mensagens do teste automatizado foram inconsistentes. | Não; há uma captura de tela do DVWA no repositório do autor |
| enum4linux | A enumeração foi executada e a saída visualizada com `less -R`; foram observadas informações de RIDs. | Não; o arquivo original ficou no Kali |
| Medusa SMB | A professora apresentou o comando do módulo `smbnt`; não há saída preservada para comprovar execução e resultado pelo autor. | Não |
| smbclient | A professora apresentou o comando de listagem de compartilhamentos; não há saída preservada para este pacote. | Não |

## Limitações

- Não foram inventados estados de portas, versões, usuários enumerados, combinações encontradas ou nomes de compartilhamentos.
- Os arquivos de wordlist incluídos são reconstruções/exemplos, conforme explicado em `wordlists/LEIA-ME.md`.
- Se o autor recuperar posteriormente as saídas originais do Kali, poderá adicioná-las aqui e atualizar o README com os valores reais.
