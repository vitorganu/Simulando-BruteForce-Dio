# Password Spraying em SMB com Medusa

## 1. Objetivo

Este laboratório apresenta um exercício controlado de enumeração de usuários e avaliação de senhas fracas em um serviço SMB, utilizando Metasploitable 2, `enum4linux`, Medusa e `smbclient`.

No password spraying, uma senha por vez é testada contra vários usuários. A abordagem é diferente de testar muitas senhas em uma única conta e pode ajudar a demonstrar por que senhas comuns representam risco para organizações.

## 2. Ambiente

- **Máquina de auditoria:** Kali Linux.
- **Máquina-alvo:** Metasploitable 2.
- **Ferramentas:** `enum4linux`, Medusa e `smbclient`.
- **Rede:** VirtualBox em rede isolada/Host-only.

> Realize a atividade apenas em máquinas virtuais próprias ou com autorização explícita. Não enumere usuários nem teste senhas em redes de terceiros.

## 3. Enumeração de informações SMB

Identifique o IP da VM-alvo e execute a enumeração:

```bash
enum4linux -a <IP_DO_ALVO> | tee enum4_output.txt
```

O comando solicita diversas informações SMB e salva a saída no arquivo `enum4_output.txt`. A quantidade de dados obtidos depende da configuração do serviço e das permissões disponíveis.

Para consultar o arquivo:

```bash
less enum4_output.txt
```

Procure os nomes de usuários que foram realmente identificados. A enumeração pode não retornar todos os usuários existentes.

## 4. Criação da lista de usuários

Monte uma lista com os usuários encontrados no ambiente de laboratório. Exemplo:

```bash
printf '%s\n' 'user' 'msfadmin' 'service' > smb_users.txt
```

Confira os registros:

```bash
cat smb_users.txt
```

Substitua os exemplos pelos nomes confirmados na enumeração. Evite inventar usuários e registre a origem da lista.

## 5. Estratégia de password spraying

No password spraying, escolhe-se uma senha candidata e testa-se essa mesma senha em diferentes contas. Para manter a lógica da técnica, crie um arquivo com uma única senha por rodada:

```bash
printf '%s\n' 'Welcome123' > senha_atual.txt
```

A senha é apenas um exemplo para o laboratório. Uma rodada pode ser executada com:

```bash
medusa -h <IP_DO_ALVO> -U smb_users.txt -P senha_atual.txt -M smbnt -t 2
```

**Parâmetros:**

- `-h`: IP da máquina-alvo.
- `-U`: lista de usuários.
- `-P`: arquivo contendo a senha candidata da rodada.
- `-M smbnt`: módulo SMB/NTLM do Medusa.
- `-t 2`: limita a execução paralela.

Repita o processo apenas com autorização e respeitando os limites do laboratório. A documentação deve deixar claro quantas senhas foram testadas e em quantas rodadas.

> O comando anotado originalmente no material utilizava um arquivo com várias senhas (`senhas_spray.txt`). Isso pode testar múltiplas combinações de usuário e senha e não representa, de forma estrita, uma rodada de password spraying. Para demonstrar a técnica corretamente, use uma senha por rodada.

## 6. Validação com smbclient

Se o Medusa indicar uma possível autenticação válida, valide no serviço SMB. Exemplo:

```bash
smbclient -L //<IP_DO_ALVO> -U msfadmin
```

O `smbclient` solicitará a senha. Substitua `msfadmin` pelo usuário efetivamente identificado. Observe se o servidor lista os compartilhamentos ou retorna uma mensagem de erro.

A validação deve ser feita manualmente e documentada. Não exponha credenciais em capturas de tela ou no repositório.

## 7. Análise e mitigação

Medidas que reduzem o risco de password spraying:

- exigir senhas longas, únicas e não previsíveis;
- bloquear ou restringir senhas comuns e comprometidas;
- habilitar MFA nos serviços que suportam o recurso;
- monitorar falhas distribuídas entre várias contas;
- aplicar políticas de bloqueio e limitação com cuidado para evitar negação de serviço;
- desabilitar contas padrão, inativas ou desnecessárias;
- restringir SMB por firewall e segmentação de rede;
- manter sistemas e serviços atualizados;
- centralizar logs e criar alertas para padrões anormais de autenticação.

## 8. Evidências e resultados

Preencha esta tabela com os resultados reais do laboratório:

| Etapa | Resultado observado |
|---|---|
| Enumeração SMB | _Preencher_ |
| Usuários identificados | _Preencher sem incluir dados sensíveis_ |
| Quantidade de rodadas | _Preencher_ |
| Resultado do Medusa | _Preencher_ |
| Validação com smbclient | _Preencher_ |

## 9. Aprendizados

Registre o que foi aprendido sobre enumeração SMB, identificação de usuários, diferença entre força bruta tradicional e password spraying, validação de autenticação e controles de defesa.
