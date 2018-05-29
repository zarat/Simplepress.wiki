SimplePress soll Themes unterstützen. Diese sollen in ZIP Archiven heruntergeladen und mit wenigen Klicks installiert werden können.

# Theme Hooks

Theme Hooks sind Einstiegspunkte im Theme an denen man eigenen Code ausführen kann. Dazu kann man in der Datei functions.php des Themes Funktionen definieren und an vorhandene Methoden binden.

<pre>
/** Mit der Uebergabe eines Parameters (z.B $theme) kann man auf das System/Theme zugreifen. */
function my_custom_function($theme) {

    /** Funktionen direkt ausführen */
    print('');

    /** Oder in System/Theme vorhandene Methoden aufrufen */
    $theme->do_something('');  

}

/** Die selbst definierte Funktion 'my_custom_function' aufrufen, wenn im System/Theme die Funktion 'hook_name' aufgerufen wird. */
$this->add_action('hook_name','my_custom_function');</pre>