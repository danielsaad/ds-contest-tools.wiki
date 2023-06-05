# Estrutura do projeto

A estrutura de arquivos do projeto foi definida com o objetivo de empacotar a ferramenta e criar uma CLI correspondente. A organização de pastas é a seguinte:

- `LICENSE`: Arquivo de licença do projeto.
- `README.md`: Arquivo de apresentação do projeto.
- `pyproject.toml`: Arquivo de configuração que define o conteúdo, metadados e dependências do pacote. Optou-se por utilizar o `pyproject.toml` em vez do `setup.py`, seguindo os novos padrões definidos na [PEP 621](https://packaging.python.org/en/latest/specifications/declaring-project-metadata/#declaring-project-metadata).
- `MANIFEST.in`: Arquivo que especifica quais arquivos devem ser incluídos no pacote.
- `ds_contest_tools/`: Pasta que contém o código fonte da ferramenta.
- `run.py`: Arquivo de inicialização da CLI, sem a necessidade de instalar o pacote.
- `legacy_converter.py`: Arquivo que contém a função responsável pela conversão de problemas legados para o novo formato de problemas da ferramenta.

# Estrutura dos problemas

A estrutura dos problemas foi projetada visando facilitar a criação de novos problemas e o uso da ferramenta. Ao iniciar um problema, a estrutura de pastas e arquivos a serem utilizados é a seguinte:

- `src/`: Pasta que deve conter as soluções, geradores, validadores, interatores (se aplicável) e verificadores do problema.
  - As soluções devem ser definidas no arquivo `problem.json` para que a ferramenta possa reconhecê-las. Isso permite dividir as soluções em categorias específicas.
  - Os validadores, interatores e verificadores devem seguir nomes padrão para que a ferramenta possa identificá-los corretamente, dispensando a necessidade de especificar seus nomes no arquivo `problem.json`.
  - A linha de comando para executar os geradores, juntamente com seus argumentos, deve ser incluída no arquivo `script.sh`, que será executado pela ferramenta.
- `statement/`: Pasta que deve conter o enunciado do problema. Está dividida em vários arquivos para facilitar a edição do enunciado.
- `Makefile`: Arquivo contendo comandos para compilar e executar os binários do problema.
- `problem.json`: Arquivo que contém informações do problema, como nome, descrição, limites de tempo e memória, entre outros.
- `maratona.cls`: Arquivo que contém a classe LaTeX para gerar o PDF do problema.

Além disso, a ferramenta suporta dois tipos de problemas: interativos e não interativos. A diferença entre eles é que problemas interativos incluem um arquivo `interactor.cpp` e um arquivo `interactor.tex` para a geração do enunciado.

# Estrutura dos módulos

A estrutura dos módulos foi projetada visando facilitar a criação de novos módulos e o uso da ferramenta. Nessa estrutura, os arquivos presentes no diretório da pasta `ds_contest_tools` são responsáveis pelo processamento dos comandos. Por outro lado, os arquivos localizados na pasta `parsers` configuram a CLI e utilizam os arquivos do `ds_contest_tools` para processar os comandos.

Essa organização permite adicionar novos comandos e módulos à ferramenta sem a necessidade de alterar os arquivos existentes. Caso seja necessário realizar alguma modificação, é possível fazê-lo de forma isolada, sem afetar outros arquivos.

Além disso, as pastas `Maratona` e `files` contêm arquivos auxiliares da ferramenta, como a classe LaTeX para a geração do PDF do problema e a estrutura de pastas dos problemas.

# Estrutura dos parsers

Os arquivos de parser são organizados em duas funções principais: `add_parser` e `process_command`. A função `add_parser` define os argumentos a serem utilizados pelo parser para um determinado comando, enquanto a função `process_command` processa os argumentos e chama as funções correspondentes do módulo `ds_contest_tools`.

Além disso, existe um arquivo chamado `common.py` que contém funções comuns a todos os parsers. Essas funções incluem a função responsável por instanciar os caminhos necessários e a função que verifica se as dependências estão devidamente instaladas.

# Estrutura dos módulos de processamento

## `boca.py`

Este módulo contém as funções responsáveis pela conversão de um problema para o formato BOCA, incluindo a criação do pacote BOCA e a compactação do pacote.

## `checker.py`



## `config.py`

Este módulo contém as funções e constantes necessárias para a configuração de certos parâmetros da ferramenta, como a definição de informações do PDF.

## `contest.py`

Este módulo engloba as funções responsáveis pela geração de maratonas a partir de um conjunto de problemas. Ele permite a criação de PDFs da maratona, pacotes BOCA e arquivos de entrada e saída do conjunto de problemas.

## `ds_contest_tools.py`

Este módulo reúne os parsers responsáveis pela criação dos comandos da ferramenta e pela execução das funções correspondentes a cada comando. 

Essa estrutura permite a adição de novos parsers sem a necessidade de modificar os arquivos existentes.

## `fileutils.py`

Este módulo contém funções relacionadas à manipulação de arquivos utilizados pela ferramenta, como cópia de diretórios e nomeação de arquivos.

## `htmlutils.py`



## `jsonutils.py`

Este módulo contém funções para a leitura e escrita de arquivos JSON.

## `latexutils.py`

Este módulo engloba funções responsáveis pela criação dos arquivos LaTeX necessários para a geração de PDFs, como arquivos de tutorial e de enunciado.

## `logger.py`

Este módulo trata das funções relacionadas ao registro de logs da ferramenta, como a criação de arquivos e a escrita nos logs. 

## `metadata.py`

Este módulo contém as classes utilizadas para a construção de problemas, como a classe `Paths`, que armazena os caminhos para os arquivos do problema, e a classe `Solution`, que contém as informações de uma solução utilizadas na criação do relatório da ferramenta.

## `pdfutils.py`

Este módulo engloba funções relacionadas à manipulação de arquivos PDF. A partir dos arquivos LaTeX gerados, é possível criar o PDF do problema e o PDF da maratona nesse módulo.

## `polygon_connection.py`

Este módulo é responsável por estabelecer a conexão entre a ferramenta e o Polygon. Contém funções relacionadas à comunicação com o Polygon, incluindo a obtenção de informações necessárias, o download de pacotes e a autenticação dos parâmetros das requisições.

## `polygon_converter.py`

Este módulo contém as funções responsáveis pela conversão de um problema do Polygon para o formato da ferramenta.

## `polygon_submitter.py`

Este módulo é utilizado para obter a lista de requisições a serem feitas ao Polygon. Contém funções responsáveis pela comunicação com o Polygon, reunindo todas as funções relacionadas a essa integração.

## `sqtpm.py`

Este módulo contém as funções de conversão de problemas para o formato SQTPM, incluindo a criação do pacote SQTPM.

## `toolchain.py`

Este módulo engloba as funções relacionadas à cadeia de ferramentas utilizadas pela ferrament

## `utils.py`

Este módulo contém funções auxiliares para a criação de problemas, como a verificação de arquivos e a conversão de objetos.