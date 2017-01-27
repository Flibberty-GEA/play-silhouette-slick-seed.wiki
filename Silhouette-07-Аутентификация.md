# Authenticator

Authenticator является ключевой частью приложения Cилуэт, потому что он распознает пользователя при каждом запросе после успешной аутентификации. Сам Authenticator представляет собой небольшой класс, который хранит только некоторые данные, такие как его валидность (validity) и связанную информацию для входа (linked login information) в систему идентичности.

# Authenticator Service

Каждый Authenticator имеет соответствующий Authenticator Service, который реализует функциональность аутентикатора. Эта служба отвечает за следующие действия:
* **Создание Authenticator** - создает новый Authenticator из информации входа в систему. Это действие должно быть выполнено после успешной аутентификации. Созданный Аутентификатора может затем использоваться, чтобы идентифицировать пользователя на каждом последующем запросе.
* **Получение Authenticator** - Authenticator service, который используется для проверки входящего запроса на наличие экземпляра его Authenticator. Authenticator может быть встроен в любом аспекте входящего HTTP запроса (user session, cookie, user-defined header field - определяемые пользователем поля заголовка, or request parameter). Некоторые сервисы могут валидировать извлеченный Authenticator, на основании его ID, в противовес резервному хранилищу. Силуэт автоматически пытается извлечь Authenticator при каждом запросе к конечной точке силуэт.
* **Инициализирование Authenticator**. Authenticator необходимо инициализировать, как правило, когда они создаются в процессе успешной аутентификации. Если служба использует резервное хранилище, то экземпляр Authenticator будет храниться в нем, чтобы проверить правильность аутентификатора на каждом последующем запросе к приложению.
* **Встраивание (embed) Authenticator**. После инициализации аутентификатор должен быть встроен в запрос(request) или результат(result) фреймворка Play. Это может быть сделано несколькими способами, в том числе созданием куки, хранением данных в пользовательской сессии (user session) или включением Authenticator в пользовательском заголовке (user-defined header field). Внедрение данных Authenticator в результат (result) означает, что данные будут отправлены клиенту. Также может быть полезно внедрять данные Authenticator во входящий запроса, чтобы заставить конечные точки Силуэта поверить, что запрос является новым запросом, который содержит действительный Authenticator. Обычно это делается в тестах или фильтрах Play.
* **Authenticator прикосновения**. Для аутентификаторов, которые используют скользящие "протухающие" окна (sliding window expiration), проверяется последнее время использования, чтобы обновляться при каждом запросе к конечной точке силуэта. Такие обновления не нужны для Аутентификаторов, которые не используют истечение скользящего окна (sliding window expiration).
* **Обновление Authenticator** - обновляет состояние аутентификатора при каждом запросе к конечной точке силуэта. Обновленный аутентификаторы будет встроен в результат Play перед его отправкой клиенту. Если служба использует резервное хранилище, то экземпляр Authenticator будет обновляться и в хранилище.
* **Продление(renew) Authenticator**. Аутентификаторы имеют фиксированный срок годности. С помощью этого метода можно возобновить истекающий аутентификатор, отбрасывая старую и создать новую версии. Базовая реализация метода продления, подразумевает аннулирование текущего Authenticator, прежде чем создавать новый. Если аутентификатор был обновлен, то обновленные артефакты(artifacts) будут встроены в ответ(response).
* **Отклонение, сбрасывание (discard) Authenticator**. Каждый запрос к конечной точке силуэта вызванный недопустимым (invalid) аутентификатором будет автоматически отклоняться, сбрасываться. Стбрасывание подразумевает, что все хранящиеся на стороне клиента артефакты будут удалены. Если сервис использует резервное хранилище, то Authenticator также будет удален из него.
Выход пользователя из приложения силуэт требует явно сбрасывать Authenticator.

# Список аутентификаторов

Silhouette поставляется с [набором реализаций](https://github.com/mohiva/play-silhouette/tree/master/silhouette/app/com/mohiva/play/silhouette/impl/authenticators) [аутентификаторов](https://www.silhouette.rocks/docs/config-authenticators), как хранящих (stateful) так и не хранящих (stateless) состояние, которые охватывают большинство случаев использования. Вам решать, какой аутентификатор подходит лучше всего в вашей архитектуре приложений.

* [CookieAuthenticator](https://www.silhouette.rocks/docs/authenticator#section-cookieauthenticator)
//TODO
* [SessionAuthenticator](https://www.silhouette.rocks/docs/authenticator#section-sessionauthenticator)
//TODO
* [BearerTokenAuthenticator](https://www.silhouette.rocks/docs/authenticator#section-bearertokenauthenticator)
//TODO
* [DummyAuthenticator](https://www.silhouette.rocks/docs/authenticator#section-dummyauthenticator)
//TODO
* [JWTAuthenticator](https://www.silhouette.rocks/docs/authenticator#section-jwtauthenticator)

JWTAuthenticator использует header-based подход с помощью [JWT](https://tools.ietf.org/html/draft-ietf-oauth-json-web-token-27) (JSON Web Token). Это работает с помощью JWT для транспортировки данных Authenticator внутри пользовательского заголовка (user-defined header). Это можно реализовать без сохранения состояния (stateless) с тем недостатком, что JWT не могут быть признаны недействительными.

The authenticator can use a sliding window expiration. This means that the authenticator times out after a certain time if it hasn’t been used. This can be controlled with the authenticatorIdleTimeout property of the settings class. If this feature is activated then a new token will be generated on every update. Make sure your application can handle this case.

Аутентификатор может использовать sliding window expiration. Это означает, что аутентификатор истекает спустя определенное время после создания, если она не был использован. Это можно контролировать с помощью свойства [authenticatorIdleTimeout](https://www.silhouette.rocks/docs/config-authenticators#jwtauthenticator) класса настроек. Если эта функция включена, то новый токен будет генерироваться при каждом обновлении. Убедитесь, что ваше приложение может обрабатывать этот случай.

**Плюсы**
* Идеально подходит для мобильных или одностраничных приложений
* Может не храненить состояние - stateless(но при этом не может быть признана недействительной - can’t be invalidated)
* Не уязвимы против [CSRF](https://en.wikipedia.org/wiki/Cross-site_request_forgery) атак
* Есть хорошая потдержка [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)
* Может перемещать произвольные требования (transport arbitrary claims)
* Может использоваться для запоминания пользовательских действий (remember me functionality)

**Минусы**
Требует большой пропускной способности сети на стороне клиента
Требует большой пропускной способности сети на стороне сервера (если используется резервное хранилище)
Не идеально для традиционных веб-сайтов на основе браузера
Нет дактилоскопии клиентов

[источник](https://www.silhouette.rocks/docs/authenticator#section-jwtauthenticator)

Пожалуйста, обратите внимание на [параметры конфигурации](https://www.silhouette.rocks/docs/config-authenticators#section-jwtauthenticator), чтобы знать как настроить этот аутентификатор.

Чтобы настроить службу JWTAuthenticator вы должны использовать класс JWTAuthenticatorSettings. Этот класс имеет следующий вид:
>     case class JWTAuthenticatorSettings(
>                fieldName: String = "X-Auth-Token",
>                requestParts: Option[Seq[RequestPart.Value]] = Some(Seq(RequestPart.Headers)),
>                issuerClaim: String = "play-silhouette",
>                authenticatorIdleTimeout: Option[FiniteDuration] = None,
>                authenticatorExpiry: FiniteDuration = 12 hours,
>                sharedSecret: String)

**Свойства и их описание:**
* fieldName - имя поля, в котором будет передан токен в любой части запроса
* requestParts - некоторые части запроса, из которых может быть извлечено значени или не может быть извлечен из какой-либо части запроса. По умолчанию установлено значение "только заголовки" (Headers only). Эта функция полезна, если токен должен передаваться в другой части запроса. Для WebSocket токен должен передаваться в строке запроса (query string) в качестве  примера (as example)
* issuerClaim - издатель определяет требования для выдачи JWT
* authenticatorIdleTimeout - время, которое аутентификатор может простаивать до истечения своей актуальности. Это означает, что если вы установите время на 5 минут, то пользователь будет вылогинен, если он снова посетит сайт через 5 минут и 1 секунду. Если же он посещает сайт до истечения времени аутентификации, то затем таймаут его аутентификации быдет обновлён до 5 минут
* authenticatorExpiry - срок годности аутентификатора истекает после того, как она был создан. Это означает, если тайм-аут установлен на 1 день, то аутентификатор истекает (expires) через один день
* sharedSecret - общий секрет для подписи JWT (the shared secret to sign the JWT)

Пример:
>   authenticator.fieldName = "X-Auth-Token"
> 
>   authenticator.requestParts = ["headers"]
> 
>   authenticator.issuerClaim = "play-angular-silhouette"
> 
>   authenticator.encryptSubject = true
> 
>   authenticator.authenticatorExpiry = 12 hours
> 
>   authenticator.sharedSecret = "changeme"

Конфигурация значений основанніх на перечислениях (enumeration based values). Свойство конфигурации authenticator.requestParts использует значения основанные на перечислениях. Эти значения могут быть разобраны (parsed) с помощью [Ficus](https://github.com/iheartradio/ficus), если импортировать дополнительный [EnumerationReader](https://github.com/iheartradio/ficus#enumeration-support).

[источник](https://www.silhouette.rocks/docs/config-authenticators#section-jwtauthenticator)

***

Аутентификаторы основанные на заголовке(header based authenticators) начиная с версии 4.0. имеют дополнительное свойство конфигурации, которое позволяет определить, в какой части запроса может быть передан token. Ранее token мог быть передан только в заголовке(header). Теперь можно передать token в разных частях запроса. Допустимые типы можно найти в реализации [RequestExtractor](https://github.com/mohiva/play-silhouette/blob/master/silhouette/app/com/mohiva/play/silhouette/api/util/RequestExtractor.scala#L174). Детальная информация по конфигурации аутентификатора [тут](https://www.silhouette.rocks/docs/config-authenticators).

***

Вы можете найти руководство по аутентификаторам в постах: 
* [Cookies vs Tokens. Getting auth right with Angular.JS](https://auth0.com/blog/angularjs-authentication-with-cookies-vs-token/)
* [10 Things You Should Know about Tokens](https://auth0.com/blog/ten-things-you-should-know-about-tokens-and-cookies/)