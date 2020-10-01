## How to contribute to this project?

To contribute to this project, please follow the steps below.

## 1. Create an issue to your request or choose an issue already defined

The easiest way to contribute to this project is by creating an issue. On the issues page, you will have 4 issues templates options to suggest a contribution: Feature request (To request a new feature), Documentation (to request a documentation update in README, new usage examples, wikis, etc), Bug report (to report bugs), and Test requests (to request tests for a feature). Please choose one issue template and describe what do you really want in detail, use images, and code snippets if needed. Be clear in your request, and is not necessary to delete titles in the issues templates.   

If your contribution is for an issue already defined, please ignore this step.

## 2. Fork this project in <https://github.com/Dirack/vfsa/fork>

This is an open-source project, distributed bellow the GPL3 License. When you fork it, you automatically agree with the terms and conditions of the GPL3. So, before you push your contributions to this project, fork it, and read the usage license. 

## 3. Create a _branch_ for your contribution (name it using gitflow).

In your forked version of this project create a new branch. The branch name should be a reference to the issue you created in step 1 in the following way ('ID' means the issue id number):

- For an issue of the type _Feature request_, the branch name should be 'feature/issue/ID' 
- For an issue of the type _Documentation request_, the branch name should be 'documentation/issue/ID' 
- For an issue of the type _Test request_, the branch name should be 'test/issue/ID' 
- For an issue of the type _Bug report_, the branch name should be 'hotfix/issue/ID'

The default branch (master) and development branch names follow the rules below:

- The development branch is opened by the repository's administrator, and its name is 'develop/VERSION' ('VERSION' means the current tag version being developed, example 1.1.0)
- The default branch is master and only the repository's administrator can modify it

The branch merge follows _gitflow_ rules:

- These branches are opened and merged in the current development branch: feature, documentation, and test.

- These branches are opened and merged in master: develop, and hotfix.

- The branch master receives modifications from develop and bug corrections from hotfix

- The branch develop receives modifications from any other branch, include bug corrections from master

## 4. Do clear _commit_ messages (a title with 50 characters and two paragraphs of text)

The commit history is so important as its content. This repository standard for commit messages is a maximum of 50 characters title and a maximum of 2 paragraphs of text in the commit message describing the modification. _Pull Requests_ with insufficient commit history will be rejected.

References to other commits are allowed and wanted, it is done adding the commit hash in the commit message.
And a reference to the issue is required, it is done adding #ID ('ID' means issue id number) in the title of the commit message or text. Please check out the example below with a reference to issue 3 and commit 228cc06:

```
Program morse - send email through terminal #3

Morse uses sendemail to send email messages through bash terminal.
The interface is based on Dialog now. This commit resolves dependencies
problems in commit 228cc06
```


Se a modificação for muito pequena (como o valor de uma variável, ou uma linha de código) o commit poderá ter
apenas o título da mensagem de commit. Porém, para modificações mais significativas os commits devem ter
título e mensagens como descrito nos parágrafos anteriores.

Evite comentar o código para explicar a lógica de suas modificações, isto pode ser feito
nas mensagens de commit mais extensivamente. Se a sua explicação for muito longa (mais de dois parágrafos),
é melhor dividir as alterações em mais commits com mensagens mais claras e curtas.

Utilize nomes de variáveis e funções claros e com contexto, de preferência camelCase para funções
e caixa alta para nomes de variáveis.
Exemplo, 'ARQUIVO_TEMP' é melhor que 'TMP', ou 'NOME_USUARIO' é melhor que 'NOME'.
E 'formataNomeDiretorio' é melhor que 'fmtdir'.

Outra prática importante é adicionar cabeçalhos aos seus códigos fonte, seguindo o template
abaixo:

```sh
#!/bin/bash
#
# nomeDoPrograma (Shell Script)
#
# Dependências: -lynx. Utilize 'sudo apt-get install lynx' para instalar.
#
# Objetivo: Baixar arquivos SConstruct da página do MADAGASCAR para a pasta atual
# no formato correto do SConstruct.
# 
# Site: http://www.dirackslouge.online
#
# Versão 1.0
#
# Programador: Rodolfo A. C. Neves 30/06/2019
# 
# Email (Manutenção): rodolfo_profissional@hotmail.com
# 
# Licença: GPL-3.0 <https://www.gnu.org/licenses/gpl-3.0.txt>.
```

## 5. Do _Push_ of your contribution to this repository

Basta utilizar o comando a seguir para fazer o push das suas alterações já commitadas para a branch correspondente no seu fork  do repositório:

```sh
~$ git push origin feature/issue/3
```

Depois de fazer o push para o seu fork do repositório, faça o pull request para a branch correspondente deste repositório, seguindo a regra descrita no passo 3.

## 6. Create a new _Pull Request_ with a clear description of your contribution

O seu Pull Request deve ter uma descrição mais detalhada das modificações e do propósito delas,
utilize imagens e trechos de código para detalhar a sua contribuição sempre que possível.

Acrescentar exemplos de uso e testes automatizados ao seu Pull Request aumenta a probabilidade de aceitação.
Não esqueça de documentar estes testes e exemplos em arquivos README e agrupá-los em um diretório
separado.

Se forem testes automatizados, descreva o resultado esperado, o teste e o critério utilizado para a validação.