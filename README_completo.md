# Desafio DIO: Auditoria de Segurança com Kali Linux

**Bootcamp Santander | Digital Innovation One (DIO)**

## 1. Objetivos do projeto

- Compreender ataques de força bruta em diferentes serviços (FTP, Web e SMB).
- Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente controlado.
- Documentar processos técnicos de forma clara e estruturada.
- Reconhecer vulnerabilidades comuns e propor medidas de mitigação.
- Utilizar o GitHub como portfólio técnico para compartilhar documentação e evidências.

## 2. Tecnologias utilizadas

- Kali Linux
- Medusa
- Nmap
- Metasploitable 2
- DVWA (Damn Vulnerable Web Application)
- Oracle VirtualBox

## 3. Ambiente virtualizado

O laboratório foi organizado com os seguintes elementos:

| Componente | Função |
|---|---|
| Kali Linux | Máquina utilizada para reconhecimento, enumeração e auditoria |
| Metasploitable 2 | Máquina vulnerável utilizada como alvo dos testes de rede |
| DVWA | Aplicação web vulnerável utilizada para o cenário de autenticação HTTP |
| Oracle VirtualBox | Plataforma de virtualização |
| Rede Host-only | Comunicação isolada entre as máquinas virtuais |

As máquinas foram configuradas em rede Host-only para manter os testes isolados da rede externa. O DVWA foi executado localmente na própria Kali, portanto seu endereço não deve ser confundido com o IP do Metasploitable.

### Endereços identificados

- **Kali / interface do laboratório:** `192.168.56.101`
- **Metasploitable 2:** `192.168.56.102`
- **DVWA local:** `127.0.0.1` 
## 4. Cenário simulado

O cenário representa uma auditoria em que o responsável possui acesso à rede local do ambiente avaliado. A partir dessa condição, foram realizados reconhecimento, enumeração e testes controlados de autenticação nos serviços FTP, SMB e em uma aplicação web.

Todos os testes descritos neste documento foram realizados em máquinas virtuais próprias, em ambiente isolado e autorizado.

---

## 5. Desenvolvimento do laboratório

### Fase 1 — Preparação do ambiente

As imagens do Kali Linux e do Metasploitable 2 foram obtidas e instaladas no Oracle VirtualBox. As duas máquinas foram configuradas com adaptadores Host-only, permitindo a comunicação entre elas sem expor diretamente o laboratório à rede externa.

O DVWA foi instalado e acessado localmente na Kali.

### Fase 2 — Reconhecimento da rede e identificação do alvo

Foram utilizados os comandos `ip route` e `ip addr` para consultar as interfaces, os endereços atribuídos e as rotas disponíveis na Kali.

A rede do laboratório identificada foi `192.168.56.0/24`. O endereço do Metasploitable 2 foi identificado como `192.168.56.102`.

O Nmap foi utilizado para reconhecer os serviços disponíveis no alvo e identificar portas que mereciam investigação: 

- 21/tcp — FTP (vsftpd 2.3.4)
    
- 22/tcp — SSH (OpenSSH 4.7p1)
    
- 80/tcp — HTTP (Apache 2.2.8)
    
- 139/tcp e 445/tcp — SMB/Samba.

### Fase 3 — Enumeração de serviços

#### 3.1 FTP

Durante o reconhecimento, foi identificada a seguinte exposição:

| Campo | Resultado |
|---|---|
| IP do alvo | `192.168.56.102` |
| Porta | `21/tcp` |
| Estado | Aberta |
| Serviço | FTP |
| Servidor identificado | `vsftpd` |
| Versão identificada | `2.3.4` |

**Análise:** a porta 21 disponibiliza um serviço FTP e, por isso, foi considerada para a etapa de auditoria de autenticação com o Medusa. A identificação da versão também indica a necessidade de verificar se o serviço está atualizado e se há vulnerabilidades conhecidas associadas a essa versão.

**Status do teste de autenticação:** a identificação do serviço está documentada, a tentativa de acesso foi bem sucedida.


#### 3.2 SMB

A enumeração do serviço SMB revelou compartilhamentos acessíveis no alvo. Entre os nomes observados estavam:

- `print`
- `tmp`
- `opt`
- `ipc`
- `admin`

Foi observado acesso a recursos SMB sem solicitação de senha em uma das etapas de enumeração. Em um teste posterior com o Medusa, também foi identificado um acesso válido associado a uma conta do ambiente de laboratório, com acesso ao compartilhamento `admin`.

**Análise:** compartilhamentos acessíveis sem autenticação e permissões excessivas podem permitir a leitura ou exposição de arquivos e informações internas. O resultado demonstra a importância de restringir o acesso anônimo, revisar permissões e limitar o acesso aos compartilhamentos por usuário e grupo.

### Fase 4 — Auditoria de autenticação com Medusa

O Medusa foi utilizado para testar combinações de usuários e senhas em serviços do laboratório. Para os testes, foram criadas wordlists próprias, com dez entradas cada:

- `usuarios.txt`
- `senhas.txt`

As listas continham nomes de usuário e senhas sintéticas, preparadas exclusivamente para o exercício.

#### 4.1 Teste em SMB

Foi realizado um teste de autenticação contra o Metasploitable 2. O resultado indicou uma combinação válida no ambiente e acesso associado ao compartilhamento `admin`.

**Resultado:** autenticação válida identificada no cenário SMB.

**Impacto observado:** uma conta com credenciais descobertas pode permitir acesso a recursos compartilhados, dependendo das permissões atribuídas a ela.

#### 4.2 Teste em aplicação Web — DVWA

O DVWA foi acessado localmente na Kali pelo endereço:

`http://127.0.0.1/dvwa/vulnerabilities/brute/`

O formulário de autenticação da área *Brute Force* utiliza os campos:

- `username`
- `password`
- `Login`

O cenário utiliza requisições HTTP com método GET. O Medusa foi utilizado para testar as credenciais do laboratório contra esse formulário, e foi identificado um resultado de autenticação válido para a conta `admin` no ambiente local do DVWA.

**Resultado:** autenticação válida identificada no cenário Web local.

**Observação técnica:** o DVWA está hospedado na própria Kali (`127.0.0.1`), enquanto o Metasploitable 2 está em `192.168.56.102`. São alvos distintos e os resultados de um não devem ser atribuídos ao outro.

#### 4.3 Teste em FTP

O serviço FTP foi identificado no Metasploitable 2, mas este relatório não registra um resultado confirmado de autenticação pelo Medusa para esse serviço. A etapa deve ser considerada pendente até que haja uma saída de execução que comprove o resultado.

---

## 6. Resultados consolidados

| Serviço / cenário      | Alvo                | Resultado registrado                                                                                  |
| ---------------------- | ------------------- | ----------------------------------------------------------------------------------------------------- |
| Reconhecimento de rede | Rede Host-only      | Rede `192.168.56.0/24` identificada                                                                   |
| FTP                    | `192.168.56.102:21` | Serviço `vsftpd 2.3.4` identificado; autenticação  confirmada neste registro                          |
| SMB                    | `192.168.56.102`    | Compartilhamentos enumerados; acesso sem senha observado; autenticação válida identificada com Medusa |
| Web / DVWA             | `127.0.0.1`         | Teste HTTP realizado; autenticação válida para `admin` identificada                                   |

Os resultados demonstram que serviços expostos, permissões inadequadas e mecanismos de autenticação sem proteção suficiente podem facilitar o acesso não autorizado.

## 7. Vulnerabilidades e medidas de mitigação

| Achado observado no laboratório | Medida de mitigação |
|---|---|
| Serviço FTP exposto | Desativar FTP quando não for necessário; preferir SFTP ou outro protocolo seguro; restringir origem do acesso |
| Versão de serviço identificada como antiga | Manter serviços e sistema operacional atualizados e remover versões vulneráveis |
| Compartilhamentos SMB acessíveis sem senha | Desativar acesso convidado/anônimo e exigir autenticação |
| Permissões amplas em compartilhamentos | Aplicar princípio do menor privilégio e revisar permissões periodicamente |
| Credenciais válidas encontradas por tentativa automatizada | Utilizar senhas fortes e únicas, limitar tentativas, aplicar bloqueio progressivo e monitorar falhas de autenticação |
| Formulário Web suscetível a tentativas repetidas | Implementar limitação de requisições, atraso progressivo, monitoramento, autenticação multifator quando possível e mensagens de erro que não facilitem enumeração |

As medidas acima são recomendações defensivas decorrentes dos cenários simulados; não representam alterações aplicadas automaticamente às máquinas do laboratório.

## 8. Evidências

Para acompanhar este relatório no GitHub, recomenda-se armazenar capturas de tela e saídas de terminal que comprovem cada etapa. As imagens podem ser colocadas em uma pasta `images/`.

Sugestão de evidências:

1. Configuração de rede Host-only no VirtualBox.
2. Saída de `ip addr` e `ip route` na Kali.
3. Resultado do reconhecimento Nmap mostrando o IP e os serviços do Metasploitable.
4. Enumeração dos compartilhamentos SMB.
5. Saída do teste SMB com Medusa, ocultando senhas.
6. Página do DVWA e resultado do teste HTTP com Medusa, ocultando credenciais.
7. Resultado do teste FTP, caso a etapa seja executada e documentada.

**Cuidados:** não publique senhas, cookies de sessão, tokens ou informações pessoais nas capturas. Como se trata de um laboratório didático, utilize apenas credenciais sintéticas.


## 10. Conclusão

O laboratório permitiu praticar o reconhecimento de uma rede virtualizada, a identificação de serviços expostos, a enumeração de compartilhamentos SMB e a auditoria de autenticação com o Medusa em cenários SMB e Web.

Os testes demonstraram, em ambiente controlado, como configurações permissivas e credenciais fracas podem comprometer o acesso a serviços e recursos. Também reforçaram a importância de documentar evidências, delimitar corretamente os alvos e propor medidas de mitigação.

O projeto foi desenvolvido para fins educacionais, em ambiente próprio e isolado, sem autorização ou tentativa de acesso a sistemas de terceiros.

---

