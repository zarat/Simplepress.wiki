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

Für Archive können eigene Templates erstellt werden, indem das Standard Archiv 

<pre>archive.php</pre>

kopiert und in z.B

<pre>archive<b>-search</b>.php
archive<b>-category</b>.php
archive<b>-tag</b>.php</pre>

umbenannt wird.