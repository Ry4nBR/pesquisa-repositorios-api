# Project 07 - MovieSwiftUI

- **Repositório:** [Dimillian/MovieSwiftUI](https://github.com/Dimillian/MovieSwiftUI)
- **Linguagem:** Swift
- **Framework:** SwiftUI
- **API consumida:** The Movie Database (TMDb) API
- **Endpoint:** `movie/popular`
- **Método HTTP:** GET
- **Arquivo de integração:** Não identificado no conteúdo fornecido.
- **Função/componente responsável:** Serviço de comunicação com a API TMDb.

## Trecho real de código

Trecho de código-fonte não disponibilizado.

## Explicação técnica

O aplicativo utiliza a API The Movie Database (TMDb) para consultar informações sobre filmes populares.

A integração constrói uma URL direcionada ao endpoint `movie/popular`, utilizando o método HTTP GET e adicionando a chave de API necessária para autenticação.

A resposta da API é recebida em formato JSON e decodificada em modelos tipados da linguagem Swift.

Esses modelos permitem organizar e manipular as informações dos filmes, como títulos, sinopses, imagens e demais detalhes do catálogo.

O SwiftUI utiliza os dados obtidos para apresentar dinamicamente as informações na interface do aplicativo.

Essa abordagem separa a comunicação com serviços externos da apresentação visual, facilitando a manutenção e a organização do código.