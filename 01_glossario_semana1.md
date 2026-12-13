# Glossário — Semana 1 (15 termos)

1. **IA (Inteligência Artificial)**: área que cria sistemas capazes de fazer tarefas que normalmente exigiriam capacidade humana, como classificar, resumir ou conversar.
2. **LLM (modelo de linguagem)**: IA treinada com muito texto para entender e gerar linguagem. Pode errar ou inventar fatos.
3. **Prompt**: instrução enviada ao modelo.
4. **Token**: pedaço de texto que o modelo processa. Nem sempre é uma palavra inteira.
5. **Ollama**: programa que baixa e executa modelos de IA no seu próprio computador, com uma API local.
6. **n8n**: plataforma de automação visual que conecta blocos chamados nós.
7. **Workflow**: fluxo completo de etapas automatizadas.
8. **Trigger**: evento que inicia o workflow, como um formulário enviado ou um horário agendado.
9. **Node**: cada bloco que executa uma etapa dentro do workflow.
10. **API**: forma padronizada de um sistema conversar com outro.
11. **Endpoint**: endereço específico de uma API.
12. **Requisição (request) e resposta (response)**: a pergunta que um sistema envia a outro e a resposta que volta.
13. **JSON**: formato estruturado para trocar dados entre sistemas, feito de chaves e valores.
14. **Webhook**: endereço que recebe dados enviados por outro sistema quando algo acontece.
15. **Orquestração de IA**: coordenar várias etapas e ferramentas para resolver uma tarefa, com aprovação humana quando necessário.

## Desenho do processo (exemplo)

Formulário (trigger) → n8n organiza os campos → Ollama classifica e resume → n8n valida e grava na planilha → pessoa revisa antes de qualquer envio.
