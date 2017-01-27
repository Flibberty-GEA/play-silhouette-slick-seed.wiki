Silhouette определяет пользователя через свой трэйт Identity. Этот трэйт не определяет каких-либо значений по умолчанию. Таким образом, вы можете проектировать вашего пользователю в соответствии с вашими убеждениями.

# Login information

[LoginInfo](https://github.com/mohiva/play-silhouette/blob/master/silhouette/app/com/mohiva/play/silhouette/api/LoginInfo.scala#L28) case class действует как Silhouette идентифицирующий ID, и помогает идентифицировать пользователей в рабочем процессе Silhouette. LoginInfo содержит данные о поставщике (provider), проверки подлинности личности. Эта информация в основном является общедоступной и она просто состоит из уникального ID провайдера и уникального ключа, который идентифицирует пользователя по этому провайдеру (userID, email, ...).

Если ваше приложение поддерживает концепцию "слившихся идентичностей (merged identities)", т.е. пользователи имеют возможность аутентификации через любой из нескольких поставщиков (multiple providers), то вы должны убедиться, что информация логина хранится отдельно для каждого поставщика. Позже вы увидите, как это может быть реализовано.

# Реализация личности (Implement an identity)

Для того, чтобы определить пользователя для вашего приложения, вам нужен класс, который расширяет (extends) трэйт Identity. Ваш User класс может содержать любую информацию, без ограничений.

Ниже мы определим простого пользователя который имеет: уникальным идентификатором (UserId); регистрационную информацию (login information) для поставщика, который подтверждает подлинность этого пользователя (loginInfo, типа LoginInfo); а также другую информацию, такую как имя и адрес электронной почты.

>   case class User(
>                    userID: Long,
>                    loginInfo: LoginInfo,
>                    name: String,
>                    email: Option[String]) extends Identity

Обратите внимание, что в нашем случае User case class не должен включать в себя свойство типа LoginInfo, если он вместо этого обеспечивает способ получения экземпляра LoginInfo от других свойств.

# Сервис идентификации

Silhouette relies on an implementation of IdentityService to handle all the operations related to retrieving identities. Using this delegation model means you are not forced to use a particular model object or persistence mechanism. Instead, you provide a service that translates between your models and what Silhouette understands.

Silhouette опирается на реализацию IdentityService для выполнения всех операций, связанных с получением идентичностей. Использование этой модели делегирования означает, что вы не обязаны использовать конкретную объектную модель или механизм хранения данных. Вместо этого, вы обеспечиваете сервис, которая транслирует между вашими моделями и является понятным Силуэту.

IdentityService определяет простой (raw) тип, который должен быть получен из Identity. Это имеет то преимущество, что ваша реализация сервиса всегда возвращает вашу реализацию Identity.

Вот пример реализации:

>   /**
>     * A custom user service which relies on the previous defined `User`.
>     */
> 
>   class UserService(userDAO: UserDAO) extends IdentityService[User] {
>   
>     /**
>       * Retrieves a user that matches the specified login info.
>       *
>       * @param loginInfo The login info to retrieve a user.
>       * @return The retrieved user or None if no user could be retrieved for the given login info.
>       */
>     def retrieve(loginInfo: LoginInfo): Future[Option[User]] = userDAO.findByLoginInfo(loginInfo)
>   }

# Связывание идентичности с различной регистрационной информацией 

(Link an identity to multiple login information)

Силуэт не обеспечивает встроенную функциональность, чтобы связать несколько идентификаторов для одного пользователя, но делает эту задачу легкой, предоставляя основы. Теоретически, эта задача может быть сделано путем объединения различной регистрационной информации, возвращенной каждым поставщиком, с единственным пользователем идентифицировавшимся по уникальному ID. Уникальный пользователь будет представлен вашей реализацией  Identity и регистрационной информации (login information) возвращемой каждой реализацией поставщика после успешной аутентификации. Теперь с этим базовыми знаниями можно реализовать связывание таким образом, что оно впишется в архитектуру приложения.

[источник](https://www.silhouette.rocks/docs/identity#section-link-an-identity-to-multiple-login-information)