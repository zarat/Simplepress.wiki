Für Archive können Templates erstellt werden, indem das Standard "Archiv Template"

<pre>archive.php</pre>

kopiert und in "archive-<b>taxonomy_name</b>.php" umbenannt wird. Beispiel:

<pre>archive<b>-search</b>.php
archive<b>-category</b>.php
archive<b>-tag</b>.php</pre>

Um im Template "single.php" individuelle Templates zu verwenden kann das aktuell angezeigte Item auf seine Taxonomien geprüft werden. So kann für Inhalte mit der Relation "type -> page" ein anderes Template eingebunden werden als für alle anderen (z.B "type -> post").

<pre>if( $matches = $this->relation("type_page", $item) ) {
    echo "Dieser Inhalt hat die Relation type -> page. Es ist also eine Seite!";
    include "my_page_template.php";
}</pre>