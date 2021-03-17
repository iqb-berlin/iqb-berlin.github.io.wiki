
Ausgabe: Sprunganker (https://github.com/iqb-berlin/iqb-berlin.github.io/blob/master/Wiki_QuellFiles/1_TBA_Einf%C3%BChrung.md)

{% for repository in site.github.public_repositories %}{% if repository.archived == false %}
* [{{ repository.name }}]({{ repository.html_url }}) {% endif %}{% endfor %}

```diff
- roter text
+ grüner text
--- grauer text
! grüner text

```