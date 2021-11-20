# Introduction
Afin de profiter d'une base solide pour notre application, nous avons décider d'intégrer le service d'authentification fourni avec Spring Security.

# Login / connexion
Spring Security laisse la possiblité de déléguer l'authentification à un `AuthentificationProvider` qui se chargera d'authentifier l'utilisateur selon nos besoins. 

Dans notre cas, notre `AuthenticationProvider` (la classe `AuthProvider`), appelle la méthode login du `LoginService`.

`LoginService` se charge d'interroger le service d'authentification récupérant ainsi le token JWT qui sera par la suite retourner (via `LoginController`) à l'utilisateur comme cookie (httpOnly).

# Registre / inscription
Pour l'inscription, nous utilisons la méthode `register` de notre `LoginService` qui, comme pour `login` demandera l'inscription au service d'authentication fourni, il enregistra ensuite une copie de l'utilisateur dans notre database locale et retournera le résultat à `LoginController`.  Nous avons décidé d'avoir une copie dans notre db afin d'avoir la flexibilité d'avoir plus d'information sur notre utilisateur (e-mail, nom, prénom etc.) 



# Authentification d'une requête
Afin de pouvoir, vérifier le JWT fourni par le client, notre application utilise un filtre Spring. Ce dernier se chargera de vérifier l'authenticité du token et le cas échant logguer l'utilisateur dans l'application.
