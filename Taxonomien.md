Eigene Taxonomien kann man einfach über das Admin Interface anlegen. Ich hab zum Beispiel die Taxonomie tag angelegt. Im Template single.php kann ich die zugehörigen Tags dann anzeigen. Die Links zeigen automatisch auf URIs, die das entsprechende Archiv anzeigen. Also alle Inhalte, die die selbe Taxonomie -> Term Relation aufweisen. Wird kein Term angegeben werden alle Inhalte angezeigt die zumindest die selbe Taxonomie haben.

`if( $categories = $this->terms( 'category' ) ) {`

`echo "<div class='sp-sidebar-item'>";`

    `echo "<div class='sp-sidebar-item-head'>Kategorien</div>";`

    `echo "<div class='sp-sidebar-item-box'>\n";`

    `foreach( $categories as $category ) { echo "<div class='sp-sidebar-item-box-head'><a href='../?category=$category[id]'>$category[name]</a></div>"; }`

    `echo "</div>\n";`

`echo "</div>";`

`}`

ACHTUNG: Wird diese Funktion im Loop genutzt um z.B zu jedem Item in der Liste die zugehörenden Kategorien anzuzeigen, müssen die Variablen nach jeder Schleife mit Hilfe von

`unset($categories)`

gelöscht werden!

`if( $the_tags = $this->terms( 'tag', $item['id'] ) ) {`
    `foreach( $the_tags as $tag ) { $tags[] = "<a href='../?category=$category[id]'>$category[name]</a>"; }`
    `echo "Tags: " . implode(', ', $tags ) . " ";`
    `unset($the_tags, $tags);`
`}`