# Autocomplemento e aprendizado de palavras com árvore trie

Trabalho de Estrutura de Dados – Árvore trie

**Autores:** Lucas Keller da Silva e Matheus Soares Ouriques

## Descrição

Programa interativo de terminal que mantém um dicionário de palavras em memória usando uma **trie N-ária** (árvore de prefixos) e oferece:

- **Autocomplemento por prefixo:** dado um prefixo, lista até 3 palavras conhecidas que começam com ele, das mais consultadas para as menos consultadas.
- **Aprendizado de palavras:** se nenhuma palavra conhecida começa com o termo pesquisado, o sistema oferece inseri-lo na árvore em tempo de execução.
- **Persistência:** o dicionário é carregado de `dicionario.txt` ao iniciar e salvo no mesmo arquivo ao encerrar.
- **Contador de frequência:** cada palavra guarda quantas vezes foi escolhida nas sugestões, e as mais populares aparecem primeiro.
- **Remoção de palavras:** permite excluir termos cadastrados incorretamente, apagando da árvore os nós que deixam de ser necessários.

## Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| `trie.py` | Classes `NoTrie` e `Trie` (estrutura de dados e algoritmos) |
| `main.py` | Interface de terminal (menu, busca, aprendizado, remoção, persistência) |
| `dicionario.txt` | Dicionário de palavras, uma por linha, no formato `palavra;frequencia` |
| `README.md` | Esta documentação |
| `.gitignore` | Lista de arquivos e pastas que o Git não deve versionar |

## Como executar

Requer Python 3. Na pasta do projeto:

```
python main.py
```

O arquivo `dicionario.txt` deve estar na mesma pasta de onde o programa é executado. Se ele não existir, o programa inicia com a árvore vazia e o cria ao encerrar.

**Importante:** o dicionário só é salvo ao sair pela opção `0` (ou com `Ctrl+C`). Fechar a janela do terminal diretamente não salva as alterações.

### Menu

```
1 - Buscar / autocompletar
2 - Inserir palavra
3 - Listar todas as palavras
4 - Remover palavra
0 - Salvar e sair
```

- **1 - Buscar / autocompletar:** pede um prefixo e mostra até 3 sugestões numeradas, com o número de consultas de cada uma. O usuário pode digitar o número de uma sugestão (conta como uma consulta à palavra) ou apertar Enter para pular. Se nenhuma palavra começa com o prefixo, o programa pergunta se deve aprendê-lo como palavra nova.
- **2 - Inserir palavra:** cadastra uma palavra diretamente.
- **3 - Listar todas as palavras:** mostra todas as palavras da árvore, em ordem alfabética, com suas frequências.
- **4 - Remover palavra:** remove uma palavra cadastrada.
- **0 - Salvar e sair:** grava o dicionário em `dicionario.txt` e encerra.

### Exemplo de uso

Com o `dicionario.txt` inicial (77 palavras, todas com frequência 0):

```
77 palavra(s) carregada(s) de dicionario.txt.
Opção: 1
Digite o prefixo: ca
Sugestões (mais consultadas primeiro):
  1 - cabelo (consultas: 0)
  2 - cachorro (consultas: 0)
  3 - cadeira (consultas: 0)
Número da sugestão escolhida (Enter para pular): 2
Consulta registrada.

Opção: 1
Digite o prefixo: cad
Sugestões (mais consultadas primeiro):
  1 - cadeira (consultas: 0)
  2 - caderno (consultas: 0)
Número da sugestão escolhida (Enter para pular): 2
Consulta registrada.

Opção: 1
Digite o prefixo: cad
Sugestões (mais consultadas primeiro):
  1 - caderno (consultas: 1)
  2 - cadeira (consultas: 0)
Número da sugestão escolhida (Enter para pular): 1
Consulta registrada.

Opção: 1
Digite o prefixo: ca
Sugestões (mais consultadas primeiro):
  1 - caderno (consultas: 2)
  2 - cachorro (consultas: 1)
  3 - cabelo (consultas: 0)
Número da sugestão escolhida (Enter para pular):

Opção: 1
Digite o prefixo: zebra
Nenhuma palavra conhecida começa com 'zebra'.
Deseja que o sistema aprenda esta palavra? (s/n): s
Palavra 'zebra' aprendida.

Opção: 4
Digite a palavra a remover: zebra
Palavra removida.

Opção: 0
77 palavra(s) salva(s) em dicionario.txt.
```

## Como a Trie funciona

Cada nó guarda **um caractere** (a chave no dicionário do nó pai) e uma coleção de filhos. Palavras com o mesmo prefixo compartilham o caminho inicial. Exemplo com `amor`, `amarelo`, `casa`, `carro` e `cachorro`:

```
raiz
├── a
│   └── m
│       ├── o ── r*            (amor)
│       └── a ── r ── e ── l ── o*   (amarelo)
└── c
    ├── a
    │   ├── s ── a*            (casa)
    │   ├── r ── r ── o*       (carro)
    │   └── c ── h ── o ── r ── r ── o*   (cachorro)
```

`*` marca um nó de **fim de palavra**.

A árvore é **N-ária**: em vez de um array de 26 ponteiros, cada nó usa um dicionário Python (`self.filhos`), que cria apenas os ponteiros para os caracteres que realmente existem.

## Classes e métodos

### `NoTrie`

| Atributo | Descrição |
|---|---|
| `filhos` | Dicionário `{caractere: NoTrie}` com os nós seguintes |
| `eh_fim_de_palavra` | `True` se o caminho até este nó forma uma palavra válida |
| `frequencia` | Quantas vezes a palavra foi escolhida nas sugestões (só tem significado nos nós de fim de palavra) |

### `Trie` (`trie.py`)

| Método | Descrição |
|---|---|
| `inserir(palavra)` | Insere a palavra criando os nós necessários. Retorna `True` se a palavra era nova; `False` se já existia, se é vazia, se contém espaços ou se contém `;` |
| `buscar_prefixo(prefixo)` | Percorre a árvore pelo prefixo e retorna o nó do último caractere, ou `None` se o prefixo não existe (ou é vazio) |
| `autocompletar(prefixo, limite=3)` | Localiza o prefixo, coleta todas as palavras da subárvore com suas frequências e devolve as `limite` primeiras, da maior frequência para a menor (empates em ordem alfabética). Lista vazia se o prefixo não existe |
| `_coletar_com_frequencia(no, prefixo, resultado)` | Busca em profundidade a partir de um nó, guardando pares `(palavra, frequência)` de todas as palavras encontradas |
| `_coletar_palavras(no, prefixo, resultado)` | Busca em profundidade a partir de um nó, visitando os filhos em ordem alfabética e guardando as palavras encontradas |
| `listar_palavras()` | Retorna todas as palavras da árvore, em ordem alfabética |
| `existe_palavra(palavra)` | Verifica se a palavra completa está cadastrada (e não apenas como prefixo de outra) |
| `registrar_consulta(palavra)` | Soma 1 à frequência da palavra. Retorna `False` se a palavra não existe (ou é só um prefixo) |
| `obter_frequencia(palavra)` | Retorna a frequência da palavra, ou 0 se ela não existe |
| `remover(palavra)` | Desmarca o fim de palavra, zera a frequência e apaga da árvore os nós que ficaram sem filhos e sem marcar outra palavra. Retorna `False` se a palavra não existe |
| `carregar_dicionario(caminho)` | Lê o arquivo e insere as palavras na árvore, restaurando as frequências; retorna quantas palavras novas foram inseridas |
| `salvar_dicionario(caminho)` | Grava todas as palavras da árvore no arquivo, uma por linha, no formato `palavra;frequencia`; retorna quantas foram gravadas |
| `normalizar(palavra)` | Remove espaços das extremidades e converte para minúsculas |

### Funções da interface (`main.py`)

| Função | Descrição |
|---|---|
| `buscar_e_aprender(trie)` | Opção 1: pede o prefixo, mostra as sugestões, registra a consulta da sugestão escolhida e, se não houver resultados, oferece aprender a palavra |
| `inserir_palavra(trie)` | Opção 2: cadastra uma palavra digitada |
| `listar_todas(trie)` | Opção 3: lista todas as palavras com suas frequências |
| `remover_palavra(trie)` | Opção 4: remove uma palavra cadastrada |
| `main()` | Carrega o dicionário, executa o laço do menu e salva o dicionário ao encerrar |

## Decisões de projeto

- **Normalização:** todas as palavras e prefixos são convertidos para minúsculas e têm espaços das extremidades removidos, então `Casa`, `CASA` e ` casa ` são a mesma palavra.
- **Uma palavra por entrada:** entradas vazias ou com espaços no meio são rejeitadas. O caractere `;` também, pois é o separador usado no arquivo.
- **Ordem das sugestões:** as palavras são ordenadas por frequência (maior primeiro) e, em caso de empate, em ordem alfabética. Para que uma palavra popular não fique de fora, o autocompletar coleta toda a subárvore do prefixo antes de cortar nas 3 primeiras.
- **O que conta como consulta:** a frequência de uma palavra aumenta quando o usuário a escolhe entre as sugestões, como acontece com o teclado de um celular. Palavras recém-aprendidas começam com frequência 0.
- **Aprendizado com confirmação:** quando o prefixo não tem nenhuma palavra associada, o programa pergunta antes de inserir. O que foi digitado é cadastrado como palavra completa, e a confirmação evita cadastrar erros de digitação.
- **Remoção com poda:** ao remover uma palavra, os nós que ficam sem filhos e sem marcar o fim de outra palavra são apagados. Assim, o prefixo de uma palavra removida deixa de existir na árvore, e remover uma palavra que é prefixo de outra (como `car` em relação a `carro`) não apaga nenhum nó.
- **Salvamento garantido:** o dicionário é salvo em um bloco `finally`, inclusive se o programa for interrompido com Ctrl+C.
- **Separação de responsabilidades:** `trie.py` não faz nenhuma entrada/saída de terminal; toda a interação fica em `main.py`.

## Complexidade

Sendo `L` o tamanho da palavra ou prefixo:

| Operação | Custo |
|---|---|
| `inserir` | O(L) |
| `buscar_prefixo` | O(L) |
| `existe_palavra` | O(L) |
| `remover` | O(L) |
| `registrar_consulta` / `obter_frequencia` | O(L) |
| `autocompletar` | O(L) para localizar o prefixo, mais o percurso de toda a subárvore do prefixo e a ordenação das palavras encontradas |
| `listar_palavras` | Proporcional ao número de nós da árvore |
| `salvar_dicionario` | Igual a `listar_palavras`, mais O(L) por palavra para consultar a frequência |

O custo de busca, inserção e remoção depende só do tamanho da palavra, e não da quantidade de palavras cadastradas.

## Persistência

- **Formato:** texto simples em UTF-8, uma palavra por linha, no formato `palavra;frequencia` (por exemplo, `castelo;2`).
- **Ao iniciar:** cada linha é normalizada e inserida na árvore, e a frequência é restaurada. Linhas sem frequência (apenas `palavra`) também são aceitas e entram com frequência 0. Linhas vazias, duplicadas ou com espaços na palavra são ignoradas, e uma frequência que não seja um número é tratada como 0. Um BOM no início do arquivo (comum em editores do Windows) é ignorado.
- **Ao encerrar:** o arquivo é sobrescrito com todas as palavras da árvore em ordem alfabética, cada uma com sua frequência.

## Funcionalidades extras

Além das operações principais exigidas, foram implementadas as duas melhorias sugeridas no enunciado e algumas outras para melhorar a utilização e a confiabilidade do programa:

- **Contador de frequência:** cada palavra guarda quantas vezes foi escolhida nas sugestões, e as mais populares são exibidas primeiro. A frequência é gravada no arquivo e restaurada na próxima execução.
- **Remoção de palavras:** permite excluir termos cadastrados incorretamente, com poda dos nós que deixam de ser necessários.
- **Normalização de palavras:** converte automaticamente os caracteres para minúsculas e remove espaços nas extremidades, evitando o cadastro de palavras duplicadas por diferenças de escrita.
- **Validação de entradas:** impede a inserção de palavras vazias, de expressões com espaços entre palavras e de palavras com `;`.
- **Verificação de palavras existentes:** o método `existe_palavra()` permite verificar se uma palavra completa está cadastrada, diferenciando-a de um prefixo.
- **Limite personalizável de sugestões:** permite definir quantas palavras o autocompletar deve retornar, mantendo três sugestões como padrão.
- **Confirmação de aprendizado:** solicita a autorização do usuário antes de cadastrar uma palavra desconhecida, evitando inserções indesejadas.
- **Listagem completa das palavras:** disponibiliza uma opção no menu para visualizar todas as palavras armazenadas na árvore, com suas frequências.
- **Salvamento em caso de interrupção:** utiliza um bloco `finally` para executar o salvamento mesmo quando o programa é interrompido pelo usuário com `Ctrl+C`.

## Limitações

- Letras acentuadas são tratadas como caracteres diferentes das letras sem acento (`acao` e `ação` são palavras distintas).
- A ordem alfabética segue a tabela de caracteres, então, em uma mesma posição, as letras acentuadas vêm depois das letras sem acento (por exemplo, `lápide` aparece depois de `livro`).
- A frequência só aumenta quando o usuário escolhe uma sugestão; digitar uma palavra completa sem escolher a sugestão não conta como consulta.
- As alterações só são gravadas ao encerrar o programa; se ele for fechado de forma abrupta (por exemplo, fechando a janela), as alterações da sessão se perdem.
