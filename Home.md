
antiInjeccioSql.php

Página
1
/
1
100 %
<?php
// Funció de filtrat universal
function f($d) {
    if (is_array($d)) return array_map('f', $d);
    return htmlspecialchars(strip_tags(trim($d)), ENT_QUOTES, 'UTF-8');
}

// Funció per camps numèrics
function fn($d) {
    return ctype_digit($d) ? (int)$d : 0;
}

// Funció per consultes SQL (seguretat extra)
function fs($d, $conn) {
    return $conn->real_escape_string(trim($d));
}

// Filtrar automàticament tot POST i GET
$_POST = array_map('f', $_POST);
$_GET = array_map('f', $_GET);

// Exemple d'ús segur:
$nom = $_POST['nom'] ?? '';  // Ja filtrat
$id = fn($_GET['id'] ?? 0); // Enter filtrat

// Exemple amb consulta preparada (millor opció)
$stmt = $conn->prepare("INSERT INTO taula (nom, edat) VALUES (?, ?)");
$stmt->bind_param("si", $_POST['nom'], fn($_POST['edat']));
$stmt->execute();
?>
Mostrando antiInjeccioSql.php.