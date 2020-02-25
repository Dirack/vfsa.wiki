## How to contribute with this project?

Please follow the steps above:

**1. _fork_ the project in <https://github.com/Dirack/vfsa/fork>**

This is an open source project, distributed above GPL3 License. If you fork it, you automatically
agree with the terms disposed in this License.

**2. Create a _branch_ for your new feature.**

Use  a clear branch name with context. Example, 'feature/parseOutputProgramMorseinJSON' is better than
'feature/morse'.

Add headers in your source code or modify the existent ones following the template bellow:

```sh
#!/bin/bash
#
# programName (Shell Script)
#
# Dependencies: -lynx. Use 'sudo apt-get install lynx' to install.
#
# Purpose: Download SConstruct files from MADAGASCAR website.
# 
# Site: http://www.dirackslouge.online
#
# Version 1.0
#
# Programer: Rodolfo A. C. Neves 30/06/2019
# 
# Email (Maintenance): rodolfo_profissional@hotmail.com
# 
# License: GPL-3.0 <https://www.gnu.org/licenses/gpl-3.0.txt>.
```

**3. Faça o _commit_ com uma mensagem clara (título de no máximo 50 caracteres e dois parágrafos de texto).**

O histórico de commits é tão importante para este repositório quanto o conteúdo de suas modificações. O padrão
Aqui utilizado é de mensagens de commit com o título de no máximo 50 caracteres e um a dois parágrafos descrevendo cada modificação. _Pull Requests_ com histórico de commits insuficiente serão rejeitados.
Faça referências a outros commits e issues se for necessário.

Se a modificação for muito pequena (como o valor de uma variável, ou uma linha de código) o commit poderá ter
apenas o título da mensagem de commit. Porém, para modificações mais significativas os commits devem ter
título e mensagens como descrito no parágrafo anterior.

Evite comentar o código para explicar a lógica de suas modificações, isto pode ser feito
nas mensagens de commit mais extensivamente. Se a sua explicação for muito longa (mais de dois parágrafos),
é melhor dividir as alterações em mais commits com mensagens mais claras e curtas.

Utilize nomes de variáveis e funções claros e com contexto, em camelCase para funções
e caixa alta para variáveis.
Exemplo, 'ARQUIVO_TEMP' é melhor que 'TMP', ou 'NOME_USUARIO' é melhor que 'NOME'.
E 'formataNomeDiretorio' é melhor que 'fmtdir'.

A seguir um exemplo de commit padronizado:

```
Programa morse - enviar email pelo terminal

Morse utiliza o sendemail para enviar emails através do terminal. Sua
interface é baseada em Dialog, um programa que gera caixas de diálogo
interativas na tela do terminal.
```

**4. Faça o _Push_ das suas modificações no seu repositório.**

Basta utilizar o comando a seguir:

```sh
~$ git push origin master
```

**5. Crie um novo _Pull Request_ com uma descrição clara de suas modificações.**

O seu Pull Request deve ter uma descrição mais detalhada das modificações e do propósito delas,
utilize imagens e trechos de código para detalhar a sua contribuição sempre que possível.

Acrescentar exemplos de uso e testes ao seu Pull Request aumenta a probabilidade de aceitação.
Não esqueça de documentar estes testes e exemplos em arquivos README e agrupá-los em um diretório
separado.