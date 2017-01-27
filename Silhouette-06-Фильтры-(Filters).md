Play обеспечивает простой фильтр API для применения глобальных фильтров для каждого запроса. Такой фильтр в основном такой же, как экшин. Он вызывает запрос и возвращает результат. Так что можно использовать экшины ( предусмотренные в Silhouette) внутри фильтра для создания глобального механизма аутентификации.

Далее, вы можете найти простой пример, который показывает, как можно реализовать фильтр, чтобы ограничить доступ к маршруту(route).

>   class SecuredFilter @Inject() (silhouette: Silhouette[DefaultEnv]) extends Filter {
>   
>     override def apply(next: RequestHeader => Future[Result])(
>       request: RequestHeader): Future[Result] = {
>   
>       val action = silhouette.UserAwareAction.async { r =>
>         request.path match {
>           case "/admin" if r.identity.isEmpty => Future.successful(Unauthorized)
>           case _ => next(request)
>         }
>       }
>   
>       action(request).run
>     }
>   }

Пожалуйста, обратитесь к [документации](https://www.playframework.com/documentation/2.5.x/ScalaHttpFilters#Using-filters) Play Framework чтобы узнать, как фильтры могут быть применены к вашему приложению.