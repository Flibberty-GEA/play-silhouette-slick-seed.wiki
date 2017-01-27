[исходник](http://olivebh.com/play-authentication-and-authorization-with-Silhouette-rate-limiting.html)
# Play аутентификация и авторизация с Silhouette + ограничение скорости

Мы предполагаем, что вы уже знакомы с [Scala](http://www.scala-lang.org/) V2.11, [Play](https://www.playframework.com/) v2.5 и имеете базовые знания [ReactiveMongo](http://reactivemongo.org/).

Этот пример демонстрирует, как реализовать аутентификацию и авторизацию с использованием библиотеки [Silhouette](https://www.silhouette.rocks/) v4 и [MongoDB](https://www.mongodb.com/) для долговременного хранения.
Мы также покажем простой подход к ограничению скорости. Код доступен на [GitHub](https://github.com/olivebh/play-silhouette-ratelimiting) репо.

# JSON Web Tokens

В этом приложении используется аутентификация, основанная на [JWT(JSON Web Tokens)](https://jwt.io/introduction/). Это дает следующие преимущества:
* stateless и самодостаточность (self-contained), так что нет необходимости хранить токены в БД
* нет необходимости в защите CSRF, поскольку браузер не добавляет автоматически заголовок к вашему запросу
* дружественность к CORS
* мобильность, гибкость
* [стандартизация](https://tools.ietf.org/html/rfc7519)

Один из существенных недостатков когда мы имеем дело с инвалидацией токена (когда пользователь выходит из системы), объяснили в [этом](http://stackoverflow.com/questions/21978658/invalidating-json-web-tokens/23089839#23089839) ответе. Мы не будем вдаваться в подробности, но если вы хотите узнать больше, смотрите [здесь](https://www.toptal.com/web/cookie-free-authentication-with-json-web-tokens-an-example-in-laravel-and-angularjs) и [здесь](https://auth0.com/blog/angularjs-authentication-with-cookies-vs-token/) и [здесь](https://auth0.com/blog/ten-things-you-should-know-about-tokens-and-cookies/).

Порядок прост:
* Когда пользователь регистрируется или входит в систему используя свои учетные данные (как правило, адрес электронной почты и пароль), он получает токен.
* Каждый последующий безопасный запрос должен иметь этот токен в заголовке HTTP (например "X-Auth-Token":. "некий_токен", настраивается в **silhouette.conf**).

Примечание: Этот токен обычно хранится на стороне клиента в локальном хранилище браузера ([пример](https://github.com/mohiva/play-silhouette-angular-seed), с AngularJS), или менее предпочтительно, в куках.

# Silhouette

Силуэт является библиотекой аутентификации для Play приложений, он поддерживает множество методов аутентификации: OAuth1, OAuth2, OpenID, CAS, Credentials, Basic Authentication, Two Factor Authentication или пользовательские схемы аутентификации. 

Начиная сверху вниз, мы попытаемся объяснить существенные части силуэта.

## Silhouette[Environment]

Это класс высшего уровня, который представляет "стек" для Silhouette. Предполагается внедрять(injected) в контроллерах, для обеспечения всех действий(actions) силуэта. В нашем классе AppController:
> @Inject() (silhouette: Silhouette[DefaultEnv] ...)

## Environment

Определяет ключевые компоненты, используемые для аутентификации пользователей, которые использует аутентификатор (JWT, Cookie, Bearer token и др.). Окружающая среда состоит из двух типов, **Identity** (представляет пользователя User) и **Authenticator** (валидатор пользователя). Вы можете иметь несколько сред в одном приложении, и, следовательно, много **Silhouette[Environment]** типовов.

**DefaultEnv** (в примере выше) - наша среда, которая соединяет **User** тип и **JWTAuthenticator** силуэта:
> 			trait DefaultEnv extends Env {
> 				type I = User
> 				type A = JWTAuthenticator
> 			}

Все эндпоинты (action или websocket в Play) могут быть обеспечены одним из экшинов (actions) Силуэта:

* **silhouette.SecuredAction** - разрешает только зарегестрированным пользователям(иначе NotAuthorized ответ, возвращаемый с глобальной ошибкой Silhouette, может быть отклонен(overriden) или использовать локальный обработчик ошибок - error handler(per-action))
* **silhouette.UnsecuredAction** - противоположность **SecuredAction**, только для не прошедших проверку подлинности пользователей
* **silhouette.UserAwareAction** - позволяет и не прошедшим и прошедшим проверку подлинности пользователям, так что вы можете решить, какой результат вернуть

Play’евские **.async**, body parsers и др., работают как и ожидалось.

## Identity

Представляет пользователя. Его ключевым компонентом является **LoginInfo**, который связывает user id и поставщика проверки подлинности (authentication provider). Силуэт нуждается в **IdentityService** для обрабатки (handle) всех операций, связанных с получением идентичностей(пользователей). Наш **UserServiceImpl** использует трэйт **UserDAO**, реализованный в **UserDAOMongo**, но мы не будем утомлять вас скучными деталями. **UserDAO** трэйт может быть использован для реализации mock (in-memory) в тестах. Идентичность может иметь множество информации для входа (login information) (3rd Party-провайдеров, таких как Facebook, Twitter и т.д.) также (см. отличный [туториал](http://www.ibm.com/developerworks/library/wa-playful-web-dev-1-trs-bluemix/) Pablo Pedemonte от IBM).

Силуэт также нуждается в **PasswordInfo** DAO для хранения паролей (в данном примере пароль хранится вместе с пользователем).

Наш **User** класс выглядит следующим образом:
>       case class User(
>                  userId: UUID,
>                  loginInfo: LoginInfo,
>                  firstName: Option[String],
>                  lastName: Option[String],
>                  fullName: Option[String],
>                  email: Option[String],
>                  passwordInfo: Option[PasswordInfo],
>                  role: Role = UserRole,
>                  rateLimit: Long = RateLimitActor.DefaultLimit) extends Identity

Другие особенности настройки зависимостей силуэта в модуле Guice (**modules.SilhouetteModule**), остаются для самостоятельного изучения читателя.

# Authorization

Реализуя трэйт Silhouette's **Authorization[I <: Identity, A <: Authenticator]** мы получаем гибкость, необходимую для авторизации определенных пользователей (в этом примере по роли):
>       object Roles {
>         sealed abstract class Role(val name: String)
>         case object AdminRole extends Role("admin")
>         case object UserRole extends Role("user")
>       }
>       
>       case class WithRole(role: Role) extends Authorization[User, DefaultEnv#A] {
>         override def isAuthorized[B](user: User, authenticator: DefaultEnv#A)(implicit request: Request[B]): Future[Boolean] =
>           Future.successful(user.role == role)
>       }

В нашем примере мы сделали класс **WithRole**, который позволяет нам указать, какую роль необходимо иметь пользователю для того, чтобы продолжать действовать, иначе он должен получить **403 Forbidden** результат. 

Пример:
>       def adminOnly = silhouette.SecuredAction(WithRole(AdminRole)) { implicit request =>
>         Ok("SUCCESS! (only ADMIN)")
>       }
>         def userOrAdmin = silhouette.SecuredAction(WithRole(UserRole) || WithRole(AdminRole)) { implicit request =>
>         Ok("SUCCESS! (USER or ADMIN)")
>       }

Результат в случае ошибки (не прошедших проверку подлинности или не авторизованных) может быть сконфигурирован путем реализации [пользовательского error hanlder'а](http://olivebh.com/not-authenticated), глобального (для всех требующих безопасности действий) или локального (для отдельного действия - per action). Экземпляры этого класса могут быть составлены с классическими логическими операциями, такими как &&, || и ! (не забудьте импортировать неявный **ExecutionContext**). Конечно, мы могли бы дать каждому пользователю список ролей, но это всего лишь детали реализации...

# Ограничение скорости (Rate limiting)

Мы хотим иметь для каждого пользователя (**per-user**) ограничение скорости (число запросов / период времени) в нашем приложении. Каждый пользователь имеет поле **rateLimit: Long**, которое по умолчанию установлено как **DefaultLimit**, предположим 100. Переменная период-времени (Time frame) хранится в переменной **WindowSize**.

## Реализация глобального актора

Ограничения пользователей хранятся в глобальном актере под названием **RateLimitActor**, который содержит изменяемые: **/ map userLimits: Map[UUID, UserLimit]**. Существенные детали реализации перечислены здесь:

* Актор связан в Guice модуле **asEagerSingleton** и загружает всех пользователей из DAO и сохраняет их в **userLimits** map(with their limits).
* Когда пользователь логиниться, он также добавляется в эту map (см. **SignUpController**).
* Когда пользователь (зарегестрированный) попадает в эндпоинт с **SecuredRateLimitingAction** (или пользовательским **Action**) он сверяется это ограничение скорости. Если пользователь должен оставлять много запросов (has more requests remaining), экшин будет продолжаться, иначе он будет возвращать статус **TooManyRequests**.
* Когда **RateLimitActor** инстанциируется он назначает функцию, которая будет выполняться один раз каждые период времени указанный в переменной **WindowSize**. Эта функция посылает простой **Refresh()** для актора. Затем актор обновляет все пользовательские ограничения на максимальный уровень.

## Реализация Redis

Один из вариантов реализации можно найти в ветке под названием [RateLimiting-Redis](https://github.com/olivebh/play-silhouette-ratelimiting/tree/RateLimiting-Redis). Она реализована с помощью [Redis](https://redis.io/). Redis это **in-memory** структура хранения данных. Она очень удобна для этих простых задач т.к. обеспечивает ожидаемую большая скорость и пропускная способность. В сравнении с реализацией актора, этот пример проще для понимания и реализации. Вместо того чтобы посылать сообщения актору, теперь у нас есть методы из **UserLimitDAO** (реализованный в **UserLimitDAORedis**). Будем надеяться, что этот DAO потокобезопасный, и мы можем использовать его со многими экшинами, поэтому здесь нет блокировки. Мы использовали драйвер [Rediscala](https://github.com/etaty/rediscala).

Redis имеет лишь несколько типов структур данных: String (также обрабатывает целые числа), hash(map), list, set, sorted-set, bitmap (растровый), hyperloglog and geospatial index (геопространственной индекса). Каждый ключ (a string) связана с одной из этих структур данных. В нашем примере мы использовали хэш для хранения в Redis информации о user-limit. Ключ имеет вид **user:limit:userUUID**. Так как мы могли бы иметь несколько ключей в Redis, мы должны отличать его по какому-то **prefix/sufix**, поэтому мы и добавили **"user:limit:"**.
При выборке всех пользователей, мы сначала получаем все эти ключи по регулярным выражениям (regex) и парсим UUID обратно (см. **UserLimitDAORedis#getAll**).

* Метод обновления (**update**) использует транзакцию при выборке лимита пользователя таким образом, чтобы они не изменялись, пока длится выборка. 
* Метод обновления (**refresh**) используется для установки всех пользовательских пределов обратно в максимальное количство минут согласно каждого **WindowSize** (см. инстанцированный класс **RateLimit**).
* Метод очистки (**cleanup**) используется для удаления всех записей user-limit, когда приложение выключено (см. **RateLimit ... lifecycle.addStopHook**).

## Примечание о заголовках ответа

Каждый **SecuredRateLimitingAction** возвращает соответствующие заголовки для каждого пользователя, как описано здесь:
* **X-Rate-Limit-Limit** - количество разрешенных запросов в текущем периоде
* **X-Rate-Limit-Remaining** - количество оставшихся запросов в текущем периоде
* **X-Rate-Limit-Reset** - количество секунд, которые остались в текущем периоде

# Заключение

Есть некоторые вещи, которые, возможно, можно было бы улучшить здесь:
* Наш **RateLimitActor** - singleton, так что это может быть узким местом. Другим способом может быть использование [Redis](https://redis.io/commands/incr#pattern-rate-limiter) или чего-то подобного в модели каждого пользователя
* Все user limits обновляются, в то же время, это можно было реализовать иначе
* Поведение **SecuredRateLimitingAction** может быть вынесено в отдельный класс, так что его можно будет использовать повторно

_Примечание:_ Существует также пакетный сценарий под названием **run-mongo-server.bat** в репо. Он должен запустить экземпляр сервера Mongo на дефолтном порте. Вы должны создать папку с именем **data** перед запуском.

Я надеюсь, что этот пост помог вам расширить свои знания про Play, Silhouette и безопасность в целом. Любые комментарии, предложения, вопросы приветствуются. Спасибо за терпеливость. ;)

источник: [Hadžiavdić Sakib, 30.08.2016 OliveBH Dev Team](http://olivebh.com/play-authentication-and-authorization-with-Silhouette-rate-limiting.html)