# Semana 2 — Primeiros passos no n8n

**Objetivo:** conhecer a interface, criar workflows, conectar nodes e usar Manual Trigger, Schedule Trigger e Set/Edit Fields.

**Entrega:** workflow documentado com pelo menos 4 nodes.

---

## Parte 1 — Conhecer a interface (15 min)

1. Abra http://localhost:5678 e crie um workflow novo.
2. Encontre estes elementos e anote o que cada um faz:
   - Canvas (a área onde os nodes ficam)
   - Botão **+** (adicionar node)
   - Botão **Executar** (testar o fluxo)
   - Abas **Editor**, **Execuções** e **Avaliações**
   - Painel de entrada e saída de cada node (os dois lados ao abrir um node)

---

## Parte 2 — Manual Trigger + Set (30 min)

Objetivo: criar um fluxo que define dados, transforma campos e gera uma saída.

1. Adicione o node **Manual Trigger** (já vem em novos workflows).
2. Clique no **+** e adicione um node **Edit Fields (Set)**.
3. Dentro do Set, crie estes campos:
   - `nome` → `Ana`
   - `curso` → `IA com n8n`
   - `nivel` → `iniciante`
4. Clique em **Executar** e abra a saída do Set. Confira os três campos.

**Pergunta para responder por escrito:** qual é a diferença entre os dados que chegam ao node e os dados que saem dele?

---

## Parte 3 — Transformar campos (30 min)

1. Depois do Set da Parte 2, adicione outro **Edit Fields (Set)**.
2. Crie um campo chamado `apresentacao` com este conteúdo:

```
Olá, meu nome é {{ $json.nome }} e estou estudando {{ $json.curso }} no nível {{ $json.nivel }}.
```

3. Execute e confira se o texto saiu com os valores preenchidos.

**Pergunta para responder por escrito:** o que significa `{{ $json.nome }}`? O que o `$json` representa?

---

## Parte 4 — Schedule Trigger (20 min)

1. Adicione um node **Schedule Trigger** em um workflow separado.
2. Configure para disparar **a cada 5 minutos**.
3. Ative o workflow (chave de ativação no canto superior) e espere pelo menos uma execução.
4. Veja a aba **Execuções** e confira o horário de cada disparo.
5. Desative o workflow antes de sair, para não ficar rodando sem necessidade.

**Pergunta para responder por escrito:** qual é a diferença entre Manual Trigger e Schedule Trigger? Quando usar cada um?

---

## Parte 5 — Documentar (20 min)

Crie um texto curto que explique o workflow principal da Semana 2. Use este modelo:

```
Nome do workflow:
Objetivo:
Trigger (como começa):
Nodes (na ordem):
  1.
  2.
  3.
  4.
Entrada de dados:
Saída de dados:
Como testar:
Problemas encontrados e como resolvi:
```

---

## Checklist de entrega

- [ ] Conheci os elementos da interface
- [ ] Workflow com Manual Trigger e 2 nodes Set funcionando
- [ ] Workflow com Schedule Trigger testado e desativado
- [ ] Respostas das perguntas escritas
- [ ] Documentação do workflow principal preenchida (com pelo menos 4 nodes)
