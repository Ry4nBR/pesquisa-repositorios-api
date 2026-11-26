ANÁLISE DE PROJETOS GITHUB COM CONSUMO DE APIs
Introdução

O objetivo desta atividade foi pesquisar, clonar e analisar 10 repositórios públicos do GitHub que utilizam APIs em cenários reais.

A API (Application Programming Interface) é uma interface de comunicação que permite que diferentes aplicações troquem dados e funcionalidades de forma padronizada. No contexto do desenvolvimento moderno, APIs são essenciais para integrar frontends, backends, serviços web, aplicativos mobile e sistemas externos.

A partir da análise do código-fonte, foi possível identificar a linguagem, o framework, a biblioteca de comunicação HTTP, o endpoint utilizado, o método do protocolo e a finalidade da integração. Essa abordagem ajuda a compreender como sistemas reais estruturam chamadas HTTP, tratam respostas JSON e conectam aplicações a serviços externos.

Tabela comparativa
Nº	Projeto GitHub	Linguagem	Framework	API consumida	Finalidade	Arquivo de integração
1	gothinkster/realworld	TypeScript/Playwright	API Contract + testes de browser	RealWorld API	Validar acesso à API pública	specs/e2e/health.spec.ts
2	lujakob/nestjs-realworld-example-app	TypeScript	NestJS	RealWorld API	Expor endpoints de artigos e usuários	src/article/article.controller.ts
3	gothinkster/spring-boot-realworld-example-app	Java	Spring Boot	RealWorld API	Expor endpoints REST para artigos	src/main/java/io/spring/api/ArticlesApi.java
4	gothinkster/laravel-realworld-example-app	PHP	Laravel	RealWorld API	Listar e persistir artigos	app/Http/Controllers/Api/ArticleController.php
5	gothinkster/flask-realworld-example-app	Python	Flask	RealWorld API	Implementar rotas de artigos e comentários	conduit/articles/views.py
6	mutoe/vue3-realworld-example-app	TypeScript	Vue 3 + Fetch	RealWorld API	Cliente frontend para autenticação e artigos	src/services/api.ts
7	Dimillian/MovieSwiftUI	Swift	SwiftUI	The Movie Database API	Listar filmes e consumir dados do TMDb	MovieSwift/Packages/Backend/Sources/Backend/services/APIService.swift
8	bizz84/open_weather_example_flutter	Dart	Flutter + HTTP	OpenWeatherMap API	Consultar clima por cidade	lib/src/api/api.dart
9	Shashank02051997/WeatherApp-Android	Kotlin	Android + Retrofit	OpenWeatherMap API	Exibir clima em Android	app/src/main/java/com/shashank/weatherapp/data/network/ApiInterface.kt
10	ming1016/SwiftPamphletApp	Swift	SwiftUI + URLSession	GitHub REST API	Consultar recursos do GitHub	SwiftPamphletApp/SharePackage/SMGitHub/Sources/SMGitHub/APIVM/GItHubReq.swift
Análise individual
1. RealWorld
Repositório: https://github.com/gothinkster/realworld
Linguagem: TypeScript
Framework: Playwright + contrato de API
API consumida: https://api.realworld.show/api
Finalidade: Verificar a disponibilidade da API pública do projeto.
Arquivo de integração: specs/e2e/health.spec.ts
Função responsável: test("API should be accessible")

Trecho real de código:

typescript
const response = await request.get('https://api.realworld.show/api/tags');
expect(response.ok()).toBeTruthy();


Explicação técnica:

O teste realiza uma requisição HTTP GET para o endpoint /api/tags e verifica se a API retorna uma resposta HTTP bem-sucedida. Dessa forma, valida a disponibilidade do serviço externo antes da continuidade dos testes da aplicação.

2. NestJS RealWorld
Repositório: https://github.com/lujakob/nestjs-realworld-example-app
Linguagem: TypeScript
Framework: NestJS
API consumida: RealWorld API
Finalidade: Expor endpoints de autenticação, artigos e comentários.
Arquivo de integração: src/article/article.controller.ts
Função responsável: findAll

Trecho real de código:

typescript
@Get()
async findAll(@Query() query): Promise<ArticlesRO> {
  return await this.articleService.findAll(query);
}


Explicação técnica:

O controlador mapeia requisições HTTP para consultas de artigos, utilizando decorators do NestJS e o serviço interno para recuperar os dados. O método findAll recebe parâmetros de consulta e retorna os artigos conforme os critérios informados.

3. Spring Boot RealWorld
Repositório: https://github.com/gothinkster/spring-boot-realworld-example-app
Linguagem: Java
Framework: Spring Boot
API consumida: RealWorld API
Finalidade: Implementar o backend REST para o projeto RealWorld.
Arquivo de integração: src/main/java/io/spring/api/ArticlesApi.java
Função responsável: getArticles

Trecho real de código:

java
@GetMapping
public ResponseEntity getArticles(
    @RequestParam(value = "offset", defaultValue = "0") int offset,
    @RequestParam(value = "limit", defaultValue = "20") int limit,
    @AuthenticationPrincipal User user) {
  return ResponseEntity.ok(articleQueryService.findRecentArticles(tag, author, favoritedBy, new Page(offset, limit), user));
}


Explicação técnica:

A classe utiliza a anotação @GetMapping para disponibilizar um endpoint HTTP GET. Os parâmetros de consulta permitem filtrar artigos por critérios como tag, author e favorited, retornando os resultados em JSON por meio do serviço responsável pela consulta.

4. Laravel RealWorld
Repositório: https://github.com/gothinkster/laravel-realworld-example-app
Linguagem: PHP
Framework: Laravel
API consumida: RealWorld API
Finalidade: Alimentar a API com operações sobre artigos.
Arquivo de integração: app/Http/Controllers/Api/ArticleController.php
Função responsável: index

Trecho real de código:

php
public function index(ArticleFilter $filter)
{
    $articles = new Paginate(Article::loadRelations()->filter($filter));
    return $this->respondWithPagination($articles);
}


Explicação técnica:

O controlador consulta o modelo Article, aplica os filtros recebidos e retorna os resultados em JSON por meio do método respondWithPagination. A implementação utiliza os recursos do Laravel para organizar consultas e paginação, seguindo o padrão da API RealWorld.

5. Flask RealWorld
Repositório: https://github.com/gothinkster/flask-realworld-example-app
Linguagem: Python
Framework: Flask
API consumida: RealWorld API
Finalidade: Atender rotas de leitura e escrita de artigos.
Arquivo de integração: conduit/articles/views.py
Função responsável: get_articles

Trecho real de código:

python
@blueprint.route('/api/articles', methods=('GET',))
@jwt_optional
@use_kwargs({'tag': fields.Str(), 'author': fields.Str(), 'favorited': fields.Str(), 'limit': fields.Int(), 'offset': fields.Int()})
def get_articles(tag=None, author=None, favorited=None, limit=20, offset=0):
    res = Article.query
    return res.offset(offset).limit(limit).all()


Explicação técnica:

A rota utiliza Flask e Marshmallow para receber parâmetros opcionais de consulta, como tag, author, favorited, limit e offset. Em seguida, realiza uma consulta ao banco de dados e retorna uma lista de artigos em formato JSON.

6. Vue 3 RealWorld
Repositório: https://github.com/mutoe/vue3-realworld-example-app
Linguagem: TypeScript
Framework: Vue 3 + Fetch
API consumida: https://api.realworld.show/api
Finalidade: Consumir autenticação, postagens e perfis em um cliente frontend.
Arquivo de integração: src/services/api.ts
Função responsável: HttpClient

Trecho real de código:

typescript
public baseUrl: string = "https://api.realworld.show/api";

private customFetch = (...fetchParams: Parameters<typeof fetch>) =>
  fetch(...fetchParams);


Explicação técnica:

A classe define a URL base da API RealWorld e encapsula as chamadas HTTP utilizando fetch. Essa estrutura centraliza a comunicação com o serviço externo e permite realizar operações REST no frontend.

7. MovieSwiftUI
Repositório: https://github.com/Dimillian/MovieSwiftUI
Linguagem: Swift
Framework: SwiftUI
API consumida: The Movie Database API (TMDb)
Finalidade: Listar filmes, detalhes e imagens do catálogo TMDb.
Arquivo de integração: MovieSwift/Packages/Backend/Sources/Backend/services/APIService.swift
Função responsável: GET

Trecho real de código:

swift
let baseURL = URL(string: "https://api.themoviedb.org/3")!

components.queryItems = [
    URLQueryItem(name: "api_key", value: apiKey),
    URLQueryItem(name: "language", value: Locale.preferredLanguages[0])
]


Explicação técnica:

O serviço monta a URL de acesso à API do TMDb, adiciona parâmetros como api_key e language e utiliza URLSession para realizar as requisições HTTP. As respostas são obtidas em JSON e posteriormente decodificadas para utilização na aplicação.

8. OpenWeather Flutter
Repositório: https://github.com/bizz84/open_weather_example_flutter
Linguagem: Dart
Framework: Flutter + HTTP
API consumida: OpenWeatherMap API
Finalidade: Consultar condições climáticas por cidade.
Arquivo de integração: lib/src/api/api.dart
Função responsável: OpenWeatherMapAPI.weather

Trecho real de código:

dart
Uri weather(String city) => _buildUri(
  endpoint: "weather",
  parametersBuilder: () => cityQueryParameters(city),
);


Explicação técnica:

A comunicação com a API é encapsulada em uma classe responsável por construir as URLs das requisições. O endpoint weather recebe parâmetros relacionados à cidade e utiliza a infraestrutura da OpenWeatherMap para consultar as condições climáticas.

9. Weather App Android
Repositório: https://github.com/Shashank02051997/WeatherApp-Android
Linguagem: Kotlin
Framework: Android + Retrofit
API consumida: OpenWeatherMap API
Finalidade: Mostrar dados climáticos em um aplicativo Android.
Arquivo de integração: app/src/main/java/com/shashank/weatherapp/data/network/ApiInterface.kt
Função responsável: findCityWeatherData

Trecho real de código:

kotlin
@GET("weather")
suspend fun findCityWeatherData(
    @Query("q") q: String,
    @Query("units") units: String = AppConstants.WEATHER_UNIT,
    @Query("appid") appid: String = BuildConfig.weather_api_key
): Response<WeatherDataResponse>


Explicação técnica:

A interface ApiInterface utiliza Retrofit para transformar o endpoint /weather em uma chamada HTTP tipada. Os parâmetros q, units e appid são enviados na requisição para identificar a cidade, definir a unidade de medida e autenticar o acesso à API.

10. SwiftPamphletApp
Repositório: https://github.com/ming1016/SwiftPamphletApp
Linguagem: Swift
Framework: SwiftUI + URLSession
API consumida: GitHub REST API
Finalidade: Obter e exibir dados e recursos do GitHub dentro do aplicativo.
Arquivo de integração: SwiftPamphletApp/SharePackage/SMGitHub/Sources/SMGitHub/APIVM/GItHubReq.swift
Função responsável: GitHubReq.req

Trecho real de código:

swift
var req = URLRequest(url: URL(string: "https://api.github.com/\(path)")!)

req.addValue("token \(githubat)", forHTTPHeaderField: "Authorization")

let (data, response) = try await URLSession.shared.data(for: req)


Explicação técnica:

A classe monta requisições autenticadas para a API REST do GitHub, utilizando URLRequest e URLSession. O token de autenticação é enviado no cabeçalho HTTP Authorization, permitindo acessar recursos protegidos. As respostas são recebidas e podem ser decodificadas em modelos Swift para utilização no aplicativo.

Comparação técnica
Linguagens: Os projetos utilizam TypeScript, Java, PHP, Python, Dart, Kotlin e Swift, demonstrando uma ampla variedade de tecnologias.
Frameworks: NestJS, Spring Boot, Laravel, Flask, Vue 3, Flutter, Android e SwiftUI representam diferentes abordagens para desenvolver aplicações que consomem ou disponibilizam APIs.
Bibliotecas HTTP: fetch, axios, Retrofit, http, URLSession e OkHttp são exemplos de ferramentas utilizadas para estruturar e executar requisições HTTP.
APIs consumidas: O conjunto inclui RealWorld API, OpenWeatherMap, The Movie Database (TMDb) e GitHub REST API.
Métodos HTTP: Predomina o método GET para leitura de dados. Também existem operações POST, PUT e DELETE nos projetos que implementam funcionalidades completas de APIs REST.
Finalidade: Os projetos variam entre backends REST, clientes web, aplicativos mobile e serviços de integração com dados externos.
Conclusão

A atividade demonstrou como a integração com APIs é fundamental para o desenvolvimento moderno de software. Os projetos analisados utilizam diferentes linguagens e frameworks, mas compartilham princípios semelhantes: construir URLs, enviar parâmetros, tratar autenticação quando necessário, consumir respostas JSON e transformar os dados recebidos em informações úteis para a interface ou para a lógica da aplicação.

Além disso, a análise evidenciou que o consumo de APIs não está restrito a um único tipo de arquitetura. Ele está presente em backends REST, clientes web, aplicativos mobile e serviços que disponibilizam dados públicos.

Esse conjunto de exemplos reforça a importância do conhecimento sobre o protocolo HTTP, serialização JSON, autenticação, manipulação de respostas e tratamento de erros no desenvolvimento de aplicações.

Referências
RealWorld
NestJS RealWorld
Spring Boot RealWorld
Laravel RealWorld
Flask RealWorld
Vue 3 RealWorld
MovieSwiftUI
OpenWeather Flutter
WeatherApp Android
SwiftPamphletApp