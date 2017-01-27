# Endpoints

Конечной точкой в Play является либо [Action](https://www.playframework.com/documentation/2.5.x/ScalaActions) либо [WebSocket](https://www.playframework.com/documentation/2.5.x/ScalaWebSockets) и Silhouette поддерживает и обеспечивает оба варианта.

> class Application(silhouette: Silhouette[DefaultEnv]) extends Controller

Этот контроллер обеспечивает стек силуэта с окружающей средой определенного типа и всеми доступными обработчиками запроса (request handlers) и экшинами (actions).

Для того, чтобы связать стек силуэта с окружающей средой вы можете использовать SilhouetteProvider. Этот класс является [базовой реализацией](https://github.com/mohiva/play-silhouette/blob/master/silhouette/app/com/mohiva/play/silhouette/api/Silhouette.scala#L102) для трэйта [Silhouette](https://github.com/mohiva/play-silhouette/blob/master/silhouette/app/com/mohiva/play/silhouette/api/Silhouette.scala#L29), который может быть создан путем передачи всех необходимых зависимостей.

> val silhouette = new SilhouetteProvider[DefaultEnv](...)

В следующем примере показано, как можно создать экземпляр SilhouetteProvider с помощью фрэймворка внедрения зависимостей Guice. Пожалуйста, обратитесь к документации вашего любимого фреймворка для внедрения зависимостей, чтобы увидеть, как вы можете привязать класс к трэйту.

Пример для Guice

> bind[Silhouette[DefaultEnv]].to[SilhouetteProvider[DefaultEnv]]

# Request handlers

В Силуэте, обработчики запросов являются основой для обработки защищенных конечных точек и строительными блоками для более конкретных типов экшинов. Обработчик запроса может выполнить произвольный блок кода и должен возвращать HandlerResult. Этот HandlerResult состоит из обычного Play результата и произвольных дополнительных данных, которые могут передаваться из этих обработчиков.

Существует SecuredRequestHandler, который перехватывает запросы и проверяет, содержат ли они авторизованного пользователя. Если такой пользователь обнаружен, то выполнение продолжается, и закрытый(enclosed) код вызывается.

UnsecuredRequestHandler - противоположность SecuredRequestHandler. Он перехватывает запросы и проверяет, есть ли не прошедшие проверку подлинности пользователи. Если есть, то выполнение продолжается, и закрытый код вызывается.

Существует также UserAwareRequestHandler который можно использовать для конечных точек, которые должны знать есть ли в запросе текущий пользователь, но может быть выполнены, даже если ни одного нет. 

>   class Application(silhouette: Silhouette[DefaultEnv]) extends Controller {
>   
>     /**
>       * An example for a secured request handler.
>       */
>     def securedRequestHandler = Action.async { implicit request =>
>       silhouette.SecuredRequestHandler { securedRequest =>
>         Future.successful(HandlerResult(Ok, Some(securedRequest.identity)))
>       }.map {
>         case HandlerResult(r, Some(user)) => Ok(Json.toJson(user.loginInfo))
>         case HandlerResult(r, None) => Unauthorized
>       }
>     }
>   
>     /**
>       * An example for an unsecured request handler.
>       */
>     def unsecuredRequestHandler = Action.async { implicit request =>
>       silhouette.UnsecuredRequestHandler { _ =>
>         Future.successful(HandlerResult(Ok, Some("some data")))
>       }.map {
>         case HandlerResult(r, Some(data)) => Ok(data)
>         case HandlerResult(r, None) => Forbidden
>       }
>     }
>   
>     /**
>       * An example for a user-aware request handler.
>       */
>     def userAwareRequestHandler = Action.async { implicit request =>
>       silhouette.UserAwareRequestHandler { userAwareRequest =>
>         Future.successful(HandlerResult(Ok, userAwareRequest.identity))
>       }.map {
>         case HandlerResult(r, Some(user)) => Ok(Json.toJson(user.loginInfo))
>         case HandlerResult(r, None) => Unauthorized
>       }
>     }
>   }      

Для непроверенных(unauthenticated) пользователей можно реализовать глобальные или локальные обработчики ошибок (global or local error handlers).

# Actions

Силуэт обеспечивает замену для сконструированного в Play класса Action по имени SecuredAction, который основан на SecuredRequestHandler.

>   class Application(silhouette: Silhouette[DefaultEnv]) extends Controller {
>   
>     /**
>       * Renders the index page.
>       *
>       * @returns The result to send to the client.
>       */
>     def index = silhouette.SecuredAction { implicit request =>
>       Ok(views.html.index(request.identity))
>     }
>   }

Противоположностью SecuredAction является UnsecuredAction, который основан на UnsecuredRequestHandler.

>   class Application(silhouette: Silhouette[DefaultEnv]) extends Controller {
>   
>     /**
>       * Renders the sign-in page.
>       *
>       * @returns The result to send to the client.
>       */
>     def signIn = silhouette.UnsecuredAction { implicit request =>
>       Ok(views.html.signIn)
>     }
>   }

Существует также UserAwareAction, который основан на UserAwareRequestHandler.

>   class Application(silhouette: Silhouette[DefaultEnv]) extends Controller {
>   
>     /**
>       * Renders the index page.
>       *
>       * @returns The result to send to the client.
>       */
>     def index = silhouette.UserAwareAction { implicit request =>
>       val userName = request.identity match {
>         case Some(identity) => identity.fullName
>         case None => "Guest"
>       }
>       Ok("Hello %s".format(userName))
>     }
>   }

# WebSockets

В Силуэте также есть поддержка WebSockets с помощью SecuredRequestHandler или UserAwareRequestHandler. Пожалуйста, обратите внимание на следующие примеры, чтобы увидеть, как это может быть реализовано.

WebSockets with actors:

>   object MyWebSocketActor {
>     def props(user: User)(out: ActorRef) = Props(new MyWebSocketActor(user, out))
>   }
>   
>   class MyWebSocketActor(user: User, out: ActorRef) extends Actor {
>     def receive = {
>       case msg: String =>
>         out ! (s"Hi ${user.name}, I received your message: " + msg)
>     }
>   }
>   
>   class Application(silhouette: Silhouette[DefaultEnv]) extends Controller {
>   
>     def socket = WebSocket.tryAcceptWithActor[String, String] { request =>
>       implicit val req = Request(request, AnyContentAsEmpty)
>       silhouette.SecuredRequestHandler { securedRequest =>
>         Future.successful(HandlerResult(Ok, Some(securedRequest.identity)))
>       }.map {
>         case HandlerResult(r, Some(user)) => Right(MyWebSocketActor.props(user) _)
>         case HandlerResult(r, None) => Left(r)
>       }
>     }
>   } 

WebSockets with iteratees:

>   class Application(silhouette: Silhouette[DefaultEnv]) extends Controller {
>   
>     def socket = WebSocket.tryAccept[JsValue] { request =>
>       implicit val req = Request(request, AnyContentAsEmpty)
>       silhouette.SecuredRequestHandler { securedRequest =>
>         Future.successful(HandlerResult(Ok, Some(securedRequest.identity)))
>       }.map {
>         case HandlerResult(_, Some(_)) => Right((ws.in, ws.out))
>         case HandlerResult(r, None)    => Left(r)
>       }
>     }
>   }

# Error handlers и Handle Ajax requests 

//TODO 
//[Error handlers](https://www.silhouette.rocks/docs/endpoints#section-error-handlers)
//[Handle Ajax requests](https://www.silhouette.rocks/docs/endpoints#section-handle-ajax-requests)

***

Самым большим изменением в силуэт 4.0 является тот факт, что RequestHandlers и Actions теперь внедряют(injected) в контроллеры(controllers) вместо того, чтобы унаследоваться от трэйта Silhouette. Внедрение компонентов - предпочтительный способ для Play 2.5. Силуэт делает это очень легко, предоставляя Silhouette stack, который содержит окружение(Environment) и все доступные RequestHandlers и Actions.

Таким образом, вместо декларации контроллера в силуэте 3.0:
>   class MyController @Inject() (
>                                  val messagesApi: MessagesApi,
>                                  val env: Environment[User, CookieAuthenticator])
>     extends Silhouette[User, CookieAuthenticator] {
>   
>     def index = SecuredAction { implicit request =>
>       Ok(views.html.index(request.identity))
>     }
>   }

Новая декларация была изменена на:
>   class MyController @Inject() (silhouette: Silhouette[MyEnv]) extends Controller {
>   
>     def index = silhouette.SecuredAction { implicit request =>
>       Ok(views.html.index(request.identity))
>     }
>   }

[источник](https://www.silhouette.rocks/docs/migration-guide)