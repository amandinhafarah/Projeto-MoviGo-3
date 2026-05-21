# 🎬 Movi Go

O **Movi Go** é uma aplicação web fictícia desenvolvida com o objetivo de aprofundar, consolidar e colocar em prática os estudos em **HTML5** e **CSS3**. Este projeto funcionou como um laboratório pessoal para compreender a fundo o comportamento dos elementos no ecossistema web, explorando o posicionamento, a semântica e a responsividade.

---

## 🎯 Objetivo do Projeto

A principal intenção deste projeto foi ir além da teoria de tutoriais, aplicando os conceitos na prática e entendendo detalhadamente onde e como cada elemento se organiza no navegador. Foi um exercício focado em solucionar desafios comuns de layout, entender a fundo o *Box Model* e dominar o alinhamento moderno com **Flexbox**.

A engenharia do código foi orientada para responder a questões essenciais como:
* Como estruturar componentes complexos (como barras de navegação que contêm menus e botões)?
* Como garantir que os elementos se alinhem de forma elegante sem depender de margens estáticas e pixels fixos que quebram o design?
* Como construir uma experiência fluida que reorganiza os elementos de forma totalmente diferente no desktop e no mobile?

---

## 🚀 Conceitos e Recursos Implementados

O projeto reflete uma evolução sólida na escrita de código Front-End, destacando:

### 📑 Estruturação e Semântica (HTML5)
* Criação de uma estrutura limpa e hierárquica usando tags semânticas chaves.
* Implementação de uma arquitetura modular dividindo o cabeçalho (`<header>`), navegação (`<nav>`) e o miolo principal da aplicação (`<main>`).
* Organização inteligente de menus através de listas não ordenadas (`<ul>`), otimizando a acessibilidade.

### 🎨 Arquitetura de Estilo e Alinhamento (CSS3)
* **Masterização de Flexbox:** Uso extensivo de `display: flex` nos containers Pais para gerenciar o alinhamento dos elementos Filhos. Aplicação prática de `justify-content` para distribuição de espaço e `align-items: center` para alinhamento vertical perfeito.
* **Consolidação do Box Model:** Uso do reset global com `box-sizing: border-box` para um controle previsível de `padding` e `margin`.
* **Design de Interface Moderna:** Estilização avançada de componentes interativos, incluindo estados de botões (`:hover` e `:active`) com paletas de cores sofisticadas (`#61c94c`, `#161A49`).
* **Responsividade Avançada (@media):** Criação de uma Media Query cirúrgica para telas de até `900px` que redefine completamente a experiência do usuário:
  * O menu de navegação tradicional é ocultado de forma elegante.
  * O fluxo do layout muda de linha para coluna (`flex-direction: column`).
  * Uso estratégico da propriedade `order` para garantir o empilhamento semântico correto no mobile (colocando o texto em primeiro plano e a imagem logo em seguida).
  * Adaptação fluida de tipografias e imagens para garantir que nenhum elemento estoure as bordas da tela.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estruturação semântica de toda a interface.
* **CSS3:** Estilização, tipografia integrada (Poppins), transições de estados e responsividade.
* **VS Code:** Ambiente de desenvolvimento para codificação e organização dos arquivos.

---

## 🧠 Aprendizado e Evolução Técnico

O desenvolvimento do *Movi Go* foi um marco para consolidar a mentalidade de engenharia de CSS. A transição de posicionamentos rígidos baseados em pixels para um ecossistema fluido guiado por Flexbox e larguras percentuais (`width: 90%` no mobile) permitiu entender como construir interfaces profissionais e totalmente preparadas para o mercado real.

---

## 👤 Desenvolvedora

* **Amanda de Oliveira Farah** - *Focada no domínio de tecnologias front-end e arquitetura de design responsivo.* 🚀
