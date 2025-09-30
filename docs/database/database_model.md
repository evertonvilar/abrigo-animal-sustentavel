# Modelo de Dados

## Entidades Principais
- Usuário (id, nome, email, perfil, senha, telefone)
- Animal (id, nome, idade, raça, status, descrição, foto)
- Adoção (id, animal_id, usuario_id, data, status)
- Doação (id, usuario_id, tipo, valor, data)
- Voluntariado (id, usuario_id, atividade, data, horas)
- Estoque (id, item, quantidade, unidade)

## Diagrama ER
![Modelo ER](../assets/er_model.png)

## Dicionário de Dados
- **Usuário**: armazena informações dos usuários cadastrados
- **Animal**: armazena informações dos animais do abrigo
- **Adoção**: registra o processo de adoção
- **Doação**: registra contribuições financeiras e materiais
- **Voluntariado**: registra atividades e horas de voluntários
- **Estoque**: controla insumos do abrigo
