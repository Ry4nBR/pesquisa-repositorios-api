# Atividade 01 - Aula 04

## Pesquisa e análise de 10 repositórios

Este projeto reúne a pesquisa, a clonagem e a análise de 10 repositórios públicos do GitHub que utilizam APIs. A atividade teve como objetivo identificar linguagens, frameworks, bibliotecas HTTP, endpoints, métodos HTTP e formas de integração em aplicações reais.

Foram analisados tanto projetos que disponibilizam APIs REST quanto aplicações que consumem serviços externos. Entre os serviços externos estudados estão a RealWorld API, a API do The Movie Database (TMDb), a API OpenWeatherMap e a API REST do GitHub.

## Projetos analisados

| Nº | Repositório | Linguagem | Framework | API analisada |
|---:|---|---|---|---|
| 01 | [gothinkster/realworld](https://github.com/gothinkster/realworld) | TypeScript / Playwright | API Contract + testes de browser | RealWorld API |
| 02 | [lujakob/nestjs-realworld-example-app](https://github.com/lujakob/nestjs-realworld-example-app) | TypeScript | NestJS | RealWorld API |
| 03 | [gothinkster/spring-boot-realworld-example-app](https://github.com/gothinkster/spring-boot-realworld-example-app) | Java | Spring Boot | RealWorld API |
| 04 | [gothinkster/laravel-realworld-example-app](https://github.com/gothinkster/laravel-realworld-example-app) | PHP | Laravel | RealWorld API |
| 05 | [gothinkster/flask-realworld-example-app](https://github.com/gothinkster/flask-realworld-example-app) | Python | Flask | RealWorld API |
| 06 | [mutoe/vue3-realworld-example-app](https://github.com/mutoe/vue3-realworld-example-app) | TypeScript | Vue 3 + Fetch | RealWorld API |
| 07 | [Dimillian/MovieSwiftUI](https://github.com/Dimillian/MovieSwiftUI) | Swift | SwiftUI | The Movie Database API |
| 08 | [bizz84/open_weather_example_flutter](https://github.com/bizz84/open_weather_example_flutter) | Dart | Flutter + HTTP | OpenWeatherMap API |
| 09 | [Shashank02051997/WeatherApp-Android](https://github.com/Shashank02051997/WeatherApp-Android) | Kotlin | Android + Retrofit | OpenWeatherMap API |
| 10 | [ming1016/SwiftPamphletApp](https://github.com/ming1016/SwiftPamphletApp) | Swift | SwiftUI + URLSession | GitHub REST API |

## Critérios da análise

Para cada repositório, foram observados:

- linguagem e framework utilizados;
- biblioteca ou recurso responsável pelas chamadas HTTP;
- endpoint ou URL base da API;
- método HTTP utilizado;
- tipo de resposta esperado;
- finalidade da integração;
- localização do código responsável pela comunicação;
- tratamento de dados, autenticação e parâmetros, quando aplicável.

## Estrutura do repositório

- [ANALISE_PROJETOS.md](ANALISE_PROJETOS.md) - análise consolidada, tabela comparativa, conclusão e referências.
- [pesquisa-projetos.md](pesquisa-projetos.md) - seleção inicial dos 10 repositórios.
- [repositorios-clonados.md](repositorios-clonados.md) - relação dos repositórios clonados.
- [validacao-final.md](validacao-final.md) - checklist e estado da integração das alterações.
- [analise-projeto-01.md](analise-projeto-01.md) a [analise-projeto-10.md](analise-projeto-10.md) - análise individual de cada projeto.
- [projetos-analisados/](projetos-analisados) - cópias locais dos projetos utilizados na pesquisa.

## Tecnologias identificadas

Os repositórios apresentam diferentes tecnologias e arquiteturas:

- TypeScript com NestJS, Vue 3, Fetch API e Playwright;
- Java com Spring Boot;
- PHP com Laravel;
- Python com Flask;
- Dart com Flutter e HTTP;
- Kotlin com Android e Retrofit;
- Swift com SwiftUI e URLSession;
- JSON como formato predominante das respostas das APIs.

Os métodos HTTP encontrados incluem principalmente `GET` para consulta de dados. Os projetos mais completos também apresentam operações `POST`, `PUT` e `DELETE` conforme o contrato de uma API REST.

## Principais aprendizados

A atividade demonstrou que APIs podem atuar tanto no backend quanto no frontend e em aplicativos mobile. Os principais pontos observados foram:

- a necessidade de construir URLs e enviar parâmetros corretamente;
- o uso de bibliotecas HTTP específicas de cada linguagem ou framework;
- a utilização de JSON para representar dados de entrada e saída;
- a importância de autenticação em APIs públicas e privadas;
- a separação entre comunicação externa e lógica de interface;
- o tratamento de respostas, filtros, paginação e erros;
- a utilização de APIs em arquiteturas web, mobile e testes automatizados.

## Organização do Git

O trabalho foi organizado em branches de feature para as etapas de pesquisa, clonagem, análise individual e documentação. As alterações relacionadas à entrega foram reunidas na branch `develop`, enquanto `main` permanece como a branch estável da release.
