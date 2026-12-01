---
author: CEDIS
title: "AbyssIA"
date: 2026-12-01T09:00:00-03:00
language: pt
product_language: pt
id: abyssia
status: active
project: project_inovacao_digital_gamificacao
areas:
- gamification
- ai
- nlp
- active_learning
responsible:
- sergio_freitas
publications: []
weight: 7
featured_image: "../assets/images/featured/abyssia-logo.webp"
summary: Plataforma web gamificada, desenvolvida em TCC com apoio acadêmico do CEDIS, para o ensino introdutório dos fundamentos dos grandes modelos de linguagem (LLMs), com trilha de exploração, quizzes, desafios, relíquias colecionáveis, diário e mapas mentais.
authorimage: ../assets/images/global/author.webp
categories:
- products
- sergio_freitas
- project_inovacao_digital_gamificacao
tags:
- app
- gamification
- ai
- nlp
- active_learning
- project_inovacao_digital_gamificacao
---
## Descrição do Projeto

O **AbyssIA** é uma plataforma web gamificada para o ensino introdutório dos fundamentos dos **grandes modelos de linguagem (LLMs)**. O produto é desenvolvido por **Israel Thalles Dutra dos Santos** em seu trabalho de conclusão de curso em Engenharia de Software, sob orientação do Prof. {{< link-interno "/people/sergio_freitas" "Sergio Freitas" >}}, com apoio acadêmico do **Centro de Estudos, Desenvolvimento e Inovação em Software (CEDIS)**, articulando ensino de inteligência artificial, gamificação e aprendizagem ativa.

A plataforma está disponível em [https://abyssia.cedis.tec.br](https://abyssia.cedis.tec.br) e organiza o aprendizado como uma **jornada de exploração arqueológica**. O estudante assume o papel de um explorador que percorre as camadas de um abismo em busca dos saberes de uma civilização perdida. Os conteúdos sobre inteligência artificial e LLMs fazem parte da progressão da expedição, em vez de aparecerem isolados. O lema da plataforma é "A viagem além do desconhecido".

## Objetivos do Projeto

O projeto tem como principais objetivos:

- apoiar o ensino introdutório de conceitos fundamentais dos LLMs, como tokens, atenção, arquitetura de transformadores e engenharia de prompts;
- integrar conteúdo teórico, atividades interativas, desafios e mecanismos de progressão em uma mesma experiência digital;
- alinhar as técnicas de gamificação ao perfil motivacional do público-alvo, levantado com o framework Octalysis; e
- oferecer uma base experimental para ações de ensino, pesquisa e extensão apoiadas pelo CEDIS nas áreas de gamificação e inteligência artificial.

## Como a gamificação foi planejada

A concepção da experiência partiu de um levantamento do perfil motivacional do público-alvo, feito com um questionário baseado no framework **Octalysis**, que obteve 84 respostas válidas. Predominaram quatro motivadores: desenvolvimento e realização, significado épico e chamado, empoderamento da criatividade e feedback, e imprevisibilidade e curiosidade.

A partir desse resultado, foram selecionadas dez técnicas de gamificação:

- **Desenvolvimento e realização:** emblemas ou insígnias, barra de progresso, luta contra o chefe e ganhar o prêmio.
- **Significado épico e chamado:** narrativa, filho do destino e coautor.
- **Empoderamento da criatividade e feedback:** céu de brigadeiro e impulsionadores.
- **Imprevisibilidade e curiosidade:** easter eggs.

## Recursos e Funcionalidades

- **Mapa de exploração.** A trilha de aprendizagem é um caminho ilustrado com pontos de interesse de cinco tipos: teoria, curiosidade, quiz, surpresa e desafio.
- **Atividades de aprendizagem.** Os locais de teoria e curiosidade apresentam os conceitos; os quizzes trazem quatro alternativas e retorno imediato; e, ao fim de cada camada, os desafios do chefe propõem situações-problema que exigem aplicar o que foi estudado.
- **Progressão e recompensas.** O explorador acumula pontos de experiência, sobe de nível e encontra relíquias colecionáveis, guardadas na mochila.
- **Diário de exploração.** Ao concluir um conteúdo teórico, o conceito é registrado automaticamente no diário, onde o estudante pode acrescentar a própria interpretação.
- **Mapas mentais.** A partir do diário, o estudante organiza os conceitos em cartões e os relaciona com setas.
- **Personagem.** No primeiro acesso, o estudante escolhe uma personagem com especialidade temática: escritor, pesquisador ou colecionador de relíquias.
- **Conta e privacidade.** O acesso é feito por e-mail e senha ou por link mágico de uso único. O próprio usuário pode excluir o cadastro e os dados associados. A interface tem tema claro e escuro.

## Tecnologia

A aplicação foi desenvolvida em **Elixir**, com **Phoenix Framework** e **Phoenix LiveView**, e usa **PostgreSQL** com a biblioteca Ecto para a persistência dos dados. A implantação é feita em contêineres **Docker**.

As atividades de simulação não executam modelos de linguagem reais: elas reproduzem determinados comportamentos de maneira controlada e previsível.

## Identidade visual

A identidade visual do AbyssIA tem um logotipo principal, uma versão compacta e uma versão para fundos coloridos. O laranja é a cor de destaque, e a interface usa a tipografia Klee One SemiBold. O logotipo foi criado por Matheus Henrick Dutra dos Santos, em contribuição voluntária ao projeto.

{{< imgc src="featured/abyssia-identidade-visual.webp" alt="Três variações do logotipo do AbyssIA: a principal, com as letras de AbyssIA dentro de hexágonos brancos e laranja sobre fundo escuro; a versão compacta, um hexágono laranja com a letra A; e a versão toda branca, sobre fundo laranja." >}}

## Estágio atual

A plataforma está implantada e funcional. A avaliação de sua usabilidade, do engajamento dos usuários e de sua contribuição para a aprendizagem é a etapa seguinte do trabalho.

## Vinculação Acadêmica e Apoio

- Israel Thalles Dutra dos Santos (desenvolvimento do produto no TCC)
- Prof. {{< link-interno "/people/sergio_freitas" "Sergio Freitas" >}} (orientação acadêmica)
- Matheus Henrick Dutra dos Santos (criação do logotipo, em contribuição voluntária)
- CEDIS e Universidade de Brasília (apoio institucional e acadêmico)

## Acesso

O sistema pode ser acessado em [AbyssIA](https://abyssia.cedis.tec.br).
