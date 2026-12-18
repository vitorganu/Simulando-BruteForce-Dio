# Auditoria de autenticação em formulário web com Medusa e DVWA

## 1. Objetivo

Este roteiro documenta um teste controlado de autenticação em formulário web utilizando a aplicação vulnerável DVWA (Damn Vulnerable Web Application) e o módulo HTTP do Medusa.

O foco é compreender como identificar os parâmetros enviados pelo formulário, preparar listas de teste e interpretar a resposta da aplicação. O exercício deve ocorrer exclusivamente em uma instância DVWA local e isolada.

## 2. Ambiente

- **Máquina de auditoria:** Kali Linux.
- **Aplicação-alvo:** DVWA, instalada em ambiente de laboratório.
- **Ferramenta:** Medusa.
- **Navegador:** qualquer navegador com ferramentas de desenvolvedor.
- **Rede:** ambiente local/isolado, sem atingir sites públicos.

> Não execute testes de força bruta em páginas reais, contas de terceiros ou serviços sem autorização expressa.

## 3. Inspeção do formulário

Abra a página de login do DVWA no navegador. Abra as ferramentas de desenvolvedor (geralmente `F12` ou `Fn + F12`) e selecione a aba **Network/Rede**.

Faça uma tentativa manual de login com dados de teste e selecione a requisição correspondente. Na seção **Request/Payload** ou equivalente, observe:

- o caminho da página que recebeu a requisição;
- o método HTTP utilizado;
- os nomes dos campos enviados;
- o valor do botão de envio, se fizer parte da requisição;
- a mensagem ou resposta apresentada quando o login falha.

Os nomes e valores podem variar conforme a versão e a configuração do DVWA. Não copie parâmetros de outra aplicação: utilize os que foram efetivamente observados no seu laboratório.

## 4. Criação das wordlists

Crie arquivos pequenos para o exercício:

```bash
printf '%s\n' 'admin' 'user' 'msfadmin' > users.txt
printf '%s\n' '123456' 'password' 'qwerty' 'msfadmin' > pass.txt
```

Confira o conteúdo:

```bash
cat users.txt
cat pass.txt
```

As listas acima são exemplos didáticos. Ajuste os nomes ao cenário local e não utilize senhas pessoais ou credenciais reais.

## 5. Teste com Medusa

O módulo HTTP do Medusa precisa receber os parâmetros corretos da requisição. O exemplo abaixo é um modelo: confirme caminho, campos e texto de falha na sua versão do DVWA antes de executar.

```bash
medusa -h <IP_DO_DVWA> -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 2
```

**Parâmetros utilizados:**

- `-h`: endereço da instância DVWA.
- `-U` e `-P`: arquivos de usuários e senhas.
- `-M http`: seleciona o módulo HTTP.
- `PAGE`: caminho do endpoint que recebe o formulário.
- `FORM`: estrutura dos campos enviados; `^USER^` e `^PASS^` são marcadores substituídos pelo Medusa.
- `FAIL`: texto usado como indicador de falha, que deve corresponder à resposta real observada.
- `-t 2`: limita o paralelismo a duas tarefas.

**Importante:** esse exemplo pode precisar de ajustes. Alguns formulários utilizam tokens CSRF, cookies de sessão, parâmetros adicionais ou mensagens diferentes. Se a aplicação exigir esses mecanismos, a requisição não será reproduzida corretamente apenas com os campos ilustrados. Documente a limitação em vez de afirmar que o teste funcionou.

## 6. Validação

Quando a ferramenta indicar uma possível credencial válida, retorne ao formulário DVWA e tente autenticar manualmente com os dados encontrados. Confirme se a aplicação realmente abriu a sessão esperada.

Registre a resposta observada e inclua uma captura de tela, ocultando qualquer informação sensível. Uma indicação do Medusa deve ser tratada como resultado a validar, não como prova isolada.

## 7. Análise e mitigação

Controles que ajudam a reduzir o risco de ataques automatizados a formulários:

- limitar tentativas de autenticação e aplicar atrasos progressivos;
- implementar bloqueio temporário ou mecanismos adaptativos contra abuso;
- utilizar MFA quando possível;
- armazenar senhas com algoritmos apropriados de hash e salt;
- monitorar tentativas falhas e padrões distribuídos;
- proteger sessões e validar tokens CSRF;
- utilizar HTTPS;
- evitar mensagens de erro que revelem se o usuário existe;
- adotar políticas de senhas fortes e impedir senhas conhecidamente comprometidas.

CAPTCHA pode ser uma camada adicional, mas não deve ser considerado a única defesa.

## 8. Evidências e resultados

Preencha com o que foi efetivamente observado:

| Item | Resultado observado |
|---|---|
| Caminho do formulário | _Preencher_ |
| Método HTTP | _Preencher_ |
| Campos enviados | _Preencher_ |
| Indicador de falha | _Preencher_ |
| Resultado do Medusa | _Preencher_ |
| Validação manual | _Preencher_ |

## 9. Aprendizados

Descreva como a inspeção da requisição ajudou a compreender a comunicação entre navegador e servidor, quais parâmetros foram necessários e quais limitações foram encontradas durante a simulação.
