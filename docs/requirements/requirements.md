# Requisitos do Sistema

## Requisitos Funcionais (RF)
- RF01: Permitir cadastro de animais (nome, idade, raça, estado de saúde, foto).
- RF02: Permitir cadastro de usuários (adotantes, voluntários, doadores, administradores).
- RF03: Registrar e gerenciar adoções de animais.
- RF04: Permitir registro de doações financeiras e materiais.
- RF05: Permitir que voluntários registrem disponibilidade e atividades.
- RF06: Gerenciar estoque de alimentos, medicamentos e materiais de uso do abrigo.
- RF07: Gerar relatórios de adoções, doações e atividades.

## Requisitos Não-Funcionais (RNF)
- RNF01: O sistema deve ser responsivo e multiplataforma (web e mobile).
- RNF02: O tempo de resposta deve ser inferior a 2 segundos em 95% das requisições.
- RNF03: O sistema deve garantir segurança dos dados com autenticação JWT.
- RNF04: O sistema deve ser escalável para atender múltiplos abrigos.

## Regras de Negócio
- RN01: Apenas administradores podem cadastrar e remover animais.
- RN02: A adoção só é efetivada após aprovação do administrador.
- RN03: Usuários devem ser validados para se tornarem adotantes ou voluntários.
- RN04: Doações devem ser registradas com recibo digital.

## Histórias de Usuário
- Como **adotante**, quero visualizar animais disponíveis para adoção.
- Como **voluntário**, quero registrar minha disponibilidade para ajudar no abrigo.
- Como **administrador**, quero gerenciar o estoque de alimentos e medicamentos.
- Como **doador**, quero registrar e acompanhar minhas doações.

## Perfis de Usuário
- Administrador
- Voluntário
- Adotante
- Doador
