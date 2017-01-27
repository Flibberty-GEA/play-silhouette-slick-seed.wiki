# Используя Activator

Силуэт можно создать используя шаблон Activator для традиционных веб-страниц или для приложений с единственной страницей(single-page). Шаблон предоставляет вам полный пример приложения, который на 100% настраиваемый. Просто выберите шаблон [play-silhouette-seed](https://github.com/mohiva/play-silhouette-seed) или [play-silhouette-angular-seed](https://github.com/mohiva/play-silhouette-angular-seed) в вашем Activator.

Другие шаблоны можно найти в разделе [Examples](https://www.silhouette.rocks/docs/examples).

# Руками

Чтобы установить Silhouette 4.0 добавьте следующие зависимости в файл build.sbt:

>  libraryDependencies ++= Seq(
> 
>    "com.mohiva" %% "play-silhouette" % "4.0.0",
> 
>    "com.mohiva" %% "play-silhouette-password-bcrypt" % "4.0.0",
> 
>    "com.mohiva" %% "play-silhouette-crypto-jca" % "4.0.0",
> 
>    "com.mohiva" %% "play-silhouette-persistence" % "4.0.0",
> 
>    "com.mohiva" %% "play-silhouette-testkit" % "4.0.0" % "test"
> 
>  )

Дополнительные зависимости:

>  libraryDependencies ++= Seq(
> 
>   "com.mohiva" %% "play-silhouette-cas" % "4.0.0",
> 
>   "com.mohiva" %% "play-silhouette-persistence-reactivemongo" % "4.0.1"
> 
>  )

[источник](https://www.silhouette.rocks/docs/releases)

Password Hasher
Реализация BCryptPasswordHasher по умолчанию имеет дополнительную зависимость к библиотеке [jBCrypt](http://www.mindrot.org/projects/jBCrypt/). Чтобы ограничить зависимости для будущих алгоритмов хэширования паролей, силуэт(с версии 4.0) принял решение отделить этот пакет.

Для использования этого пакета необходимо включить дополнительную зависимость в ваш проект:

> libraryDependencies ++= Seq(
> 
>   "com.mohiva" %% "play-silhouette-password-bcrypt" % "4.0.0"
> 
> )

Persistence layer представлена в Silhouette как дополнение к ядру.

Для того, чтобы использовать шаблон, вам следует подключить дополнительную зависимость в ваш проект; обратите внимание, что вам, вероятно, нужно будет заменить эту зависимость вашего собственного кода для продакшена:

> libraryDependencies ++= Seq(
> 
>   "com.mohiva" %% "play-silhouette-persistence" % "4.0.0"
> 
> )

Исходный код слоя сохранения на основе MongoDB можно найти в следующем репозитории на [GitHub](https://github.com/mohiva/play-silhouette-persistence-reactivemongo).

[источник](https://www.silhouette.rocks/docs/migration-guide)