# Full-gov-live-news-
government-updates/
│
├── index.php         ← Front page (latest news)
├── admin.php         ← Admin panel (add/edit/delete news)
├── db/
│    └── news.db      ← SQLite database
├── css/
│    └── style.css    ← Styling
└── README.md         ← Instructions

CREATE TABLE news (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    created_at TEXT NOT NULL
);
<?php
$db = new PDO('sqlite:db/news.db');
$news = $db->query("SELECT * FROM news ORDER BY created_at DESC");
?>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Government Updates</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
    <h1>Government Updates</h1>
</header>
<div class="container">
    <h2>Latest News</h2>
    <?php foreach($news as $n): ?>
        <div class="news-item">
            <h3><?= htmlspecialchars($n['title']) ?></h3>
            <p><?= htmlspecialchars($n['content']) ?></p>
            <small><?= $n['created_at'] ?></small>
        </div>
    <?php endforeach; ?>
</div>
</body>
</html>

<?php
$db = new PDO('sqlite:db/news.db');

// Add News
if(isset($_POST['title']) && isset($_POST['content'])){
    $stmt = $db->prepare("INSERT INTO news (title, content, created_at) VALUES (?, ?, datetime('now'))");
    $stmt->execute([$_POST['title'], $_POST['content']]);
}

// Fetch all news
$news = $db->query("SELECT * FROM news ORDER BY created_at DESC");
?>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Admin Panel - Government Updates</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
    <h1>Admin Panel</h1>
</header>
<div class="container">
    <h2>Add News</h2>
    <form method="POST">
        <input type="text" name="title" placeholder="News Title" required>
        <textarea name="content" rows="4" placeholder="News Content" required></textarea>
        <button type="submit">Add News</button>
    </form>

    <h2>All News</h2>
    <?php foreach($news as $n): ?>
        <div class="news-item">
            <h3><?= htmlspecialchars($n['title']) ?></h3>
            <p><?= htmlspecialchars($n['content']) ?></p>
            <small><?= $n['created_at'] ?></small>
        </div>
        
    <?php endforeach; ?>
</div>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin:0; padding:0;
    background:#f4f4f4;
}
header {
    background:#004080;
    color:white;
    padding:15px;
    text-align:center;
}
.container {
    padding:20px;
    max-width:600px;
    margin:auto;
}
.news-item {
    background:white;
    margin-bottom:15px;
    padding:15px;
    border-radius:8px;
    box-shadow:0 0 5px rgba(0,0,0,0.1);
}
form input, form textarea {
    width:100%;
    margin-bottom:10px;
    padding:8px;
    border-radius:5px;
    border:1px solid #ccc;
}
form button {
    background:#004080;
    color:white;
    border:none;
    padding:10px 15px;
    border-radius:5px;
    cursor:pointer; 
}
form button:hover {
    background:#0066cc;
}
# Government Updates Website

## Setup
1. Upload the entire `government-updates` folder to a PHP + SQLite hosting server.
2. Ensure `db/news.db` exists and has the `news` table.
3. Open `index.php` to view the front page.
4. Open `admin.php` to add/edit news.

## Notes
- Mobile-friendly design.
- All news are stored permanently in SQLite.
- Admin panel allows adding new updates quickly.
