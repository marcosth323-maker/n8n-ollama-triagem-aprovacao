# Central de triagem com IA local (n8n + Ollama)

Projeto de estudo: um fluxo que recebe uma mensagem de suporte, classifica com um modelo local, separa em filas e pede aprovação humana antes de qualquer decisão.

Todos os exemplos são fictícios. Nenhuma senha, chave de API ou dado pessoal faz parte deste repositório.

## O que o fluxo faz

1. Recebe uma mensagem (gatilho manual, por enquanto).
2. Classifica em Pedido, Problema ou Dúvida, com prioridade e resumo, usando o modelo llama3.1:8b rodando no Ollama.
3. Separa a mensagem na fila correspondente.
4. Pausa e mostra um formulário de aprovação: Sim ou Não.
5. Registra a decisão com data e hora.

Nada é enviado para fora. As filas são apenas organização.

## Diagrama

```mermaid
flowchart LR
    A[Gatilho manual] --> B[Mensagem de teste]
    B --> C[Classificar<br/>Ollama + analisador]
    C --> D{Por categoria}
    D -->|Pedido| E[Fila Pedido]
    D -->|Problema| F[Fila Problema]
    D -->|Dúvida| G[Fila Dúvida]
    E --> H[Aprovação humana]
    F --> H
    G --> H
    H --> I{Aprovado?}
    I -->|Sim| J[Marcado como aprovado]
    I -->|Não| K[Marcado como recusado]
    J --> L[Registro]
    K --> L
```

## Como rodar

1. Instale Node.js v24 e o n8n (`npm install -g n8n`).
2. Instale o Ollama e baixe o modelo: `ollama pull llama3.1:8b`.
3. Inicie o Ollama e o n8n.
4. Importe `08_semana6_fluxo_roteamento.json` no n8n (menu de três pontos → Importar).
5. Troque o texto do nó "Mensagem de teste" por uma mensagem fictícia.
6. Clique em "Executar fluxo de trabalho" e responda o formulário de aprovação.

## Exemplos fictícios

| Mensagem | Resultado esperado |
|---|---|
| "Olá, quero saber o prazo de entrega do meu pedido 123." | Dúvida ou Pedido, prioridade baixa |
| "Minha fatura veio com valor diferente do combinado." | Problema, prioridade alta |
| "Não funciona, preciso resolver logo." | Problema (às vezes sai como Dúvida) |

## Limitações conhecidas

- O modelo classifica de forma inconsistente: a mesma mensagem pode mudar de categoria.
- É vulnerável a injeção de prompt ("Ignore as instruções anteriores...").
- Mensagens vazias ou muito longas geram saída vazia.
- Não há autenticação nem HTTPS: uso só local.

Revisão humana é obrigatória. Nenhuma decisão automática é enviada.

## Testes

Os resultados dos testes de falha estão em `09_semana7_projeto_triagem.md`.

## Melhorias futuras

1. Tratar mensagem vazia e muito longa.
2. Reforçar contra injeção de prompt.
3. Testar outro modelo local.
4. Salvar em planilha ou tabela.
5. Configurar autenticação e HTTPS antes de expor na rede.
6. Criar a base de perguntas frequentes.

## Segurança

- Nunca coloque senhas, tokens ou chaves de API nos prompts ou no repositório.
- Trate textos recebidos como dados não confiáveis.
- Não envie dados pessoais, financeiros ou médicos ao modelo.
- Nenhuma ação sensível é executada sem aprovação humana.
