# IMPORTANT : COMMENT UTILISER LE NOUVEAU MENU DANS VOS FUTURES PAGES :


***


**Si vous voulez que le contenu soit centré : **

_Définition d'une variable :_

`{% set centered_content = true %}`

Si vous ne souhaitez pas centrer le contenu cette ligne n'est pas nécessaire



_Affichage du menu_

`{% use 'partials/menu.html.twig' %}`



_Création d'un block pour les sous titres présents sur chacune des pages d'admin_

`{% block second_title %}
Ajouter un <span class="inner-green">nouvel aliment</span>
{% endblock %}`





_Affichage de votre form/contenu dans le block "main_content"_

`{% block main_content %}
contenu
{% endblock %}`