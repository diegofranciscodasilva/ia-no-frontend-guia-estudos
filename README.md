# 📚 Miniguia de Estudos: Desenvolvimento Web & Fundamentos HTTP

Este repositório contém o projeto final desenvolvido para o desafio "Entendendo o Desafio: Caderno Temático no NotebookLM" do Bootcamp da **DIO (Digital Innovation One)** em Inteligência Artificial.

O objetivo deste projeto é utilizar a Inteligência Artificial, especificamente a ferramenta **NotebookLM** do Google, como um copiloto de aprendizagem ativa para explorar, organizar e consolidar conhecimentos sobre os pilares fundamentais do desenvolvimento web.

---

## 📸 Visão Geral do Projeto no NotebookLM

Abaixo está uma captura de tela do meu caderno temático configurado no NotebookLM, mostrando as fontes selecionadas e o resumo inicial gerado pela IA.

![Interface do NotebookLM mostrando o Caderno Temático](./notebooklm-screenshot.png)

---

## 🎯 1. Contexto e Objetivos

**Assunto:** Desenvolvimento Web Moderno, Protocolo HTTP e Acessibilidade Digital.

Como estudante de desenvolvimento, percebi que, embora existam muitos tutoriais práticos, a compreensão profunda dos fundamentos técnicos (como o tráfego de dados na rede e as regras de acessibilidade) é o que diferencia um desenvolvedor júnior de um profissional maduro.

**Meus Objetivos de Estudo:**
1.  **Dominar o Protocolo HTTP:** Entender a anatomia exata de uma requisição e resposta para diagnosticar problemas de rede.
2.  **Integrar Acessibilidade desde o Início:** Aprender a usar diretrizes W3C/WCAG e ARIA para criar interfaces inclusivas.
3.  **Fluxo de Dados no Front-end:** Compreender a relação entre a manipulação do DOM pelo JavaScript e a troca de dados com o servidor.
4.  **Uso de IA como Ferramenta de Estudo:** Documentar o processo de engenharia de prompts para extrair o melhor conhecimento das fontes curadas.

---

## 🗂️ 2. Curadoria de Fontes

Para garantir a qualidade das respostas da IA, selecionei fontes abertas e de alta autoridade na área de desenvolvimento web. Abaixo estão algumas das fontes principais que foram carregadas no NotebookLM:

1.  **MDN Web Docs - A Anatomia de uma Requisição HTTP:** (Excelente para o objetivo #1).
2.  **Vercel Blog - AI SDK:** Explora a fronteira entre IA e Front-end.
3.  **W3C/WCAG - ARIA Authoring Practices Guide:** Base para acessibilidade digital (Objetivo #2).
4.  **Ceweb.br:** Traduções e materiais sobre diretrizes de acessibilidade no contexto brasileiro.
5.  *(Adicione aqui os links para as outras fontes que aparecem na sua imagem, como o link da MDN ou W3C, se você os tiver)*.

---

## 🧠 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Nesta seção, documento como refinei minhas interações com o NotebookLM para obter respostas mais técnicas e precisas.

### Estratégia de Prompts

Eu utilizei a estratégia de **Atribuição de Papel** e **Contextualização Limite**.

* **Prompt Genérico (Baixo Resultado):**
    > *"O que é HTTP?"*
    > *Resultado:* Uma resposta enciclopédica, mas pouco útil para um desenvolvedor.

* **Prompt Estruturado (Resultado Nota 10):**
    > *"Atue como um Engenheiro de Software Sênior revisando um código Front-end. Com base apenas nas fontes 'MDN - Anatomia de uma Requisição HTTP', descreva os 4 componentes principais de uma requisição HTTP e dê um exemplo prático de como eles se aplicam a uma chamada 'fetch()' em JavaScript."*
    > *Resultado:* A IA focou nos detalhes técnicos das fontes e conectou com o contexto prático de código que pedi.

### "Cicatrizes" (Dificuldades e Aprendizados)

* **Acessibilidade vs. Opinião:** No início, perguntei à IA "qual a melhor prática de acessibilidade?". A resposta foi genérica. Tive que refazer o prompt para: "Segundo as diretrizes da W3C/WCAG nas fontes fornecidas, quais são as 3 regras não-negociáveis para acessibilidade em formulários?".
* **Limitação da Fonte:** O NotebookLM é excelente em manter o foco nas fontes, mas às vezes ele se recusa a responder se a informação não estiver *exatamente* lá. Aprendi que é preciso garantir que as fontes curadas cubram todos os tópicos do meu objetivo.

---

## 🛠️ 4. Miniguia de Estudo (Entrega Final)

### 📝 Resumo Estruturado do Assunto

Com base nas 30 fontes curadas, o NotebookLM consolidou os seguintes pontos:

* **Fundamentos Web:** A web funciona através de um modelo cliente-servidor, onde o protocolo HTTP rege a troca de mensagens. O front-end (HTML, CSS, JS) estrutura e estiliza a interface que o usuário vê, manipulando o DOM para interatividade.
* **Anatomia HTTP:** Uma requisição é composta por um Método (GET, POST), uma URL, Cabeçalhos (Headers) e um Corpo (Body). A resposta contém um Código de Status (ex: 200, 404) e os dados solicitados.
* **Acessibilidade como Pilar:** A acessibilidade digital não é um "extra", mas uma exigência legal e ética. O uso correto de ARIA e WCAG garante que usuários com diferentes capacidades (visuais, cognitivas) possam utilizar a aplicação.

### 📕 Glossário de Conceitos Chave

* **DOM (Document Object Model):** A representação em árvore do HTML que o JavaScript pode alterar em tempo real.
* **WCAG (Web Content Accessibility Guidelines):** Conjunto de diretrizes internacionais que definem como tornar o conteúdo web acessível.
* **ARIA (Accessible Rich Internet Applications):** Um conjunto de atributos que ajuda a tornar o conteúdo e aplicativos web mais acessíveis a pessoas com deficiência.

### 🚀 Prompts Reutilizáveis para Revisão Futura

Estes prompts podem ser usados no meu NotebookLM a qualquer momento para revisar ou aprofundar:

1.  *"Crie um quiz de 5 perguntas (nível médio) sobre códigos de status HTTP baseado nas fontes da MDN."*
2.  *"Atue como um especialista em acessibilidade. Analise o seguinte resumo de fontes da W3C e destaque as diferenças entre acessibilidade para deficiência visual e cognitiva."*
3.  *"Resuma o artigo da Vercel sobre AI SDK focando em como ele pode ser integrado a um projeto React."*

---

**Desenvolvido com 💙 para o Bootcamp da DIO.**
