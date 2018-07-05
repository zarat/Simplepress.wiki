Eigene Taxonomien kann man einfach über das Admin Interface anlegen. Ich hab zum Beispiel die Taxonomie tag angelegt. Im Template single.php kann ich die zugehörigen Tags dann anzeigen. Die Links zeigen automatisch auf URIs, die das entsprechende Archiv anzeigen. Also alle Inhalte, die die selbe Taxonomie -> Term Relation aufweisen. Wird kein Term angegeben werden alle Inhalte angezeigt die zumindest die selbe Taxonomie haben.

<pre>if( $all_categories = $this-&gt;terms( &#039;category&#039; ) ) {
    foreach( $all_categories as $category ) { $categories[] = "&lt;a href=&#039;../?category=$category[id]&#039;&gt;$category[name]&lt;/a&gt;"; }
    echo "Kategorien: " . implode(&#039;, &#039;, $categories ) . " ";
    unset($all_categories, $categories);
}</pre>

ACHTUNG: Wird diese Funktion im Loop genutzt um z.B zu jedem Item in der Liste die zugehörenden Kategorien anzuzeigen, müssen die Variablen nach jeder Schleife mit Hilfe von

`unset($categories)`

gelöscht werden!

<pre>if( $the_tags = $this-&gt;terms( &#039;tag&#039;, $item[&#039;id&#039;] ) ) {
    foreach( $the_tags as $tag ) { $tags[] = "&lt;a href=&#039;../?category=$category[id]&#039;&gt;$category[name]&lt;/a&gt;"; }
    echo "Tags: " . implode(&#039;, &#039;, $tags ) . " ";
    unset($the_tags, $tags);
}</pre>