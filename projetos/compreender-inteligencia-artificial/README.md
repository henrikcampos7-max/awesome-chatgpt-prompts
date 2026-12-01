# Compreender a Inteligência Artificial

Projeto editorial de um e-book em português do Brasil sobre fundamentos de IA, aplicações práticas e avaliação de resultados, voltado para leitores sem experiência técnica.

## Referências do projeto

| Projeto | Versão vinculada | Uso editorial |
| --- | --- | --- |
| [Receita de prompts para criar e-book](https://github.com/mikaelboff/receita-de-prompts-para-criar-ebook) | `3cc4dcc2cec1f80a43731ebd883b489481c7784a` | Planejamento do sumário, dos capítulos e da arte da capa. |
| [Prompts Recipe to Create an Ebook](https://github.com/felipeAguiarCode/prompts-recipe-to-create-a-ebook) | `1b92e62605f46134c5c4e00f5ff4ee9ecc98b09d` | Linguagem introdutória, títulos específicos, exemplos e diagramação. |

Os dois repositórios foram vinculados como submódulos em `referencias/`. Os arquivos continuam em seus repositórios de origem, com a autoria e o histórico correspondentes.

Para clonar o repositório e carregar as duas referências em uma única cópia local, use o comando abaixo.

```bash
git clone --recurse-submodules https://github.com/henrikcampos7-max/awesome-chatgpt-prompts.git
```

Em uma cópia existente, use este comando a partir da raiz.

```bash
git submodule update --init --recursive
```

## Estrutura editorial

O guia começa com modelos, dados e treinamento. Depois, aborda IA generativa, multimodalidade, busca em documentos, agentes e prompts. Os capítulos seguintes trazem aplicações no estudo e no trabalho, proteção de dados, revisão de resultados e um projeto de sete dias.

Os arquivos comerciais do e-book ficam na pasta local de produção.
