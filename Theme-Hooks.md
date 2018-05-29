Theme Hooks sind Einstiegspunkte im Theme an denen man eigenen Code ausführen kann. Dazu kann man in der Datei functions.php des Themes Funktionen definieren

`function before_setup_theme($theme) { 
    // Funktionen direkt ausführen
    print('');
    // Oder vorhandene Methoden aufrufen
    $theme->do_something('');  
}
$this->add_action('theme_hook_name','before_setup_theme');`

Damit wird die selbst definierte Funktion aufgerufen, sobald im Theme die Funktion theme_hook_name aufgerufen wird.