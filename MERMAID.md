## 🏗️ Arquitetura da Solução - Mundo Geek

Este diagrama representa o fluxo de dados e a organização modular da API, conforme os requisitos de divisão de responsabilidades.

```mermaid
graph TD
    Client[Cliente / Postman] -->|Requisição HTTP| Server[server.ts]
    Server -->|Usa| IndexRoutes[routes/indexRoutes.ts]
    
    IndexRoutes --> CatRoutes[routes/categoriaRoutes.ts]
    IndexRoutes --> ProdRoutes[routes/produtoRoutes.ts]

    subgraph Validação
        CatRoutes --> ValMid[middlewares/validateMiddleware.ts]
        ValMid -->|Consulta| Schemas[validates/ categoriaSchema.ts <br/> produtoSchema.ts]
    end

    subgraph Camada de Controle e Negócio
        ValMid -->|Dados Válidos| Controllers[controllers/ CategoriaController.ts <br/> ProdutoController.ts]
        Controllers --> Services[services/ CategoriaService.ts <br/> ProdutoService.ts]
    end

    subgraph Camada de Dados
        Services --> Entities[entities/ Categoria.ts <br/> Produto.ts]
        Entities --> DataSource[database/dataSource.ts]
        DataSource <--> DB[(PostgreSQL)]
    end

    Services -->|Sucesso/Erro| Controllers
    Controllers -->|JSON + Status HTTP| Client
```
