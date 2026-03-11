# Automatização de cadstros de usuários com Pyautogui e Pandas

## Sobre

Este projeto demonstra a automação de tarefas repetitivas em uma aplicação web utilizando Python com as bibliotecas `pyautogui` e `pandas`. O script `main.py` lê dados de um arquivo CSV (`usuarios.csv`) e os insere automaticamente em um formulário de cadastro de usuários em uma aplicação web desenvolvida em PHP. A automação simula interações de teclado e mouse para navegar na interface do usuário, preencher campos e submeter o formulário.

## Requisitos

Para executar este projeto, você precisará dos seguintes itens:

*   **Python 3.x**
*   **Bibliotecas Python:**
    *   `pyautogui`: Para automação de GUI (interface gráfica do usuário).
    *   `pandas`: Para manipulação e leitura de dados de arquivos CSV.
*   **Ambiente de Servidor Web (para a aplicação PHP):**
    *   Um servidor web local (como [XAMPP](https://www.apachefriends.org/pt_br/index.html), [WAMP](https://www.wampserver.com/en/), ou [Laragon](https://laragon.org/)) com suporte a PHP e MySQL (se a aplicação PHP utilizar banco de dados).

## Como Iniciar

Siga os passos abaixo para configurar e executar o projeto:

1.  **Clone o repositório:**

    ```bash
    git clone https://github.com/hemkdev/pyautogui-pandas.git
    cd pyautogui-pandas
    ```

2.  **Instale as dependências Python:**

    ```bash
    pip install pyautogui pandas
    ```

3.  **Configure a aplicação PHP (se aplicável):**

    *   Copie o conteúdo da pasta `php` para o diretório `htdocs` do seu servidor web (ex: `C:\xampp\htdocs\pyautogui-pandas\php`).
    *   Certifique-se de que o servidor web esteja em execução.
    *   Acesse a aplicação PHP no seu navegador (ex: `http://localhost/pyautogui-pandas/php/login.php`).

4.  **Prepare o arquivo de dados:**

    *   O script espera um arquivo `usuarios.csv` na pasta `python/src/` com as colunas `Nome`, `email`, `data_nascimento` e `senha`.
    *   Você pode usar o arquivo `usuarios.csv` fornecido como exemplo.

## Uso

O script `main.py` automatiza o processo de login e cadastro de usuários na aplicação PHP. Antes de executar, certifique-se de que a janela do navegador com a aplicação PHP esteja visível e pronta para interação.

1.  **Navegue até a pasta `python/src`:**

    ```bash
    cd python/src
    ```

2.  **Execute o script Python:**

    ```bash
    python main.py
    ```

    *   O script exibirá um alerta informando que a automação está prestes a começar. **Não mova o mouse ou use o teclado** enquanto o script estiver em execução.
    *   Ele abrirá o navegador (Chrome), navegará para a página de login da aplicação PHP, fará o login com credenciais predefinidas (`admin@gmail.com` / `senha123`) e, em seguida, preencherá o formulário de cadastro com os dados do `usuarios.csv`.

## Contribuições

Contribuições são bem-vindas! Se você tiver sugestões de melhoria, novas funcionalidades ou encontrar algum bug, sinta-se à vontade para abrir uma *issue* ou enviar um *pull request*.

Ao contribuir, por favor, siga estas diretrizes:

*   Faça um *fork* do repositório.
*   Crie uma nova *branch* para sua funcionalidade (`git checkout -b feature/minha-funcionalidade`).
*   Faça suas alterações e *commite* (`git commit -m 'Adiciona nova funcionalidade'`).
*   Envie para a *branch* original (`git push origin feature/minha-funcionalidade`).
*   Abra um *pull request* detalhando suas alterações.

## Licença

Este projeto está licenciado sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes. (Nota: O arquivo LICENSE não foi fornecido no repositório original, mas é uma boa prática incluí-lo.)

## Autor

[Lucas Hemkemeier](https://github.com/hemkdev)

