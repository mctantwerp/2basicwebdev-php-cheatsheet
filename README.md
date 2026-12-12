# PHP-Cheatsheet
Handy if you can't remember all the PHP stuff!

Spotted a mistake? Nice addition? Open a PR!

## Variables

```php
$myFirstVariable = "Test"; //string
$mySecondVariable = 1; //int
$myThirdVariable = 1.1; //float
$myFirstArray = ["Alessandro","Bram","Sam"]; //array
$myFirstArray = array("Alessandro","Bram","Sam"); //array, the old syntax
$isWrong = true; //boolean
$nothing = null; //null
```

### Associative arrays

```php
$act = [
    "name" => "Lila Storm",
    "stage" => "Tent",
];
echo $act["name"];
//=> Lila Storm

$act["time"] = "19:30"; //add a key
```

## Conditionals

### If/Else If/Else

```php
//If
if($isWrong) {
    echo "This is wrong";
}

//If/else
if(!$isWrong) {
    echo "This is not wrong";
}else{
    echo "This is wrong";
}

//If/elseif/else
$x = "M";
if($x === "Z"){
    echo "x is the last letter of the alphabet";
}elseif($x === "A"){
    echo "x is the first letter of the alphabet";
}else{
    echo "x is not the first and not the last letter of the alphabet";
}
```

### Switch

```php
//Switch
$x = 1;
switch ($x){
    case 1:
        echo "x is equal to 1";
        break;
    case 2:
        echo "x is equal to 2";
        break;
    case 3:
        echo "x is equal to 3";
        break;
    default:
        echo "x is not 1,2 or 3";
        break;
}
```

### Match

Since PHP 8. Returns a value, compares strictly (`===`) and needs no `break`. Use it instead of most switches.

```php
$stage = "Tent";
$color = match ($stage) {
    "Main stage" => "red",
    "Tent" => "blue",
    "Forest", "Meadow" => "green",
    default => "grey",
};
echo $color;
//=> blue
```

### Ternary and null coalescing

```php
$isHeadliner = true;
echo $isHeadliner ? "Headliner" : "Act";
//=> Headliner

$name = $_GET["name"] ?? "stranger"; //the value, or "stranger" when it does not exist or is null
$settings["theme"] ??= "light"; //only sets it when it does not exist or is null
```

## Loops

```php
//Foreach
$teachers = ["Alessandro","Sam"];
foreach ($teachers as $key => $teacher){
    echo "$key $teacher <br>";
}
//=> 0 Alessandro
//=> 1 Sam

//For
$teachers = ["Alessandro","Sam"];
for($i = 0;$i < count($teachers);$i++){
    echo "$i $teachers[$i] <br>";
}
//=> 0 Alessandro
//=> 1 Sam

//While
$i = 0;
$teachers = ["Alessandro","Sam"];
while($i < count($teachers)){
    echo "$i $teachers[$i] <br>";
    $i++;
}
//=> 0 Alessandro
//=> 1 Sam

//Do/while: the body always runs once, the check comes after
$i = 0;
$teachers = ["Alessandro","Sam"];
do {
    echo "$i $teachers[$i] <br>";
    $i++;
} while($i < count($teachers));
//=> 0 Alessandro
//=> 1 Sam
```

## Functions

### Normal

```php
$x = 1;
$y = 2;
echo addNumbers($x,$y);

function addNumbers(int $firstParam, int $secondParam): int {
    return $firstParam + $secondParam;
}

//=> 3
```

### Default values

```php
function greet(string $name = "stranger"): string {
    return "Hello $name";
}
echo greet();
//=> Hello stranger
```

### Recursive

```php
$x = 0;
addTen($x);

function addTen($param){
    $param = $param + 10;
    echo "$param ";
    if($param < 100){
        addTen($param); //Calls itself
    }
}
//=> 10 20 30 40 50 60 70 80 90 100
```

## Debugging

```php
var_dump(["Alessandro","Sam"]);
//=> array(2) {
//=>   [0]=>
//=>   string(10) "Alessandro"
//=>   [1]=>
//=>   string(3) "Sam"
//=> }
//In the browser this ends up on one line. Wrap it in <pre> to keep the line breaks.
```

## PHP in HTML

```php
<?php
$acts = ["De Nachtploeg", "Lila Storm"];
?>
<ul>
    <?php foreach ($acts as $act): ?>
        <li><?= htmlspecialchars($act) ?></li>
    <?php endforeach; ?>
</ul>

<?php if ($acts === []): ?>
    <p>No acts yet</p>
<?php endif; ?>
```

`<?=` is short for `<?php echo`. Escape everything you show that does not literally sit in your HTML: user input, data from the database, cookies. `htmlspecialchars` turns `<` and `>` into text, so nobody can put a script on your page (XSS). Typing it a hundred times? Make your own helper, like Laravel does:

```php
function e(string $value): string {
    return htmlspecialchars($value);
}
```

## Include and require

```php
require 'partials/header.php'; //stops with a fatal error when the file is missing
include 'partials/banner.php'; //only gives a warning
require_once 'functions.php'; //loads it only once, handy for functions
```

## HTTP Methods

### GET

```php
//url: https://alessandroaussems.be?name=Alessandro&age=23
echo $_GET["name"] . " " . $_GET["age"];
//=> Alessandro 23

$name = $_GET["name"] ?? ""; //no warning when the parameter is missing
```

### POST

```html
<form action="index.php" method="post">
    <input type="text" name="first_name" value="Alessandro">
    <input type="text" name="age" value="23">
    <button>Send</button>
</form>
```

```php
echo $_POST["first_name"] . " " . $_POST["age"];
//=> Alessandro 23
```

### Post/Redirect/Get

After a successful POST, always redirect. Otherwise a refresh sends the form again.

```php
if ($_SERVER["REQUEST_METHOD"] === "POST") {
    //validate and save ...
    header("Location: thanks.php");
    exit;
}
```

## Session

`session_start()` goes at the top of every script that uses the session, before any output.

```php
session_start();
$_SESSION["first_name"] = "Alessandro";
```

```php
session_start();
echo $_SESSION["first_name"];
//=> Alessandro

unset($_SESSION["first_name"]); //remove one value
session_destroy(); //stop the whole session
```

## Cookie

Like `session_start()`, `setcookie()` goes before any output. The cookie is only in `$_COOKIE` from the next request on.

```php
setcookie("theme", "dark", [
    "expires" => time() + 60 * 60 * 24 * 30, //30 days
    "path" => "/",
    "httponly" => true, //JavaScript cannot read it
    "secure" => true, //only over https
    "samesite" => "Lax",
]);
```

```php
$theme = $_COOKIE["theme"] ?? "light"; //the visitor can change it, so never trust it blindly
```

## Database connection (PDO)

Use `127.0.0.1`, not `localhost`: with `localhost` PHP looks for a socket and you get `[2002] No such file or directory`. Since PHP 8, PDO throws a `PDOException` when something goes wrong, so catch that one.

```php
try {
    $pdo = new PDO('mysql:host=127.0.0.1;dbname=festival;charset=utf8mb4', 'root', '', [
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC, //rows as ['name' => ...] only
    ]);
} catch (PDOException $exception) {
    exit('No database: ' . $exception->getMessage());
}
```

## Query without input

Only when nothing in the SQL comes from the user.

```php
$acts = $pdo->query('SELECT name, stage FROM acts ORDER BY starts_at')->fetchAll();

foreach ($acts as $act) {
    echo htmlspecialchars($act['name']) . ' (' . htmlspecialchars($act['stage']) . ')';
}
```

## Prepared statements

As soon as a value comes from `$_GET`, `$_POST`, a cookie or anything else the user controls: a placeholder in the SQL, the value in `execute()`. Never glue it into the string, that is SQL injection.

```php
$statement = $pdo->prepare('SELECT * FROM acts WHERE stage = :stage');
$statement->execute(['stage' => $_GET['stage'] ?? 'Main stage']);
$acts = $statement->fetchAll();
```

One row:

```php
$statement = $pdo->prepare('SELECT * FROM acts WHERE id = :id');
$statement->execute(['id' => $_GET['id'] ?? 0]);
$act = $statement->fetch(); //false when there is no such row

if ($act === false) {
    http_response_code(404);
    exit('This act does not exist');
}
```

Insert:

```php
$statement = $pdo->prepare('INSERT INTO acts (name, stage, starts_at) VALUES (:name, :stage, :starts_at)');
$statement->execute([
    'name' => $_POST['name'],
    'stage' => $_POST['stage'],
    'starts_at' => $_POST['starts_at'],
]);
$id = $pdo->lastInsertId();
```

Save what the user typed as it is, and escape it with `htmlspecialchars` when you show it. A prepared statement protects your SQL, not your HTML.
