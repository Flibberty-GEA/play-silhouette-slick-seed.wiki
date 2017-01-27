# Authorization

Силуэт дает возможность добавить логику авторизации в ваши конечные точеки безопасности (secured endpoints). Это делается путем реализации объекта авторизации (Authorization object), который передается всем SecuredRequestHandler и SecuredAction в качестве параметра.

После проверки, если пользователь аутентифицирован экземпляр авторизации (Authorization instance) используется для верификации, должно ли быть разрешено выполнение или нет.

>     /**
>       * A trait to define Authorization objects that let you hook
>       * an authorization implementation in secured endpoints.
>       *
>       * @tparam I The type of the identity.
>       * @tparam A The type of the authenticator.
>       */
> 
>   trait Authorization[I <: Identity, A <: Authenticator] {
>   
>     /**
>       * Checks whether the user is authorized to execute an endpoint or not.
>       *
>       * @param identity The current identity instance.
>       * @param authenticator The current authenticator instance.
>       * @param request The current request.
>       * @tparam B The type of the request body.
>       * @return True if the user is authorized, false otherwise.
>       */
>     def isAuthorized[B](identity: I, authenticator: A)(
>       implicit request: Request[B]): Future[Boolean]
>   }


Ниже приведен пример реализации, который разрешает доступ только пользователям, которые вошли в систему с использованием данного провайдера (given provider). Этот пример демонстрируется в двух вариантах. Первый имеет определенный тип аутентификатора, который применим только к тем экшинам, которые определяются тем же типом аутентификатора. Второй пример использует универсальный тип аутентификатора, который применим к любому виду экшина, независимо от типа аутентификатора, определенного для этого экшина. Второй случай также может быть использован с универсальной идентичностью(generic identity), и это полезно, если авторизация зависит либо от идентичности либо от аутентификатора.

Первый вариант (with defined authenticator): 

>   case class WithProvider(provider: String) extends Authorization[User, CookieAuthenticator] {
>   
>     def isAuthorized[B](user: User, authenticator: CookieAuthenticator)(
>       implicit request: Request[B]) = {
>   
>       Future.successful(user.loginInfo.providerID == provider)
>     }
>   }

Второй вариант (with generic authenticator):

>   case class WithProvider[A <: Authenticator](provider: String) extends Authorization[User, A] {
>   
>     def isAuthorized[B](user: User, authenticator: A)(
>       implicit request: Request[B]) = {
>   
>       Future.successful(user.loginInfo.providerID == provider)
>     }
>   }

Вот как вы можете использовать это:

Первый вариант (with defined authenticator): 

>   class Application(silhouette: Silhouette[DefaultEnv]) extends Controller {
>   
>     def myAction = silhouette.SecuredAction(WithProvider("twitter")) { implicit request =>
>       // do something here
>     }
>   }  

Второй вариант (with generic authenticator):

>   class Application(silhouette: Silhouette[DefaultEnv]) extends Controller {
>   
>     def myAction = silhouette.SecuredAction(WithProvider[DefaultEnv#A]("twitter")) { implicit request =>
>       // do something here
>     }
>   }  

Ошибки для не авторизованных пользователей могут быть захвачены глобальными или локальными обработчиками ошибок (error handlers).

# Logic Operator

Вы можете использовать логические !, && и || операторы для создания логических выражений с помощью экземпляров авторизации (Authorization instances). Кроме того, необходимо иметь неявный ExecutionContext (implicit ExecutionContext) в области видимости (in scope).

! (NOT)

>   def myAction = silhouette.SecuredAction(!WithProvider("twitter")) { implicit request =>
>     // do something here
>   }

&& (AND)

>   def myAction = silhouette.SecuredAction(WithProvider("twitter") && WithProvider("facebook")) {
>     implicit request => // do something here
>   }

|| (OR)

>   def myAction = silhouette.SecuredAction(WithProvider("twitter") || WithProvider("facebook")) {
>     implicit request => // do something here
>   }

[источник](https://www.silhouette.rocks/docs/authorization)

***

В версии 4.0 параметр Messages был удален из метода isAuthorized. Вместо этого вы должны теперь использовать I18nSupport трэйт предоставленный Play, чтобы получить сообщения(Messages) из предоставленного запроса(Request).

[источник](https://www.silhouette.rocks/docs/migration-guide#section-authorization)