Relationen sollen Inhalte nach vorgegebenen Merkmalen gruppieren. Bereits eingebaute Relationen sind Inhaltstypen (type) und Kategorien (category), die standardmäßig beim Erstellen neuer Inhalte vergeben werden können. In weiterer Folge ist (statt bisher nur flach) eine Aufteilung in flache und hierarchische Taxonomien geplant. Derzeit funktionieren Taxonomien rein flach: einem Inhalt können mehrere Taxonomien vergeben werden, die wiederum jeweils mehrere Terme referenzieren können. In der Datenbank spielt sich das in 3 (nimmt man Item dazu dann 4) Tabellen ab.
Tabelle: term

In dieser Tabelle werden - wie der Name mehr oder weniger verrät - einfach nur die Terme definiert. Vielleicht bekommen sie in Zukunft weitere Attribute, im Moment nicht. Ich nehme als Beispiel

    post
    page
    Allgemeines
    Spezielles
    Wichtig

Tabelle: term_taxonomy

Hier wird die Taxonomie (Kategorie, Stichwort,...) eines Terms beschrieben. Beispiel

    type
    category
    tag

Tabelle: term_relation

Hier werden die Terme schließlich mit den Items referenziert. Also welche object_id welche term_id als relation_id hat. Klingt jetzt vielleicht etwas verworren macht das ganze aber sehr dynamisch.

    Item 1: type => page
    Item 2: type => post
    Item 3: type => post
    Item 2: category => Allgemeines
    Item 3: category => Spezielles
    Item 3: tag => Wichtig


SQL ist eine sehr mächtige Sprache. Im Prinzip kann man die gesamte Logik der so erstellten Relationen in die Datenbank auslagern. Im angeführten Query werden die Taxonomien mit den jeweilig referenzierenden Termen verbunden (mit einem Unterstrich getrennt) in ein eigenes Feld mit dem Spaltenheader "type" des Result Set geschrieben.

<pre>SELECT item.*,
GROUP_CONCAT( ( SELECT taxonomy FROM term_taxonomy WHERE id=tr.taxonomy_id ), '_', ( SELECT id FROM term WHERE id=tr.term_id ) ) AS type_int,
GROUP_CONCAT( ( SELECT taxonomy FROM term_taxonomy WHERE id=tr.taxonomy_id ), '_', ( SELECT name FROM term WHERE id=tr.term_id ) ) AS type_str
FROM item
INNER JOIN term_relation tr ON tr.object_id=item.id
GROUP BY item.id
HAVING type LIKE ('%type_%')</pre>

Mit einer HAVING Klausel kann man Aliase auf Treffer matchen da WHERE hier syntaktisch falsch wäre. Und außerdem - je mehr Arbeit die Datenbank erledigt, desto schneller und ressourcenschonender läuft das Script. PHP hat Limitierungen wie Buffer, Ausführungszeit und vieles andere, für die Datenbank ist der Query lächerlich. Ich finde ein CMS sollte wirklich nur den Content managen, deshalb nennt man es ja auch so.

# Eigene Taxonomien verwenden

Eigene Taxonomien kann man einfach über das Admin Interface anlegen. Eine vordefinierte Taxonomie ist "category". Im Template "sidebar.php" kann ich mit folgendem Code alle Kategorien anzeigen.

<pre>if( $all_categories = $this-&gt;terms( &#039;category&#039; ) ) {
    foreach( $all_categories as $category ) { $categories[] = "&lt;a href=&#039;../?category=$category[id]&#039;&gt;$category[name]&lt;/a&gt;"; }
    echo "&lt;div class='sp-content-item-body'&gt;Kategorien: " . implode(&#039;, &#039;, $categories ) . "&lt;/div&gt;";
    unset($all_categories, $categories);
}</pre>

Die Links zeigen automatisch auf URIs, die das entsprechende Archiv anzeigen. Also alle Inhalte, die die selbe Taxonomie -> Term Relation aufweisen. Wird kein Term angegeben werden alle Inhalte angezeigt die zumindest die selbe Taxonomie haben.

ACHTUNG: Wird diese Funktion im Loop genutzt um z.B <b>in einem Archiv zu jedem Item die zugehörenden Kategorien anzuzeigen</b>, müssen die Variablen nach jeder Schleife mit Hilfe von

<pre>unset($categories)</pre>

gelöscht werden!

<pre>if( $item_categories = $this-&gt;terms( &#039;category&#039;, $item[&#039;id&#039;] ) ) {
    foreach( $item_categories as $category ) { $categories[] = "&lt;a href=&#039;../?category=$category[id]&#039;&gt;$category[name]&lt;/a&gt;"; }
    echo "&lt;div class='sp-content-item-body'&gt;Kategorien: " . implode(&#039;, &#039;, $categories ) . "&lt;/div&gt;";
    unset($item_categories, $categories);
}</pre>