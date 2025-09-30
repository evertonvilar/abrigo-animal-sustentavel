# Arquitetura do Sistema

## Descrição Geral
O sistema será composto por frontend multiplataforma, backend em Flask e banco de dados PostgreSQL. 
As interações serão realizadas por meio de APIs REST documentadas em Swagger.

## Componentes
- **Frontend Web**: ReactJS
- **Frontend Mobile**: React Native
- **Backend**: Flask (Python)
- **Banco de Dados**: PostgreSQL (produção) / SQLite (desenvolvimento)
- **APIs REST**: JSON + JWT

## Padrões Arquiteturais
- MVC (Model-View-Controller)
- REST API
- Autenticação via JWT

## Decisões Técnicas
- React Native e ReactJS para garantir multiplataforma
- Flask pela simplicidade e leveza na criação de APIs
- PostgreSQL para produção pela robustez e escalabilidade
- SQLite para desenvolvimento pela simplicidade

## Diagrama de Arquitetura
![Arquitetura](../assets/arquitetura.png)
