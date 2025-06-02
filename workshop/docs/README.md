# CLI de Manipulação de Dados de Vinhos

Este projeto fornece uma interface de linha de comando (CLI) para transformar e manipular dados de um arquivo CSV de vinhos. Utiliza apenas a biblioteca padrão do Python e o pacote `pandas` para operações com DataFrame.

## Sumário

- [Descrição](#descrição)
- [Instalação](#instalação)
- [Uso](#uso)
- [Comandos Disponíveis](#comandos-disponíveis)
- [Exemplos](#exemplos)
- [Sobre os Dados](#sobre-os-dados)
- [Contribuindo](#contribuindo)
- [Licença](#licença)

## Descrição

A CLI permite aplicar transformações comuns em conjuntos de dados de vinhos, como remoção de colunas, filtragem por notas, codificação one-hot, limpeza de texto e conversão de tipos de dados. É ideal para uso em pipelines de dados ou automação de tarefas de pré-processamento.

## Instalação

1. Clone o repositório:
    ```sh
    git clone https://github.com/seu-usuario/seu-repo.git
    cd seu-repo/workshop
    ```

2. Crie e ative um ambiente virtual na pasta `.venv`:
    ```sh
    python3 -m venv .venv
    source .venv/bin/activate
    ```

3. Instale as dependências usando o arquivo `requirements.txt`:
    ```sh
    pip install -r requirements.txt
    ```
    ```

## Uso

Execute a CLI com o Python, especificando o comando desejado e os arquivos de entrada/saída:

```sh
python main.py <comando> <input.csv> <output.csv>
```

Use `-h` ou `--help` para ver o menu de ajuda:

```sh
python main.py --help
```

## Comandos Disponíveis

- `drop_notes`: Remove a coluna 'notes' do DataFrame.
- `select_high_ratings`: Seleciona linhas onde a coluna 'rating' é 90 ou superior.
- `drop_and_one_hot_encode_red_wine`: Codifica 'Red Wine' em uma coluna binária e remove 'variety'.
- `remove_newlines_carriage_returns`: Remove quebras de linha e retornos de carro das colunas de texto.
- `convert_ratings_to_int`: Converte a coluna 'rating' de float para inteiro.
- `process`: Executa todas as transformações acima em sequência.

## Exemplos

1. Remover a coluna 'notes':
    ```sh
    python main.py drop_notes train.csv saida.csv
    ```

2. Selecionar linhas com classificações altas:
    ```sh
    python main.py select_high_ratings train.csv saida.csv
    ```

3. Codificação one-hot para 'Red Wine':
    ```sh
    python main.py drop_and_one_hot_encode_red_wine train.csv saida.csv
    ```

4. Remover quebras de linha:
    ```sh
    python main.py remove_newlines_carriage_returns train.csv saida.csv
    ```

5. Converter coluna 'rating' para inteiro:
    ```sh
    python main.py convert_ratings_to_int train.csv saida.csv
    ```

6. Executar o pipeline completo:
    ```sh
    python main.py process train.csv transformed_train.csv
    ```

## Sobre os Dados

Os dados estão no arquivo `train.csv` e contêm as seguintes colunas:

- `notes`: Notas de texto sobre o vinho.
- `rating`: Nota do vinho (numérica).
- `variety`: Variedade do vinho (ex: 'Red Wine').

O arquivo de saída, como `transformed_train.csv`, terá as colunas transformadas conforme os comandos aplicados.

## Contribuindo

Contribuições são bem-vindas! Siga os passos:

1. Faça um fork do repositório.
2. Crie uma branch (`git checkout -b minha-feature`).
3. Faça suas alterações.
4. Envie um pull request.

## Licença

Este projeto está licenciado sob a Licença MIT. Veja o arquivo [LICENSE](../LICENSE) para detalhes.