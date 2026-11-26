# Project 03 - Spring Boot RealWorld

- **Repositório:** [spring-boot-realworld-example-app](https://github.com/gothinkster/spring-boot-realworld-example-app)
- **Linguagem:** Java
- **Framework:** Spring Boot
- **API consumida:** RealWorld API
- **Endpoint:** `/articles`
- **Método HTTP:** `GET`
- **Arquivo de integração:** `$(System.Collections.Hashtable.filePath)`
- **Função/componente responsável:** `$(System.Collections.Hashtable.function)`

## Trecho real de código

```java
$([System.String]::Join('', (System.Collections.Hashtable.code.Split("
").Select({ "
" +  })))
```

## Explicação técnica

O controller recebe parâmetros de consulta opcionais, como tag, author e favorited, e retorna a lista de artigos recentes no formato JSON.

Essa implementação segue o contrato da RealWorld API, permitindo consultar artigos e aplicar filtros por meio de parâmetros enviados na requisição HTTP GET.
