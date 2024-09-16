```// Fonction pour ajouter un script personnalisé`
`function ajouter_mon_script_personnalise() {`
    `// Enregistrer le script (remplacez 'mon-script' et l'URL par les vôtres)`
    `wp_enqueue_script(`
        `'mon-script', // Identifiant unique pour le script`
        `get_template_directory_uri() . '/js/mon-script.js', // URL vers le script`
        `array(), // Dépendances (laisser vide si aucune)`
        `'1.0', // Version du script`
        `true // Charger dans le footer (true) ou dans le header (false)`
    `);`
`}`
`// Ajouter l'action pour charger le script`
`add_action('wp_enqueue_scripts', 'ajout````er_mon_script_personnalise');`