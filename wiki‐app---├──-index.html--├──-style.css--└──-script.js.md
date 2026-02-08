<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Mini Wiki App</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>📘 Mini Wiki</h1>
        <input type="text" id="search" placeholder="Search topic...">
        <button onclick="searchWiki()">Search</button>
    </header>

    <main id="content">
        <h2>Welcome to Mini Wiki</h2>
        <p>
            This is a simple wiki app created using HTML, CSS, and JavaScript.
            Type a topic and click search to view information.
        </p>
    </main>

    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background-color: #f4f4f4;
}

header {
    background-color: #2c3e50;
    color: white;
    padding: 20px;
    text-align: center;
}

header input {
    padding: 8px;
    width: 200px;
}

header button {
    padding: 8px 12px;
    cursor: pointer;
}

main {
    padding: 20px;
    background: white;
    margin: 20px;
    border-radius: 5px;
}
function searchWiki() {
    let topic = document.getElementById("search").value;
    let content = document.getElementById("content");

    if (topic === "") {
        content.innerHTML = "<p>Please enter a topic.</p>";
        return;
    }

    content.innerHTML = `
        <h2>${topic}</h2>
        <p>
            ${topic} is a topic in this mini wiki app.
            This content can be expanded or connected to a real API later.
        </p>
    `;
}

