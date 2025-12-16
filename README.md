<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Work Online</title>
    <link> http: workonline.com="stylesheet" href="style.css">
</head> 
<body>body {
    background-image: url('background.jpg');
    background-size: cover;
    background-position: center;
}

    <header>
        <nav>
            <ul>
                <li><a href="                     
                <li><a href="#">Withdraw</a></li>
                <li><a href="                   
            </ul>
        </nav>
    </header>
    <main>
        <h1>Welcome to Work Online</h1>
        <section id="dashboard">
            <h2>Dashboard</h2>
            <p>Your current balance: ₦0.00</p>
            <button id="withdraw-btn">Withdraw</button>
            <button id="profile-btn">View Profile</button>
        </section>
        <section id="withdraw" style="display: none;">
            <h2>Withdraw</h2>
            <form>
                <label for="amount">Amount:</label>
                <input type="number" id="amount" name="amount">
                <button type="submit">Withdraw</button>
            </form>
        </section>
        <section id="profile" style="display: none;">
            <h2>Profile</h2>
            <p>Name: John Doe</p>
            <p>Email: johndoe@example.com</p>
        </section>
    </main>

    <script src="script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

header {
    background-color: #333;
    color: #fff;
    padding: 1em;
    text-align: center;
}

nav ul {
    list-style: none;
    margin: 0;
    padding: 0;
}

nav li {
    display: inline-block;
    margin-right: 20px;
}

nav a {
    color: #fff;
    text-decoration: none;
}

main {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 2em;
}

section {
    background-color: #f7f7f7;
    padding: 1em;
    margin-bottom: 20px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

button {
    background-color: #333;
    color: #fff;
    border: none;
    padding: 10px 20px;
    font-size: 16px;
    cursor: pointer;
}

button:hover {
    background-color: #444;
}
