# php
<?php
// ==============================================
// STUDENT: WRITE YOUR PHP CODE BETWEEN THE MARKERS
// Name: Karki ABishek
// ==============================================

declare(strict_types=1);

// ---------- INITIALIZATION ----------
$inputData = [
    'name' => '',
    'email' => '',
    'tickets' => '',
    'workshop' => '',
    'status' => '',
];

$errors = [
    'name' => '',
    'email' => '',
    'tickets' => '',
    'workshop' => '',
    'status' => '',
];

$cleanData = [];

// ---------- PROCESS FORM ----------
if ($_SERVER["REQUEST_METHOD"] === "POST") {

    // NAME
    $inputData['name'] = trim($_POST['name'] ?? '');
    if ($inputData['name'] === '') {
        $errors['name'] = "Name required";
    } else {
        $cleanData['name'] = htmlspecialchars($inputData['name']);
    }

    // EMAIL
    $inputData['email'] = trim($_POST['email'] ?? '');
    if (!filter_var($inputData['email'], FILTER_VALIDATE_EMAIL)) {
        $errors['email'] = "Invalid email";
    } else {
        $cleanData['email'] = htmlspecialchars($inputData['email']);
    }

    // TICKETS
    $inputData['tickets'] = $_POST['tickets'] ?? '';
    if (!filter_var($inputData['tickets'], FILTER_VALIDATE_INT, [
        "options" => ["min_range" => 1, "max_range" => 5]
    ])) {
        $errors['tickets'] = "1-5 only";
    } else {
        $cleanData['tickets'] = (int)$inputData['tickets'];
    }

    // WORKSHOP
    $inputData['workshop'] = $_POST['workshop'] ?? '';
    if ($inputData['workshop'] === '') {
        $errors['workshop'] = "Select one";
    } else {
        $cleanData['workshop'] = htmlspecialchars($inputData['workshop']);
    }

    // STATUS
    $inputData['status'] = $_POST['status'] ?? '';
    if ($inputData['status'] === '') {
        $errors['status'] = "Select one";
    } else {
        $cleanData['status'] = htmlspecialchars($inputData['status']);
    }
}
?>
<!DOCTYPE html>
<html>
<head>
    <title>Campus Event Registration</title>
</head>
<body>

<h2>Registration Form</h2>

<?php
// SHOW FORM IF NOT SUBMITTED OR HAS ERRORS
if ($_SERVER["REQUEST_METHOD"] !== "POST" || array_filter($errors)):
?>

<form method="POST">

Name:
<input type="text" name="name" value="<?= htmlspecialchars($inputData['name']) ?>">
<span><?= $errors['name'] ?></span>
<br><br>

Email:
<input type="text" name="email" value="<?= htmlspecialchars($inputData['email']) ?>">
<span><?= $errors['email'] ?></span>
<br><br>

Tickets (1-5):
<input type="text" name="tickets" value="<?= htmlspecialchars($inputData['tickets']) ?>">
<span><?= $errors['tickets'] ?></span>
<br><br>

Workshop:
<select name="workshop">
    <option value="">Select</option>
    <option value="Web Dev" <?= $inputData['workshop']=='Web Dev'?'selected':'' ?>>Web Dev</option>
    <option value="Data Science" <?= $inputData['workshop']=='Data Science'?'selected':'' ?>>Data Science</option>
    <option value="Cybersecurity" <?= $inputData['workshop']=='Cybersecurity'?'selected':'' ?>>Cybersecurity</option>
</select>
<span><?= $errors['workshop'] ?></span>
<br><br>

Status:
<input type="radio" name="status" value="student" <?= $inputData['status']=='student'?'checked':'' ?>> Student
<input type="radio" name="status" value="alumni" <?= $inputData['status']=='alumni'?'checked':'' ?>> Alumni
<span><?= $errors['status'] ?></span>
<br><br>

<button type="submit">Submit</button>

</form>

<?php else: ?>

<h2>Success</h2>

Name: <?= $cleanData['name'] ?><br>
Email: <?= $cleanData['email'] ?><br>
Tickets: <?= $cleanData['tickets'] ?><br>
Workshop: <?= $cleanData['workshop'] ?><br>
Status: <?= $cleanData['status'] ?><br>

<?php
// ---------- TOTAL CALCULATION ----------
$price = 10;
$subtotal = $cleanData['tickets'] * $price;

// simple discount (bonus logic)
$discount = 0;
if ($cleanData['status'] == 'alumni') {
    $discount = $subtotal * 0.2;
}

$total = $subtotal - $discount;
?>

Total: $<?= $total ?>

<br><br>

<!-- ---------- BONUS TABLE ---------- -->
<h3>Cost Breakdown</h3>
<table border="1" cellpadding="8">
    <tr>
        <th>Item</th>
        <th>Amount ($)</th>
    </tr>
    <tr>
        <td>Tickets (<?= $cleanData['tickets'] ?> × $<?= $price ?>)</td>
        <td><?= $subtotal ?></td>
    </tr>
    <tr>
        <td>Discount</td>
        <td><?= $discount ?></td>
    </tr>
    <tr>
        <td><strong>Total</strong></td>
        <td><strong><?= $total ?></strong></td>
    </tr>
</table>

<?php endif; ?>

</body>
</html>
