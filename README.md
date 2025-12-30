# project
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Clinical System Application</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>
    <h1>Clinical System Application Support Analyst</h1>
    <nav>
      <ul>
        <li><a href="#register">User Registration</a></li>
        <li><a href="#retrieve">Retrieve Course Content</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <!-- User Registration Section -->
    <section id="register">
      <h2>User Registration</h2>
      <form id="registerForm">
        <label for="username">Username:</label>
        <input type="text" id="username" placeholder="Enter username" required><br><br>

        <label for="email">Email:</label>
        <input type="email" id="email" placeholder="Enter email" required><br><br>

        <label for="password">Password:</label>
        <input type="password" id="password" placeholder="Enter password" required><br><br>

        <button type="submit">Register</button>
      </form>

      <p id="registerMessage" class="message"></p>
    </section>

    <!-- Course Retrieval Section -->
    <section id="retrieve">
      <h2>Retrieve Course Content</h2>
      <form id="retrieveForm">
        <label for="courseID">Enter Course ID:</label>
        <input type="text" id="courseID" placeholder="e.g., CS101" required><br><br>

        <button type="submit">Retrieve</button>
      </form>

      <p id="courseMessage" class="message"></p>
      <ul id="courseContent"></ul>
    </section>
  </main>

  <footer>
    <p>© 2025 Clinical Systems Application Support Analyst Project</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
