# Auditoria de autenticação FTP com Medusa

## 1. Objetivo

Este laboratório demonstra, em ambiente isolado e autorizado, como avaliar a resistência de autenticação de um serviço FTP utilizando listas pequenas de usuários e senhas com a ferramenta Medusa.

O alvo utilizado no roteiro é a máquina virtual Metasploitable 2. O exercício permite observar a exposição de um serviço, testar credenciais fracas e discutir medidas de mitigação.

## 2. Ambiente

- **Máquina de auditoria:** Kali Linux.
- **Máquina-alvo:** Metasploitable 2.
- **Virtualização:** Oracle VirtualBox.
- **Rede:** Host-only ou rede interna isolada, sem exposição à internet ou a redes de terceiros.
- **Ferramentas:** `ip`, `nmap`, cliente `ftp` e Medusa.

> Execute os testes somente nas máquinas virtuais que você controla e que foram preparadas para o laboratório.

## 3. Preparação e descoberta do alvo

Inicie as duas VMs e identifique o endereço IP da máquina Metasploitable 2. No Kali, consulte as interfaces de rede:

```bash
ip a
```

Com o IP identificado, faça a descoberta do serviço FTP. Substitua `<IP_DO_ALVO>` pelo endereço da VM:

```bash
nmap -sV -p 21 <IP_DO_ALVO>
```

A opção `-sV` tenta identificar a versão do serviço e `-p 21` limita a verificação à porta padrão do FTP.

## 4. Verificação manual do serviço

Tente estabelecer uma conexão com o serviço:

```bash
ftp <IP_DO_ALVO>
```

A conexão confirma que há um serviço FTP respondendo. Isso, por si só, não significa que a autenticação foi concluída.

Encerre o cliente FTP com `quit` caso necessário.

## 5. Criação das wordlists

Crie uma lista pequena de usuários para fins didáticos:

```bash
printf '%s\n' 'user' 'msfadmin' 'admin' 'root' > users.txt
```

Crie uma lista de senhas de laboratório:

```bash
printf '%s\n' '123456' 'password' 'qwerty' 'msfadmin' > pass.txt
```

Confira o conteúdo antes de utilizar:

```bash
cat users.txt
cat pass.txt
```

Os arquivos são salvos no diretório de trabalho atual. Se estiver no diretório pessoal do usuário `kali`, normalmente será `/home/kali`.

## 6. Teste controlado com Medusa

Com o serviço FTP identificado e as listas preparadas, execute o teste apenas contra a VM do laboratório:

```bash
medusa -h <IP_DO_ALVO> -U users.txt -P pass.txt -M ftp -t 6
```

**Parâmetros principais:**

- `-h`: endereço do host-alvo.
- `-U`: arquivo com nomes de usuários.
- `-P`: arquivo com senhas.
- `-M ftp`: seleciona o módulo FTP.
- `-t 6`: define até seis tarefas paralelas.

A ferramenta testa combinações de usuário e senha conforme as listas fornecidas. A quantidade de tentativas e o paralelismo devem ser mantidos baixos em um laboratório.

## 7. Validação

Se o Medusa reportar uma credencial válida, faça uma validação manual, sem presumir sucesso apenas pela saída da ferramenta:

```bash
ftp <IP_DO_ALVO>
```

Informe o usuário e a senha identificados. Uma resposta como `230 Login successful` indica que o servidor aceitou a autenticação.

Registre no relatório se houve credencial válida, qual mensagem foi observada e quais evidências foram capturadas. Não inclua senhas reais ou credenciais de sistemas externos na documentação pública.

## 8. Análise e mitigação

O teste demonstra o risco de senhas fracas ou reutilizadas em serviços expostos. Recomendações:

- Desabilitar FTP simples quando não for necessário; preferir SFTP ou FTPS conforme a arquitetura.
- Exigir senhas fortes, únicas e armazenadas de forma segura.
- Restringir o acesso ao serviço por firewall e segmentação de rede.
- Desabilitar contas padrão, desnecessárias ou compartilhadas.
- Aplicar limitação de tentativas e monitorar falhas de autenticação.
- Registrar e alertar sobre padrões anormais de login.
- Manter o serviço atualizado.

## 9. Evidências e resultados

Adicione capturas de tela em `images/` e descreva o que cada uma demonstra. Preencha esta seção somente com resultados realmente observados:

| Etapa | Resultado observado |
|---|---|
| Descoberta do IP | _Preencher durante o laboratório_ |
| Identificação do FTP | _Preencher com a saída do Nmap_ |
| Teste com Medusa | _Preencher com o resultado real_ |
| Validação manual | _Preencher com a mensagem observada_ |

## 10. Aprendizados

Registre o que foi aprendido sobre descoberta de serviços, autenticação FTP, uso de wordlists, interpretação da saída do Medusa e importância de controles contra tentativas repetidas.
