# Project 05 - Flask RealWorld

- **Repositório:** [flask-realworld-example-app](https://github.com/gothinkster/flask-realworld-example-app)
- **Linguagem:** Python
- **Framework:** Flask
- **API consumida:** RealWorld API
- **Endpoint:** `/api/articles`
- **Método HTTP:** `GET`
- **Arquivo de integração:** `$(System.Collections.Hashtable.filePath)`
- **Função/componente responsável:** `$(System.Collections.Hashtable.function)`

## Trecho real de código

```python
$([System.String]::Join('', (System.Collections.Hashtable.code.Split("
").Select({ "
" +  })))
```

## Explicação técnica

A rota aceita filtros opcionais de tag, author e favorited, retornando os dados dos artigos no formato JSON.

Essa implementação representa a camada de backend do contrato da API RealWorld, permitindo consultar artigos e aplicar filtros conforme os parâmetros enviados na requisição HTTP.
