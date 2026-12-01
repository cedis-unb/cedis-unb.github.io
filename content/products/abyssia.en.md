---
author: CEDIS
title: "AbyssIA"
date: 2026-12-01T09:00:00-03:00
language: en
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
summary: Gamified web platform, developed as a bachelor's thesis with academic support from CEDIS, for introductory teaching of the fundamentals of large language models (LLMs), with an exploration trail, quizzes, challenges, collectible relics, a journal, and mind maps.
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
## Project Description

**AbyssIA** is a gamified web platform for introductory teaching of the fundamentals of **large language models (LLMs)**. The product is being developed by **Israel Thalles Dutra dos Santos** as his bachelor's thesis in Software Engineering, under the supervision of Prof. {{< link-interno "/people/sergio_freitas" "Sergio Freitas" >}}, with academic support from the **Center for Studies, Development, and Innovation in Software (CEDIS)**, bringing together artificial intelligence education, gamification, and active learning.

The platform is available at [https://abyssia.cedis.tec.br](https://abyssia.cedis.tec.br), in Portuguese, and organizes learning as a **journey of archaeological exploration**. The student takes the role of an explorer who travels through the layers of an abyss in search of the knowledge of a lost civilization. Content about artificial intelligence and LLMs is part of the expedition's progression rather than presented in isolation. The platform's motto is "A viagem além do desconhecido" (The journey beyond the unknown).

## Project Objectives

The project's main objectives are:

- to support introductory teaching of fundamental LLM concepts, such as tokens, attention, the transformer architecture, and prompt engineering;
- to integrate theoretical content, interactive activities, challenges, and progression mechanisms in a single digital experience;
- to align the gamification techniques with the motivational profile of the target audience, assessed with the Octalysis framework; and
- to provide an experimental basis for teaching, research, and outreach initiatives supported by CEDIS in gamification and artificial intelligence.

## How the gamification was planned

The design of the experience started from an assessment of the target audience's motivational profile, using a questionnaire based on the **Octalysis** framework, which yielded 84 valid responses. Four motivators predominated: development and accomplishment, epic meaning and calling, empowerment of creativity and feedback, and unpredictability and curiosity.

Based on this result, ten gamification techniques were selected (names translated from the thesis, which is written in Portuguese):

- **Development and accomplishment:** badges, progress bar, boss fight, and winning the prize.
- **Epic meaning and calling:** narrative, "destiny child", and "co-author".
- **Empowerment of creativity and feedback:** "clear skies" (*céu de brigadeiro*) and boosters.
- **Unpredictability and curiosity:** easter eggs.

## Resources and Features

- **Exploration map.** The learning trail is an illustrated path with points of interest of five types: theory, curiosity, quiz, surprise, and challenge.
- **Learning activities.** Theory and curiosity locations present the concepts; quizzes offer four options and immediate feedback; and, at the end of each layer, boss challenges propose problem situations that require applying what was studied.
- **Progression and rewards.** The explorer earns experience points, levels up, and finds collectible relics, kept in the backpack.
- **Exploration journal.** When a theory location is completed, the concept is automatically recorded in the journal, where the student can add their own interpretation.
- **Mind maps.** From the journal, the student organizes concepts in cards and connects them with arrows.
- **Character.** On first access, the student chooses a character with a thematic specialty: writer, researcher, or relic collector.
- **Account and privacy.** Access is by e-mail and password or by a single-use magic link. Users can delete their own account and associated data. The interface has light and dark themes.

## Technology

The application was developed in **Elixir**, with **Phoenix Framework** and **Phoenix LiveView**, and uses **PostgreSQL** with the Ecto library for data persistence. It is deployed in **Docker** containers.

The simulation activities do not run real language models: they reproduce certain behaviors in a controlled and predictable way.

## Visual identity

AbyssIA's visual identity has a main logo, a compact version, and a version for colored backgrounds. Orange is the accent color, and the interface uses the Klee One SemiBold typeface. The logo was created by Matheus Henrick Dutra dos Santos, as a voluntary contribution to the project.

{{< imgc src="featured/abyssia-identidade-visual.webp" alt="Three variations of the AbyssIA logo: the main one, with the letters of AbyssIA inside white and orange hexagons on a dark background; the compact version, an orange hexagon with the letter A; and the all-white version, on an orange background." >}}

## Current stage

The platform is deployed and functional. Evaluating its usability, user engagement, and contribution to learning is the next stage of the work.

## Academic Link and Support

- Israel Thalles Dutra dos Santos (product development as part of the bachelor's thesis)
- Prof. {{< link-interno "/people/sergio_freitas" "Sergio Freitas" >}} (academic supervision)
- Matheus Henrick Dutra dos Santos (logo design, as a voluntary contribution)
- CEDIS and the University of Brasília (institutional and academic support)

## Access

The system can be accessed at [AbyssIA](https://abyssia.cedis.tec.br).
