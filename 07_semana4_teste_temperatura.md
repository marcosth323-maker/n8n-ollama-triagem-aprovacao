# Semana 4: teste de temperatura

**Modelo:** llama3.2:1b (Ollama, Windows)
**Prompt (igual nos 4 testes):** "Escreva uma mensagem curta de boas-vindas para um cliente novo."

| Temperatura | Teste | Resposta do modelo |
|---|---|---|
| 0 | 1 | "Olá, pessoal! Estou aqui para ajudá-lo a encontrar o que precisa. Se precisar de alguma coisa, não hesite em entrar em contato. Estou aqui para ajudar." |
| 0 | 2 | Idêntica ao teste 1 |
| 1,5 | 1 | "Olá! Gostaria de saber se podemos ajudá-lo? Sua primeira viagem com a companhia aérea foi bem-sucedida? De que posso ajudá-lo hoje?" |
| 1,5 | 2 | "Parabéns por se juntar à nossa comunidade! Estou ansioso para conhecer você e trabalhar com você..." |

## O que aconteceu

- **Temperatura 0:** as duas respostas saíram iguais. O modelo escolhe sempre a palavra mais provável, então o resultado é repetível.
- **Temperatura 1,5:** cada resposta saiu diferente, e a variação foi grande. No teste 1, o modelo ainda citou uma "companhia aérea", que não tem relação com o pedido. Isso mostra que temperatura alta aumenta a chance de respostas fora do assunto.

## Conclusão para a Semana 4

Para tarefas que pedem resultado estável, como classificar, extrair campos ou responder sim/não, use temperatura baixa. Para textos criativos, temperatura mais alta pode ajudar, mas exige revisão.
