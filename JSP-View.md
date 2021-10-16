# Vues JSP
## Structure des dossiers
- `main/resources/static` contient les resources des vues: images/css/js
- `webapp/WEB-INF/jsp` contient les fichiers JSP/vues/composants graphiques
- `webapp/WEB-INF/tags` contient les tags personnalisés. Eg: `<Article></Article>` qui afficherait un article

## Créer une view

Créer un fichier dans le dossier `jsp`. La view peut ensuite être appelée depuis un controller/servlet en
retournant simplement le nom du fichier( string ). 

Pour éviter de recréer l'apparence du site à chaque page, un template du site est disponbile et peut être utiliser de la manière suivante:

```xhtml

<t:base_layout>
    <jsp:attribute name="title">
        Le titre
    </jsp:attribute>
    <jsp:body>
        <!--    le body de la page vient ici-->

        <!--      A noter qu'il n\'est pas possible d'utiliser des scriplets à l'intérieur 
                  de la balise jsp:body. Mais qu'il est possible d'utiliser c:forEach, c:if etc. -->
        
    </jsp:body>
</t:base_layout>
```
<i>Note: l'attribut `title` est obligatoire. Il permet de nommer la page (`<meta title="contenu de l'attribut titre">`)</i>

Cette vue peut ensuite être appelée au moyen de son nom depuis le controller.
A noter qu'il est possible de passer des données au moyen d'un ModelMap.

```java
@Controller
public class HomeController {
    @GetMapping("/accueil")
    public String index(ModelMap mp)
    {
        List<FakeModel> articles = new ArrayList<>();
        articles.add(new FakeModel("Tapis7", 2.30,"images/shoes-img7.png",5 ));
        mp.addAttribute("articles", articles);
        return "home";
    }
}
```
### Tags/balises personnalisés
Il est possible de créer des tags personnalisés (`.tag`), par exemple, pour une vignette affichant un article. Ceux-ci
pourront être utiliser pour créer des composants réutilisables et pour alléger le contenu des pages.

Exemple:

`article_thumbnails.tag`: vignette pour un article affichant le nom, l'image, le prix ainsi que le nombre d'étoile.
```xhtml
<%@tag description="Overall Page template" pageEncoding="UTF-8"%>
<%@ taglib uri = "http://java.sun.com/jsp/jstl/core" prefix = "c" %>

<!--Attributs qui seront fournis lors de l'appel de ce tag et qui seront utilisé pour le remplir -->
<%@attribute name="nb_stars" required="false" %>
<%@attribute name="article_name" required="true" %>
<%@attribute name="article_img_path" required="true" %>
<%@attribute name="article_price" required="true" %>
<%@attribute name="article_nb_stars" required="true" %>
<div class="best_shoes">
    <p class="best_text">${article_name}</p>
    <!--Exemple d'utilisations des attributs -->
    <div class="shoes_icon"><img src="${article_img_path}"></div>
    <div class="star_text">
        <div class="left_part">
            <ul>
                <c:forEach var = "i" begin = "1" end ="${article_nb_stars}">
                    <li><a href="#"><img src="images/star-icon.png"></a></li>
                </c:forEach>
            </ul>
        </div>
        <div class="right_part">
            <div class="shoes_price">CHF<span style="color: #ff4e5b;">${article_price}</span></div>
        </div>
    </div>
</div>
```
Ces tags peuvent être ensuite utilisés comme suit:

`home.jsp` vue contenant une listes de vignette d'article
```xhtml

<!--   <!> A NE PAS OUBLIER (on précise que l'on souhaite utiliser les tags perso)   -->
<%@taglib prefix="t" tagdir="/WEB-INF/tags" %>

<!-- ... -->
<div>
    <t:article_thumbnail>
        <jsp:attribute name="article_name">${article.name}</jsp:attribute>
        <jsp:attribute name="article_price">${article.price}</jsp:attribute>
        <jsp:attribute name="article_img_path">${article.imgPath}</jsp:attribute>
        <jsp:attribute name="article_nb_stars">${article.stars}</jsp:attribute>
    </t:article_thumbnail>
</div>     
<!-- ... -->
```

# Passé du contenu depuis les controllers
Il est possible de passer des objets/variables depuis les controller. Pour cela, il faut utiliser un ModelMap. Ce dernier est un simple mapping clé-valeur.

Exemple:
`HomeController.java`
```java
//... import

@Controller
public class HomeController {

    @Autowired
    private CarpetRepository carpetRepository; // repo de nos tapis

    @GetMapping("/accueil")
    public String index(ModelMap mp) // ModelMap a ajouté pour l'injection de dépendance
    {
        // Ajout d'une clé "articles" contenant tous les tapis  
        mp.addAttribute("articles", carpetRepository.findAll());

        // Affichage de la vue home.jsp
        return "home";
    }
}

```

`home.jsp`
```xhtml
               <!--Utilisation de "articles" dans un foreach -->
               <c:forEach varStatus="idx" items="${articles}" var="article">  
                      <t:article_thumbnail>
                            <jsp:attribute name="article_name">${article.name}</jsp:attribute>
                            <jsp:attribute name="article_price">${article.price}</jsp:attribute>
                            <jsp:attribute name="article_img_path">${article.imagePath}</jsp:attribute>
                            <jsp:attribute name="article_nb_stars">${idx.index}</jsp:attribute>
                        </t:article_thumbnail>

                </c:forEach>

```