# Passo 1 - Aula 1: preparar o projeto e entender requisitos

Projeto 1: Agenda da Barbearia (refeita por você, do zero). Duração: cerca de 2 horas.

## Objetivo da aula

No fim desta aula você vai ter:
1. A pasta do projeto com **Git** funcionando e os primeiros commits.
2. Entendido **o que é um requisito** e por que ele vem antes de qualquer código.
3. Um **roteiro de entrevista** pronto para conversar com o barbeiro, nosso cliente. Quem faz o papel dele sou eu, na próxima aula.

**Regra desta fase:** não abra a pasta do projeto real da barbearia, em `Documents\Projetos`. Ela é o gabarito e só vamos comparar no fim. Finja que você nunca fez esse projeto.

## Roteiro das 2 horas

| Tempo | Parte |
|---|---|
| 25 min | Parte A: preparar o projeto (Git) |
| 20 min | Parte B: leitura |
| 20 min | Parte C: o conceito de requisito |
| 45 min | Parte D: exercício (roteiro de entrevista) |
| 10 min | Parte E: commit final e revisão comigo |

---

## Parte A: preparar o projeto (25 min)

### Por que o Git vem primeiro
Pense no Git como o **caderno de ponto do projeto**. Cada commit é uma foto do projeto num momento, com um recado dizendo o que mudou. Ele serve para três coisas:
- **Desfazer** sem medo: se quebrar algo, você volta para a foto anterior.
- **Lembrar** o que foi feito e por quê. Daqui a 3 meses, você não vai lembrar.
- **Mostrar o seu trabalho**: um histórico limpo no GitHub conta a seu favor com clientes e empregadores.

### Como vai ficar a organização
Seu repositório **estudos** no GitHub (público) vai guardar **todos os projetos** feitos comigo, um por pasta, como o próprio README dele já explica:

```
instrutor do conhecimento\        <- pasta de trabalho (NÃO vai para o GitHub)
├── livros, áudio, CLAUDE.md, documentos\ (plano geral)
└── estudos\                      <- cópia do repositório do GitHub
    ├── README.md  e  img\        <- já existem lá
    ├── .gitignore                <- você vai criar (vale para tudo)
    └── agenda-barbearia\         <- Projeto 1
        ├── README.md
        └── documentos\
```

Por que os livros e o áudio ficam **fora** do repositório: o repositório é público. Livro com direito autoral não pode ser publicado, e o áudio é pessoal. O que entra no GitHub é **só o que você produz**.

### `git init` ou `git clone`?
- `git init` cria um repositório **novo, vazio**, só no seu computador.
- `git clone` **copia um repositório que já existe** no GitHub, com todo o histórico e já ligado a ele (o "origin").

Como o **estudos** já existe no GitHub, você usa **`git clone`** e **não** usa `git init`.

### Tarefa A1: clonar o repositório estudos
Abra o PowerShell na pasta `instrutor do conhecimento` e rode:

```powershell
git clone https://github.com/dan1723/estudos.git
```

O que esperar: aparece uma pasta `estudos` com o `README.md` e a pasta `img`.

### Tarefa A2: mover o projeto para dentro do repositório
Mova a pasta desta aula para dentro de `estudos`, já com um nome melhor:

```powershell
Move-Item "01 - Agenda da Barbearia" "estudos\agenda-barbearia"
```

**Por que trocar o nome:** espaços e acentos em nomes de pasta dão trabalho no terminal (tudo precisa de aspas) e viram `%20` nos endereços do GitHub. Por isso o padrão em programação é letras minúsculas com hífen, igual às pastas de exemplo do seu README (`banco-de-dados`, `php-laravel`).

Depois, entre no repositório e veja o estado:

```powershell
cd estudos
```

```powershell
git status
```

O que esperar: o Git lista `agenda-barbearia/` como "untracked", ou seja, uma pasta que ele ainda não acompanha.

### Tarefa A3: proteger o seu e-mail
O repositório é público, e cada commit grava o nome e o e-mail de quem fez. Hoje o seu Git usa o seu e-mail pessoal. Para este repositório, use o e-mail "escondido" que o GitHub dá para você (o mesmo que a TechSolution já usa). Rode **dentro da pasta `estudos`**:

```powershell
git config user.name "dan1723"
```

```powershell
git config user.email "121876644+dan1723@users.noreply.github.com"
```

Sem o `--global`, a configuração vale **só para este repositório**. Os outros continuam como estão. Para conferir, rode `git config user.email`.

### Tarefa A4: o arquivo `.gitignore`
Crie na raiz do repositório (dentro de `estudos`, **não** dentro de `agenda-barbearia`) um arquivo chamado `.gitignore`. É a lista do que o Git **nunca** deve guardar. Na raiz, ele vale para todos os projetos de uma vez. Escreva nele, você mesmo:
- a pasta de bibliotecas do Node (que vamos instalar mais para frente);
- o arquivo de variáveis secretas (senhas do banco, por exemplo);
- os PDFs gerados (eles saem do .md, então não precisam ser guardados).

Pergunta para você responder antes de escrever: **qual é o nome da pasta de bibliotecas do Node e do arquivo de variáveis secretas?** Se não souber, pesquise "gitignore node" na documentação do GitHub antes de me perguntar.

### Tarefa A5: o `README.md` do projeto
Crie dentro de `agenda-barbearia` um `README.md` com **3 a 5 linhas, escritas por você**, respondendo:
- O que é este projeto?
- Para quem é?
- Em que fase ele está?

O README é a primeira coisa que qualquer pessoa (ou agente de IA) lê ao abrir o projeto. Escrever bem esse arquivo já é um treino de requisitos.

**Não use o nome real do cliente** em nada que vá para o repositório, porque ele é público. Escreva "uma barbearia de Promissão" ou "o barbeiro". É a mesma regra da TechSolution: cliente só aparece com autorização.

### Tarefa A6: o primeiro commit e o envio
Ainda dentro da pasta `estudos`:

```powershell
git add .gitignore agenda-barbearia/README.md
```

```powershell
git commit -m "chore: inicia o projeto agenda-barbearia"
```

```powershell
git push
```

O `git push` envia os commits para o GitHub. Como você clonou o repositório, ele já sabe para onde enviar. Depois, abra github.com/dan1723/estudos e confira se a pasta `agenda-barbearia` apareceu.

**Padrão da mensagem de commit** (vamos usar sempre). Primeiro vem o tipo, depois dois pontos e o que mudou, no presente:

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de erro |
| `docs` | Documentação |
| `test` | Testes |
| `refactor` | Melhoria no código sem mudar o comportamento |
| `chore` | Arrumação (configuração, pastas) |

---

## Parte B: leitura (20 min)

Leia **com calma, sem decorar**. O objetivo é reconhecer as palavras quando elas aparecerem na prática.

- **Valente, Capítulo 3 Requisitos**, seções **3.1 Introdução** e **3.2 Engenharia de Requisitos** (páginas 131 a 142 do PDF). Repare na frase do início do capítulo: a parte mais difícil de construir um sistema é decidir exatamente o que construir.
- No texto vai aparecer a palavra **elicitação**: é o nome técnico de "descobrir com o cliente o que ele precisa".

Enquanto lê, anote **2 frases** que chamaram sua atenção. Vamos conversar sobre elas.

---

## Parte C: o conceito de requisito (20 min)

### O que é
Um **requisito** é uma frase que diz **o que o sistema precisa fazer** ou **como ele precisa ser**. Ele é o contrato entre você e o cliente: se não está escrito, cada um vai imaginar uma coisa diferente.

Para não entregar as respostas da barbearia, os exemplos abaixo são da **Marmitaria**:

| Tipo | O que é | Exemplo (Marmitaria) |
|---|---|---|
| **Requisito funcional** | Algo que o sistema **faz** | "O cliente escolhe a marmita, o tamanho e a forma de pagamento." |
| **Requisito não funcional** | **Como** o sistema precisa ser (velocidade, segurança, facilidade, custo) | "A tela de pedido abre em menos de 3 segundos no 4G." / "A dona usa só pelo celular." |
| **Regra de negócio** | Uma regra do **negócio**, que existiria mesmo sem sistema | "Pedidos só até as 10:30." / "Entrega grátis acima de R$ 40." |
| **Restrição** | Um limite que você não escolhe | "A hospedagem custa no máximo R$ 30 por mês." |

### Atores
**Ator** é quem usa o sistema. Na marmitaria: o **cliente** que faz o pedido e a **dona** que prepara e entrega. Cada ator tem objetivos diferentes, por isso você entrevista pensando em cada um.

### História de usuário
É um jeito curto de escrever um requisito do ponto de vista de quem usa:

> **Como** cliente da marmitaria, **quero** repetir meu último pedido com um toque, **para** não ter que escolher tudo de novo todo dia.

Quem, o quê e **por quê**. O "por quê" é o mais importante: ele ajuda a decidir o que fazer primeiro.

### Por que isso evita prejuízo
Exemplo real seu: no cardápio da DN houve um **erro de fuso horário** (o sistema usava um horário diferente do de Brasília). Se existisse o requisito escrito *"todos os horários seguem o horário de Brasília"*, o teste teria pegado o erro antes do cliente. **Bug barato é o que se descobre no papel.**

### A pergunta de ouro da entrevista: "e quando dá errado?"
Os clientes contam como as coisas funcionam quando dá tudo certo. As regras de negócio mais importantes aparecem quando você pergunta **o que acontece quando dá errado**: o cliente não aparece, chega atrasado, desiste, paga errado, dois querem a mesma coisa ao mesmo tempo.

---

## Parte D: exercício, o roteiro de entrevista (45 min)

Crie o arquivo `documentos/Passo 2 - Roteiro de entrevista com o cliente.md` e escreva **entre 15 e 25 perguntas** para o barbeiro, separadas nestes grupos:

1. **O negócio hoje:** como os clientes marcam horário hoje? O que dá mais dor de cabeça?
2. **Quem vai usar:** quem são os atores? O que cada um quer fazer?
3. **Serviços:** o que ele oferece, quanto custa, quanto tempo leva?
4. **Agenda:** dias, horários, pausas.
5. **Quando dá errado:** pelo menos **5 perguntas** deste grupo.
6. **Limites:** quanto pode pagar por mês, que aparelho usa, quanto entende de tecnologia.

**Regras para boas perguntas:**
- Perguntas **abertas** ("Como você faz quando...?") rendem mais que perguntas de sim ou não.
- Uma ideia por pergunta.
- Não pergunte sobre tecnologia ("quer que use MySQL?"). O barbeiro não sabe nem precisa saber. Pergunte sobre o **trabalho dele**.

No fim do arquivo, escreva **3 histórias de usuário** que você **acha** que vão aparecer. Depois da entrevista, a gente confere se você acertou.

---

## Parte E: commit final e revisão (10 min)

```powershell
git add agenda-barbearia/documentos
```

```powershell
git commit -m "docs: roteiro de entrevista da agenda-barbearia"
```

```powershell
git push
```

Depois me chame aqui e diga **"terminei a Aula 1"**. Vou revisar o seu `.gitignore`, o `README.md` e o roteiro.

### Responda em voz alta (ou por escrito) antes de me chamar
1. Qual a diferença entre requisito funcional e não funcional? Dê um exemplo seu, que não esteja nesta aula.
2. Por que a pergunta "e quando dá errado?" é tão importante?
3. Por que o arquivo de senhas nunca entra no Git?

## O que testar

- [ ] `git log --oneline` mostra **3 commits**: o que já existia no GitHub e os 2 seus, no padrão `tipo: descrição`.
- [ ] `git status` diz **"nothing to commit, working tree clean"**.
- [ ] O PDF desta aula **não** aparece no `git status` (o `.gitignore` está funcionando).
- [ ] `git config user.email` (dentro de `estudos`) mostra o e-mail **noreply** do GitHub, não o pessoal.
- [ ] No site github.com/dan1723/estudos aparece a pasta `agenda-barbearia`, **sem** PDF nenhum e sem o nome real do cliente.
- [ ] O roteiro tem pelo menos **5 perguntas no grupo "quando dá errado"**.

## Próxima aula (Aula 2)

**A entrevista.** Eu faço o papel do barbeiro, com o jeito dele de falar. Você conduz usando o seu roteiro, faz perguntas novas quando a resposta pedir e anota tudo. Depois, transformamos as respostas em uma lista de requisitos organizada.
