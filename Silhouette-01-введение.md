# Введение

Силуэт - библиотека аутентификации для Play Framework приложений, которая поддерживает несколько методов аутентификации, включая OAuth1, OAuth2, OpenID, CAS, Credentials, Basic Authentication, Two Factor Authentication или пользовательские схемы аутентификации.

Силуэт следуем [The Reactive Manifesto](http://www.reactivemanifesto.org/). Это означает, что все запросы и вызовы веб-сервисов (requests and web service calls) являются асинхронными, неблокирующими операциями. Для обработки событий (event handling) Силуэт использует реализацию [Akka's Event Bus](http://doc.akka.io/docs/akka/2.2.4/scala/event-bus.html). Все интерфейсы персистентности (persistence interfaces) определены для возврата Scala Futures.

Силуэт реализует и продвигает лучшие практики, такие как описаны в [OWASP Authentication Cheat Sheet](https://www.owasp.org/index.php/Authentication_Cheat_Sheet): контроль надежности пароля (Password Strength Controls), SSL проверка подлинности клиента (SSL Client Authentication) или использование протоколов аутентификации, которые не требуют пароля.

***

источник: [www.silhouette.rocks/docs](https://www.silhouette.rocks/docs)

[API](http://api.play.silhouette.rocks/4.0.0/#package)

Если вам нужна помощь с интеграцией Silhouette в свой проект, не стесняйтесь задавать вопросы на [форуме](http://discourse.silhouette.rocks/), в [чате](https://gitter.im/mohiva/play-silhouette) или на [Stack Overflow](http://stackoverflow.com/questions/tagged/silhouette).

Здесь вы можете найти некоторые полезные учебники или сообщения в блоге, которые могут помочь с интеграцией Силуэта в ваше приложение:
* [Play framework security with Silhouette](https://blog.knoldus.com/2015/05/11/play-framework-security-with-silhouette/);
* [Playful web development, Part 1: Manage user authentication with the Play Framework and Scala](http://www.ibm.com/developerworks/library/wa-playful-web-dev-1-trs-bluemix/index.html)
* [Play authentication and authorization with Silhouette + rate limiting](http://olivebh.com/play-authentication-and-authorization-with-Silhouette-rate-limiting.html)

также

Вы можете найти руководство по аутентификаторам в постах: 
* [Cookies vs Tokens. Getting auth right with Angular.JS](https://auth0.com/blog/angularjs-authentication-with-cookies-vs-token/)
* [10 Things You Should Know about Tokens](https://auth0.com/blog/ten-things-you-should-know-about-tokens-and-cookies/)