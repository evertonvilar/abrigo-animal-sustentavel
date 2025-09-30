# Especificação da API

## Autenticação
- JWT (JSON Web Token)

## Endpoints Principais

### Usuários
- POST /api/usuarios - Criar usuário
- GET /api/usuarios/{id} - Consultar usuário

### Animais
- POST /api/animais - Criar animal
- GET /api/animais - Listar animais
- GET /api/animais/{id} - Consultar animal

### Adoções
- POST /api/adocoes - Registrar adoção
- GET /api/adocoes - Listar adoções

### Doações
- POST /api/doacoes - Registrar doação
- GET /api/doacoes - Listar doações

### Voluntariado
- POST /api/voluntariado - Registrar atividade
- GET /api/voluntariado - Listar atividades

## Formatos de Resposta
Todas as respostas serão em JSON.

## Exemplos
```json
{
  "id": 1,
  "nome": "Rex",
  "idade": 3,
  "raca": "Vira-lata",
  "status": "Disponível"
}
```

