# Santander Bootcamp — Cibersegurança do Zero à Prática

> Projeto prático desenvolvido como parte do bootcamp **Santander — Cibersegurança do Zero à Prática**, na plataforma DIO.

## Sobre o projeto

Este repositório reúne anotações, procedimentos e documentação de um laboratório de estudos sobre autenticação e segurança de serviços. Os exercícios utilizam o Kali Linux, a ferramenta Medusa e ambientes intencionalmente vulneráveis, com o objetivo de compreender como tentativas automatizadas de autenticação podem explorar senhas fracas e configurações inadequadas.

A proposta é praticar em um ambiente virtual isolado, registrar os procedimentos realizados, analisar os resultados e relacionar cada cenário a medidas de prevenção.

## Objetivos

- Compreender o funcionamento de testes de força bruta e password spraying.
- Conhecer o uso do Kali Linux e do Medusa em auditorias controladas.
- Identificar serviços e parâmetros de autenticação em ambientes de laboratório.
- Utilizar wordlists pequenas para simulações didáticas.
- Validar resultados e documentar limitações.
- Identificar riscos e propor medidas de mitigação.
- Desenvolver a capacidade de registrar atividades técnicas de forma organizada.

## Ambiente de laboratório

| Componente | Utilização |
|---|---|
| Kali Linux | Máquina utilizada para executar as ferramentas de auditoria |
| Metasploitable 2 | Máquina virtual intencionalmente vulnerável para os testes de serviços |
| DVWA | Aplicação web vulnerável para estudo de autenticação |
| Oracle VirtualBox | Virtualização das máquinas |
| Medusa | Execução de testes controlados de autenticação |
| Nmap | Identificação de serviços e portas |
| enum4linux | Enumeração de informações SMB |
| smbclient | Validação de acesso e consulta a compartilhamentos SMB |
| Navegador | Inspeção das requisições do formulário web |

**Rede:** as máquinas devem permanecer em uma rede isolada (por exemplo, Host-only ou rede interna), sem expor os serviços vulneráveis à internet ou a redes de terceiros.

## Cenários documentados

### 1. Força bruta em FTP

Estudo de identificação do serviço FTP, criação de listas de usuários e senhas de laboratório, execução de teste com o módulo FTP do Medusa e validação manual da autenticação.

📄 [Acessar documentação do teste FTP](Ataque%20em%20FTP/Ataque%20for%C3%A7a%20bruta%20em%20FTP.md)

### 2. Teste de autenticação em formulário web (DVWA)

Inspeção dos parâmetros enviados pelo formulário de login utilizando as ferramentas de desenvolvedor do navegador, preparação de wordlists e estudo da configuração do módulo HTTP do Medusa.

📄 [Acessar documentação do teste Web](Ataque%20em%20Login%20Web/Ataque%20de%20For%C3%A7a%20Bruta%20em%20Login%20Web.md)

### 3. Password Spraying em SMB

Enumeração de informações e usuários SMB com enum4linux, preparação de lista de usuários, execução de rodadas com uma senha candidata por vez e validação com smbclient.

📄 [Acessar documentação do Password Spraying](Ataque%20Password/Ataque%20com%20Password%20Spraying.md)

## Estrutura do repositório

```text
DesafioDio/
├── README.md
├── Ataque em FTP/
│   └── Ataque força bruta em FTP.md
├── Ataque em Login Web/
│   └── Ataque de Força Bruta em Login Web.md
├── Ataque Password/
│   └── Ataque com Password Spraying.md
└── images/
    └── (capturas de tela do laboratório)
```

A pasta `images/` pode ser utilizada para armazenar evidências dos procedimentos. Inclua apenas capturas próprias, sem senhas, tokens, dados pessoais ou informações de sistemas reais.

## Principais aprendizados

Os exercícios permitem observar que serviços e aplicações podem ficar vulneráveis quando aceitam senhas fracas, não limitam tentativas de autenticação ou expõem informações desnecessárias. Também reforçam a importância de compreender a requisição enviada pelo cliente, identificar corretamente os parâmetros e validar qualquer resultado reportado por uma ferramenta.

Outro ponto importante é a diferença entre força bruta tradicional — que testa combinações de credenciais — e password spraying — que testa uma senha candidata em várias contas, normalmente em rodadas separadas.

## Medidas de prevenção estudadas

- Utilizar senhas fortes, únicas e não previsíveis.
- Implementar MFA sempre que possível.
- Aplicar limitação de tentativas e mecanismos de detecção de comportamento anormal.
- Monitorar logs de autenticação e gerar alertas.
- Desabilitar contas padrão e serviços desnecessários.
- Restringir o acesso a serviços por firewall e segmentação de rede.
- Manter sistemas e aplicações atualizados.
- Preferir protocolos seguros, evitando FTP sem criptografia.

## Evidências e resultados

Os resultados devem ser preenchidos com base no que foi efetivamente observado durante a execução. Adicione capturas de tela na pasta `images/` e faça referência a elas nas documentações individuais.

**Importante:** este repositório documenta procedimentos de laboratório. Não considere um teste bem-sucedido sem validar o resultado no serviço correspondente. Se algum cenário não foi concluído, registre a dificuldade e o que foi possível aprender.

## Uso responsável

Todo o conteúdo deste repositório destina-se exclusivamente a fins educacionais e à realização de testes em ambientes próprios, intencionalmente vulneráveis e isolados, ou com autorização explícita do responsável pelo sistema.

Não utilize os comandos, listas ou procedimentos aqui descritos contra endereços IP, contas, redes ou aplicações de terceiros sem autorização. O autor não incentiva o acesso não autorizado.

## Créditos

Desafio proposto no bootcamp **Santander — Cibersegurança do Zero à Prática**, disponibilizado pela **DIO**.

---

Desenvolvido para fins de estudo e construção de portfólio em cibersegurança.
