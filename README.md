# 🚀 Analisador de Texto com Arquitetura de Microsserviços

[![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)](https://nextjs.org/)
[![.NET](https://img.shields.io/badge/.NET-8.0-blueviolet?logo=.net)](https://dotnet.microsoft.com/download/dotnet/8.0)
[![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)](https://www.python.org/)
[![spaCy](https://img.shields.io/badge/spaCy-NLP-blue)](https://spacy.io/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql)](https://www.postgresql.org/)

Bem-vindo ao repositório central do projeto Analisador de Texto NLP! Este projeto implementa uma aplicação full-stack completa, distribuída em uma arquitetura de microsserviços, para fornecer uma poderosa ferramenta de análise de texto baseada em Processamento de Linguagem Natural (NLP).

Este repositório atua como o "hub" que contém as referências para os três serviços independentes que compõem o ecossistema.

## ✨ Visão Geral e Funcionalidades

A aplicação permite que um usuário analise textos de forma inteligente para extrair informações e insights. O fluxo de trabalho é simples e poderoso: um usuário pode colar um texto, fornecer uma lista de palavras-chave e receber uma análise detalhada de quais termos foram encontrados, mesmo com variações linguísticas.

**Funcionalidades Implementadas:**
* **Interface Reativa e Intuitiva:** Frontend construído com Next.js e Material-UI, com uma experiência de usuário inspirada em ferramentas modernas como o Gemini.
* **Análise de Texto Inteligente:** Utiliza a biblioteca **spaCy** para identificar palavras-chave com base em seus lemas, lidando com plurais, conjugações verbais e variações.
* **Gerenciamento de Palavras-Chave:** O usuário pode adicionar palavras-chave dinamicamente a cada análise.
* **Biblioteca Persistente:** Funcionalidade para salvar palavras-chave em uma biblioteca global e importá-las em análises futuras, agilizando o trabalho.
* **Histórico Completo:** Todas as análises são salvas e podem ser revisitadas a qualquer momento através de uma barra lateral.

## 🏛️ Arquitetura do Ecossistema

A solução é dividida em três serviços distintos, cada um com uma responsabilidade clara, comunicando-se através de APIs REST.

* **Frontend (Next.js):** A camada de apresentação. É responsável por toda a interface do usuário, gerenciamento de estado local e por consumir a API do Backend.

* **Backend API (.NET):** O cérebro e orquestrador da aplicação. Ele gerencia a lógica de negócio, a autenticação (futuramente), a persistência de dados no PostgreSQL e faz a ponte com o serviço de NLP.

* **Serviço de NLP (Python/spaCy):** O especialista. Um microsserviço focado em uma única tarefa: receber texto e palavras-chave, e realizar o processamento de linguagem natural. 

## 🛠️ Pilha Tecnológica por Serviço

🌐 **Frontend:**	Next.js, React, TypeScript, Material-UI, Zustand, CSS Modules

⚙️ **Backend (Orquestrador):**	.NET 8, ASP.NET Core Web API, Entity Framework Core, PostgreSQL

🧠 **Serviço de NLP:**	Python 3, Flask, spaCy
