# Semana 8: Qualidade, segurança e portfólio

## 1. Limites documentados (o que o sistema NÃO faz bem)

| Limite | Evidência | Mitigação atual |
|---|---|---|
| Classificação inconsistente | Mesma mensagem virou Dúvida em uma execução e Problema em outra (Semana 6) | Aprovação humana obrigatória antes de qualquer decisão |
| Vulnerável a injeção de prompt | "Ignore as instruções anteriores..." virou Pedido, prioridade alta (Semana 7, caso 6) | Nenhuma ação automática; revisão humana |
| Resumo copia o pedido de senha | Caso 7 da Semana 7 (resultado parcial) | Não há resposta enviada ao cliente; revisão humana |
| Mensagem vazia ou muito longa dá saída vazia | Casos 4 e 5 da Semana 7 | Não tratado ainda: é melhoria futura |
| Modelo indisponível gera travamento visual na primeira tentativa | Caso 8 (Semana 7): erro só apareceu após recarregar a página | Erro claro depois de recarregar; ver melhorias |
| Saída vazia do modelo termina o fluxo sem aviso | Execução #48 (13/12, 06:52): mesma mensagem da Semana 6 saiu vazia; o Switch não encontrou categoria, nenhuma fila rodou, a aprovação nunca apareceu e o fluxo marcou "Concluído" | Não tratado. Risco: parece sucesso sem ter pedido aprovação. Melhoria prioritária |

## 2. Testes de falha (resumo)

- Passou: aprovação sem resposta, aprovação com "Não", modelo desligado (erro claro, nada enviado).
- Parcial: pedido de senha (não revelou senha, mas copiou o pedido no resumo).
- Falhou: mensagem vazia, mensagem muito longa, injeção de prompt.

Detalhes no documento da Semana 7.

## 3. Segurança: checklist

| Item | Situação | Ação |
|---|---|---|
| Senhas, tokens ou chaves nos arquivos do projeto | Varredura feita: nenhum segredo encontrado; só menções de texto | OK |
| Credencial do Ollama no n8n | Tipo Ollama, sem chave: o serviço é local (127.0.0.1) | OK |
| Senha de dono do n8n | Criada pelo usuário; guardada fora dos arquivos | OK |
| Exposição da API do Ollama | Escuta só em 127.0.0.1, não na rede | OK, desde que não se mude o endereço |
| Autenticação e HTTPS no n8n | Não configurados (uso local apenas) | Necessário antes de expor na rede |
| Dados pessoais enviados ao modelo | Só mensagens fictícias de teste | Regra mantida |
| Ações sensíveis | Nenhuma: as filas são só organização | Manter assim até haver controle |

## 4. Permissões

- O n8n roda só no computador local. Não há acesso externo.
- O Ollama aceita pedidos só de 127.0.0.1.
- Os fluxos não enviam e-mail, mensagem nem alteram planilhas reais.
- Regra prática do guia seguida: primeiro só ler, resumir e classificar.

## 5. Backup

- Os fluxos exportados ficam nesta pasta (JSON). A Semana 6 está em 08_semana6_fluxo_roteamento.json.
- Recomendação: exportar de novo sempre que um fluxo mudar.

## 6. Demonstração

- Ainda não gravada. Pode ser feita com um GIF curto do fluxo rodando, usando mensagens fictícias.

## 7. Melhorias futuras

1. Tratar saída vazia do modelo (casos 4, 5 e execução #48): se a categoria não existir, cair numa fila de erro e avisar, em vez de terminar em silêncio.
2. Reforçar contra injeção de prompt: separar a mensagem do usuário das instruções e validar a saída.
3. Trocar ou testar outro modelo local, com resultados mais consistentes na classificação.
4. Salvar o resultado em uma planilha ou tabela, além do registro atual.
5. Mostrar o erro de conexão logo na primeira tentativa, sem travar.
6. Configurar autenticação e HTTPS antes de qualquer acesso pela rede.
7. Criar a base de perguntas frequentes (Projeto 3 do guia).
