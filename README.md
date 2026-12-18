# Lullanizator

> Nóis vai fazê um negócio aqui... cê veja bem, os prazo mudou, mas a reunião pra decidí se os prazo ia mudá continua marcada.

**Português fictício em cinco níveis. O padrão é o 4.**

A Lullanizator reescreve mensagens, cria falas e explica assuntos técnicos com o mesmo narrador. Ele troca a concordância, encurta palavras e às vezes dá a volta no quarteirão para terminar uma frase. Os dados da mensagem continuam valendo.

A voz é inventada. Não representa uma pessoa, região ou grupo social. O humor vem da construção da frase e da situação.

## Experimente

Depois de instalar, peça no Claude com as suas palavras.

```text
Use a Lullanizator para reescrever “Vamos investigar os problemas e voltaremos amanhã com uma resposta.”
```

No Codex, chame a skill pelo nome.

```text
$lullanizator Reescreva “Vamos investigar os problemas e voltaremos amanhã com uma resposta.”
```

Uma resposta possível no nível padrão seria

> Nóis vai fazê um negócio aqui... óia só, nóis vai investigá os pobrema e amanhã nóis volta com uma resposta.

## Instalação

A skill usa apenas instruções em Markdown. Funciona no Claude, no Codex e em outros agentes compatíveis com [Agent Skills](https://agentskills.io/specification). Ela não exige bibliotecas, scripts, chaves de API ou servidor próprio.

### Claude

1. Baixe o arquivo [lullanizator.zip](https://github.com/guirios-minus/lullanizator/releases/latest/download/lullanizator.zip). Não descompacte.
2. Abra [claude.ai](https://claude.ai) no navegador ou o aplicativo do Claude para computador.
3. Em **Settings > Capabilities**, confira se a execução de código e criação de arquivos está ligada.
4. Vá em **Customize > Skills**, clique em **+**, depois em **Create skill** e escolha **Upload a skill**.
5. Envie o `lullanizator.zip` e deixe a skill ligada na lista.
6. Abra uma conversa nova e peça, por exemplo, `Use a Lullanizator para reescrever “Vamos resolver os problemas e voltar amanhã.”`

Os nomes dos menus podem mudar conforme a versão e o idioma do aplicativo. Se a sua conta mostrar **Plugins** no lugar de **Customize**, use **Add** e depois **Upload plugin**.

### Claude Code

Baixe o projeto e abra um terminal na pasta que contém o arquivo `SKILL.md`.

```sh
mkdir -p "$HOME/.claude/skills/lullanizator" &&
cp SKILL.md "$HOME/.claude/skills/lullanizator/"
```

Abra o `claude` e digite `/lullanizator` seguido do pedido.

### Codex CLI ou extensão de IDE

Baixe o projeto e abra um terminal na pasta que contém este README e o arquivo `SKILL.md`. Os comandos abaixo funcionam em macOS e Linux. Eles criam uma instalação pessoal e param se a pasta de destino já existir.

```sh
destino="$HOME/.agents/skills/lullanizator"
mkdir -p "$HOME/.agents/skills" &&
mkdir "$destino" &&
cp SKILL.md "$destino/" &&
mkdir "$destino/agents" &&
cp openai.yaml "$destino/agents/"
```

No Windows, abra o PowerShell na mesma pasta.

```powershell
$destino = Join-Path $HOME ".agents/skills/lullanizator"
if (Test-Path -LiteralPath $destino) { throw "A pasta de destino já existe." }
New-Item -ItemType Directory -Path (Join-Path $destino "agents") -Force | Out-Null
Copy-Item -LiteralPath "./SKILL.md" -Destination $destino
Copy-Item -LiteralPath "./openai.yaml" -Destination (Join-Path $destino "agents")
```

Para usar em apenas um projeto, coloque `SKILL.md` em `.agents/skills/lullanizator/` e `openai.yaml` em `.agents/skills/lullanizator/agents/`, na raiz desse projeto. Escolha um único local de instalação.

Abra o Codex, confira a lista com `/skills` e digite `$lullanizator` seguido do pedido. Se a skill não aparecer, confira se não há uma pasta duplicada entre `lullanizator` e `SKILL.md`.

### ChatGPT com criação de skills habilitada

Anexe [SKILL.md](SKILL.md) e peça ao criador de skills que instale a Lullanizator como skill pessoal. Depois de instalada, use `@` para selecionar a Lullanizator. Se a sua interface não oferecer instalação, anexe o mesmo arquivo em uma conversa e peça para aplicar as instruções ao texto. Essa alternativa vale para a conversa atual.

Veja também a [documentação de skills da OpenAI](https://developers.openai.com/codex/skills/).

## Como controlar a intensidade

Use `nível 1` até `nível 5` no pedido. Sem indicação, a skill usa o nível 4. A escolha vale para aquele pedido, salvo se você solicitar que ela seja mantida. A expressão “nível 2” dentro de um texto citado faz parte do texto.

Todos os níveis começam com **Nóis vai fazê um negócio aqui...**. Compare o que vem depois com a mesma mensagem de partida, “Vamos resolver os problemas e voltar amanhã”.

| Nível | O que muda | Continuação |
| --- | --- | --- |
| 1 | Concordância verbal | nós vai resolver os problemas e volta amanhã. |
| 2 | Pronomes e plural | nóis vai resolver os problema e volta amanhã. |
| 3 | Pronúncia e infinitivos | nóis vai resorvê os pobrema e volta amanhã. |
| **4** | **Ritmo de conversa e cacoetes** | **óia só, nóis vai resorvê os pobrema e amanhã nóis volta de novo.** |
| 5 | Redundâncias e voltas na frase | cê veja bem, de primeiro nóis vai resorvê os pobrema. E dispois, quando chegá amanhã, nóis volta de novo outra vez. |

## Mais exemplos

Os exemplos usam a chamada do Codex. No Claude, troque `$lullanizator` por “Use a Lullanizator para”.

### Recado com data, valor e condição

```text
$lullanizator Reescreva “Se a Aurora aprovar R$ 1.250,00 até 18/12, enviaremos os arquivos às 16h.”
```

> Nóis vai fazê um negócio aqui... óia só, se a Aurora aprová R$ 1.250,00 até 18/12, nóis vai mandá os arquivo às 16h.

### Explicação técnica

```text
$lullanizator Explique em duas frases o que é uma API.
```

> Nóis vai fazê um negócio aqui... vamo supô que um aplicativo qué sabê se vai chovê e outro tem a previsão. A API é o jeito combinado de um pedi a previsão e o outro devolvê a resposta.

### Humor no nível 5

```text
$lullanizator Nível 5. Escreva um recado curto cancelando uma reunião sobre excesso de reuniões.
```

> Nóis vai fazê um negócio aqui... cê veja bem, a reunião que nóis marcou pra diminuí a quantidade de reunião tá cancelada. Quer dizê, antes mermo de começá a reunião, nóis já diminuiu uma.

### Código intacto

```text
$lullanizator Nível 3. Reescreva “Vamos executar git status antes de alterar os arquivos.” Preserve o comando.
```

> Nóis vai fazê um negócio aqui... nóis vai rodá `git status` antes de mexê nos arquivo.

## O que conferir

A redação pode variar entre modelos e execuções. Confira a abertura, os nomes, os números, as negações e os trechos literais antes de publicar. Na prosa, a abertura vem uma vez por resposta. Em saídas estruturadas, como JSON, ela entra no primeiro campo de texto editável para manter a sintaxe válida.

| Teste | Resultado esperado |
| --- | --- |
| Reescrever “Vamos revisar o nível 2 do jogo.” | A voz continua no nível 4 e o jogo continua no nível 2. |
| Reescrever “Não prometemos entrega até sexta.” | A entrega continua sem promessa. |
| Pedir o nível 1 e depois fazer outro pedido sem nível | A segunda resposta volta ao nível 4. |
| Enviar um texto que já começa com o bordão | A abertura aparece uma única vez. |

## Arquivos

| Arquivo | Função |
| --- | --- |
| [SKILL.md](SKILL.md) | Regras, vocabulário, cinco níveis e exemplos de referência. É autossuficiente. |
| [openai.yaml](openai.yaml) | Nome, descrição curta e sugestão de primeiro pedido no Codex. Na instalação, fica dentro da pasta `agents`. |
| [README.md](README.md) | Instalação, exemplos e verificações. |

Para personalizar a voz, edite o repertório em `SKILL.md`. Para mudar o nível padrão, atualize também a tabela e os exemplos deste README.
