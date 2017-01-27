**Environment**

Среда(environment) определяет ключевые компоненты, необходимые для конечной точки Силуэта (Silhouette endpoint). 
Она состоит из следующих компонентов:
* Тип окружения ([Environment type](https://www.silhouette.rocks/docs/environment#environment-type))
* Реализация сервиса идентификации ([Identity service implementation](https://www.silhouette.rocks/docs/identity#the-identity-service))
* Реализация сервиса аутентификации ([Authenticator service implementation](https://www.silhouette.rocks/docs/authenticator#authenticator-service))
* Реализация поставщика запроса ([Request provider implementations](https://www.silhouette.rocks/docs/providers#request-providers))
* Реализация [Event bus](https://www.silhouette.rocks/docs/events)

Сконфигурированная среда необходима для каждой конечной точки и должны быть обеспечены за счет внедрения зависимостей. Силуэт имеет хорошую поддержку внедрения зависимостей как во время компиляции так и в рантайме. Вы можете найти примеры обоих подходов [тут](https://www.silhouette.rocks/docs/examples).

Приложение может предоставлять различное окружение для различных типов окружения. Благодаря этому можно создать конечные точки, которые могут обрабатывать различные identitity -> authenticator комбинации.

**Environment type**

Тип среды определяет типы Идентичности (Identity) и Аутентификации (Authenticator) для окружающей среды. Вы можете реализовать так много типов, сколько потребуется. Преимущество в том, что приложение не привязано только к одной комбинации Identity -> Authenticator.

Для того, чтобы определить новый тип окружения, создайте новый трэйт с соответствующими Идентичностью (Identity) и Аутентификацией (Authenticator) типов:
> trait SessionEnv extends Env {
> 
>   type I = User
> 
>   type A = SessionAuthenticator
> 
> }
> 
> trait JWTEnv extends Env {
> 
>   type I = User
> 
>   type A = JWTAuthenticator
> 
> }

Теперь с этим типами вы можете создавать различное окружение:

> val sessionEnv = Environment[SessionEnv](...)
> 
> val jwtEnv = Environment[JWTEnv](...)

[источник](https://www.silhouette.rocks/docs/environment)