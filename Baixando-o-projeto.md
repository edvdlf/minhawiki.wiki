# Baixando o projeto passo a passo.
 ✔️ Neste tópico, descreveremos o passo a passo para você baixar o projeto, instalar e configurar o cypress, de forma a deixá-lo funcionando corretamente.
> O projeto de automação encontra-se na pasta CI/Integration, do projeto [taxone_taxautomation_fastax](https://github.com/tr/taxone_taxautomation_fasttax/tree/dev). 

1. Abra o navegador
2. Acesse a URL https://github.com/tr/taxone_taxautomation_fasttax/tree/dev
   Obs: Você precisa ter permissões para acessar este repositório.
3. Caso voce seja um desenvolvedor que irá dar manutenção no codigo do projeto, Faça um **CLONE** do mesmo, caso esteja baixando apenas para realizar o 
   teste de regressão localmente, então baixe o arquivo zipado.

4. No projeto, clique no botão **Code**, escolha uma opção de clone (HTTPS ou SSH) e copie o link de clone do projeto

> Para detalhes sobre como criar e configurar uma chave SSH no GitHub, leia a [documentação oficial](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/about-ssh).

5. Em seu terminal de linha de comando (em uma pasta onde você armazene seus projetos de software, por exemplo: c:\\tr_git), execute o comando `git clone [cole-o-link-copiado-aqui]`. Deverá ser algo assim: 
![image](https://user-images.githubusercontent.com/18580710/218596963-aaa01eb1-2439-432a-80cd-791b8d70986f.png)


6. Após o clone do projeto, acesse o diretório recém clonado (ex.: `cd /tr_git/taxone_taxautomation_fasttax`).

> **Obs.:** Dentro do diretório `cypress-basico-v2/`, você terá os sub-diretórios `.git/` (diretório oculto), `lessons/` e `src/`, e os arquivos `.gitignore` (arquivo oculto), `LICENSE`, `package.json` e `README.md`.
>
> Dentro do diretório `src/`, você terá os arquivos `index.html`, `privacy.html`, `script.js` e `style.css`, os quais são o código-fonte da aplicação em teste.

## Instalação e inicialização do [Cypress](https://cypress.io) 🌲

1. Na raiz do projeto, execute o comando `npm install cypress@9.5.1 --save-dev` (ou `npm i cypress@9.5.1 -D` para a versão curta)
2. Logo após, execute o comando `npx cypress open` para abrir o Cypress pela primeira vez
3. Por fim, com o _Test Runner_ aberto, delete os exemplos criados automaticamente, crie um arquivo chamado `CAC-TAT.spec.js` e feche o _Test Runner_.

> **Obs. 2:** Quando inicializado pela primeira vez, o Cypress automaticamente cria o arquivo `cypress.json` e o diretório `cypress/`, com os sub-diretórios `fixtures/`, `integration/`, `plugins/` e `support/`, com seus respetivos arquivos (com exceção dos exemplos, que acabamos de deletar).

## Configurações extra

1. Atualize o arquivo `cypress.json` conforme abaixo.

```json
{
  "pluginsFile": false,
  "viewportHeight": 880,
  "viewportWidth": 1280
}
```

> 👨‍🏫 Com isso, estamos "dizendo ao Cypress" que:
>
> - Não vamos usar o arquivo de plugins (o qual é criado automaticamente e não precisaremos durante  o curso)
> - Iremos sobrescrever a altura e largura do [_viewport_ padrão do Cypress](https://docs.cypress.io/api/commands/viewport#Defaults)

2. Delete o diretório `cypress/plugins/`, visto que este não será necessário durante o curso.

3. Pronto!


> Proxima etapa:
>
> Clique em: [Estrutura-do-projeto](https://github.com/edvdlf/minhawiki/wiki/Estrutura-do-projeto) para a próxima etapa do tutorial.

