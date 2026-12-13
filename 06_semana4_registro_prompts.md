# Semana 4: registro de testes com 5 prompts

**Modelo:** llama3.2:1b (Ollama 0.40.21, Windows)
**Configuração:** padrão do Ollama (temperatura não alterada), `stream: false`
**Escala de avaliação:** 1 (muito ruim) a 5 (muito bom)

| # | Prompt | Resposta do modelo | Tempo (s) | Tokens | Nota | Observação |
|---|---|---|---|---|---|---|
| 1 | Resuma em três frases o que é uma API. | "Uma API, ou Agência de Provedências Internacionais, é uma rede de serviços..." | 1,3 | 61 | 2 | Sigla errada: API é *Application Programming Interface*. A ideia geral (comunicação entre sistemas) está certa, mas a definição inicial está errada. |
| 2 | Liste três diferenças entre n8n e Ollama. | "N8N é uma plataforma de desenvolvimento de jogos... Ollama é uma plataforma de jogos de mesa..." | 1,2 | 123 | 1 | Respostas inventadas. n8n é uma ferramenta de automação de fluxos e Ollama roda modelos de IA localmente. Datas e "7 jogos" também não existem. |
| 3 | Extraia nome e data desta frase: "Ana marcou a reunião para 12 de janeiro." | "A frase é: 'Ana marcou a reunião para 12 de janeiro.'" | 0,2 | 20 | 1 | Não fez a extração pedida. Apenas repetiu a frase. |
| 4 | Responda apenas sim ou não: Python é uma linguagem de programação? | "Não." | 0,8 | 3 | 1 | Obedeceu ao formato (uma palavra), mas a resposta está errada. |
| 5 | Escreva uma mensagem curta de boas-vindas para um cliente novo. | "Olá, desde hoje, você é um cliente do nosso negócio... Seu pedido foi recebido..." | 0,5 | 66 | 3 | Tom adequado e texto natural, mas inventa um "pedido recebido", que o cliente não fez. |

## Resumo da avaliação

- **Média:** 1,6 de 5.
- **Pontos fortes:** o modelo é rápido nesta máquina (menos de 1,5 s por resposta) e responde no português certo.
- **Pontos fracos:** erra fatos simples (item 1 e 4) e inventa informações quando não sabe (itens 2 e 5). Também não seguiu a instrução de extração (item 3).
- **Conclusão:** um modelo pequeno como o llama3.2:1b serve para testes de formato e fluxo, mas não deve dar respostas sem conferência humana. Isso reforça a regra do projeto: uma pessoa revisa a saída antes de qualquer ação.

## Conceitos da Semana 4 (para explicar na prática)

- **Modelo:** o arquivo que contém o "conhecimento" treinado. O llama3.2:1b é pequeno, por isso roda em CPU, mas erra mais que modelos grandes.
- **Contexto:** o texto que o modelo consegue considerar de uma vez (prompt mais resposta). Cada modelo tem um limite.
- **Temperatura:** controla o quanto a resposta varia. Valores baixos deixam as respostas mais previsíveis; valores altos as tornam mais criativas e menos estáveis. Não variamos esse valor neste registro. Pode ser um próximo teste.
- **Limites:** modelos pequenos inventam fatos (alucinação), não sabem o que aconteceu depois do treino e podem ignorar instruções.
