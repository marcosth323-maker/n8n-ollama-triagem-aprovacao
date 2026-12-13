# Instalação no Windows: Ollama + n8n

Tudo aqui você faz no seu computador. Cole cada comando no **PowerShell** (aperte Windows, digite `PowerShell` e abra). Depois de cada passo, confira o resultado antes de seguir. Se aparecer erro, copie a mensagem inteira e me mande.

---

## Parte 1 — Ollama (o modelo de IA local)

**1.1 Instalar.** Acesse https://ollama.com/download, baixe o instalador para Windows e execute com "Próximo". Não precisa de configuração extra.

**1.2 Conferir a instalação.** Feche e abra o PowerShell, depois rode:

```powershell
ollama --version
```

Deve aparecer um número de versão. Se disser que o comando não existe, reinicie o computador e tente de novo.

**1.3 Baixar um modelo pequeno.** Este é leve e roda na maioria dos computadores:

```powershell
ollama pull llama3.2:1b
```

Aguarde o download terminar. Ele ocupa cerca de 1 GB.

**1.4 Testar.**

```powershell
ollama run llama3.2:1b "Responda em uma frase: o que é uma API?"
```

Se aparecer uma resposta, o modelo está funcionando. Para sair, digite `/bye`.

Observação: o Ollama fica disponível em `http://localhost:11434`. Esse é o endereço que o workflow do n8n usa.

---

## Parte 2 — Node.js (necessário para o n8n)

**2.1 Instalar.** Acesse https://nodejs.org, baixe a versão **LTS** e instale com "Próximo". Marque a opção de adicionar ao PATH, se aparecer.

**2.2 Conferir.** Feche e abra o PowerShell:

```powershell
node --version
npm --version
```

Os dois precisam mostrar um número de versão.

---

## Parte 3 — n8n

**3.1 Iniciar.** Rode:

```powershell
npx n8n
```

Na primeira vez ele baixa o n8n, o que pode levar alguns minutos. Quando estiver pronto, aparece uma linha indicando o endereço `http://localhost:5678`.

**3.2 Abrir.** Acesse http://localhost:5678 no navegador. Crie sua conta de dono (use um e-mail e uma senha só para você). Se pedir a senha, guarde-a em um gerenciador de senhas e não a escreva em arquivos da pasta.

**3.3 Manter rodando.** Enquanto a janela do PowerShell estiver aberta, o n8n funciona. Para parar, aperte `Ctrl + C` nessa janela.

---

## Parte 4 — Importar o workflow do Projeto 2

1. No n8n, crie um workflow novo.
2. No menu do canto superior, escolha a opção de importar a partir de arquivo (em inglês, "Import from file").
3. Selecione o arquivo `02_projeto2_classificador_workflow.json`.
4. Clique no nó "Ollama - classificar". Se o modelo não estiver em `llama3.2:1b`, troque o nome dentro do código do nó.
5. Clique em "Execute workflow". Se tudo estiver certo, o último nó mostra a categoria, a prioridade e o resumo.

Se o nó do Ollama der erro de conexão, confira se o Ollama está rodando (passo 1.2) e se o endereço é `http://localhost:11434`.

---

## Quando algo der errado

Me mande três coisas: o comando que você rodou, a mensagem de erro completa e a versão do que estava usando (`ollama --version`, `node --version`). Com isso eu consigo indicar o ajuste exato.

Os nomes de comandos e telas podem mudar com o tempo. Quando houver dúvida, confira a documentação oficial: https://docs.n8n.io/hosting/ e https://docs.ollama.com/quickstart.
