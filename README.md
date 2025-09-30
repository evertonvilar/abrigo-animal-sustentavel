# Sistema de Gestão para Abrigos de Animais

## Problema e Justificativa
Os abrigos de animais em Fortaleza enfrentam dificuldades na gestão de adoções, doações, voluntariado e controle de estoque. 
Atualmente, muitos processos são manuais, o que gera ineficiência e falta de transparência.

## Objetivos do Sistema
- Apoiar abrigos na gestão de animais disponíveis para adoção
- Facilitar o processo de doações financeiras e de insumos
- Organizar o cadastro e atividades de voluntários
- Controlar estoque de alimentos, medicamentos e materiais
- Promover a adoção responsável e reduzir o abandono de animais

## Escopo
O sistema será multiplataforma (web e mobile), contemplando módulos de:
- Cadastro de Animais
- Cadastro de Usuários (adotantes, voluntários, doadores, administradores)
- Gestão de Adoções
- Gestão de Doações
- Gestão de Voluntariado
- Controle de Estoque

## Visão Geral da Arquitetura
A arquitetura proposta será composta por:
- **Frontend**: React Native (mobile) e ReactJS (web)
- **Backend**: Python (Flask)
- **Banco de Dados**: PostgreSQL (produção) e SQLite (desenvolvimento)
- **APIs**: REST com documentação Swagger/OpenAPI

![Arquitetura do Sistema](assets/arquitetura.png)

## Tecnologias Propostas
- React Native / ReactJS
- Flask (Python)
- PostgreSQL / SQLite
- Swagger / OpenAPI
- Figma (prototipação)
- Draw.io / dbdiagram (modelagem)

## Cronograma (Etapa 2 - N708)
| Etapa | Atividade | Prazo |
|-------|-----------|-------|
| 1 | Configuração inicial do projeto | Semana 1 |
| 2 | Implementação do backend (APIs) | Semanas 2-3 |
| 3 | Implementação frontend (mobile/web) | Semanas 4-6 |
| 4 | Integração backend-frontend | Semana 7 |
| 5 | Testes e validação | Semanas 8-9 |
| 6 | Entrega final | Semana 10 |

## Integrante
- Everton Reinaldo Vilar - Matrícula: 2415495
