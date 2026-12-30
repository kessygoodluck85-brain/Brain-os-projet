
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="NexaHub internal management dashboard">
    <title>NexaHub | Dashboard</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

<div class="dashboard">

    <!-- SIDEBAR -->
    <aside class="sidebar">

        <div class="logo">
            <h2>NEXA<span>HUB</span></h2>
            <small>TECH COMPANY</small>
        </div>

        <p class="menu-title">MAIN MENU</p>

        <nav class="menu">
            <a href="dashboard.html" class="active">⌂ Dashboard</a>
            <a href="staff.html">♙ Staff Members</a>
            <a href="projects.html">▣ Projects</a>
            <a href="tasks.html">☑ Tasks</a>
            <a href="messages.html">✉ Messages</a>
            <a href="settings.html">⚙ Settings</a>
        </nav>

        <div class="sidebar-bottom">
            <p>NEXAWATTS</p>
            <small>Internal Management System</small>
            <a href="login.html" class="logout">↪ Logout</a>
        </div>

    </aside>


    <!-- MAIN CONTENT -->
    <main class="main-content">

        <header class="topbar">
            <div>
                <h2>Dashboard</h2>
                <p>Welcome to NexaHub Management System</p>
            </div>

            <div class="admin-profile">
                <div class="avatar">A</div>
                <div>
                    <strong>Administrator</strong>
                    <small>System Admin</small>
                </div>
            </div>
        </header>


        <section class="welcome">
            <div>
                <h1>Welcome to NexaHub</h1>
                <p>
                    Manage your team, projects and company
                    activities from one central platform.
                </p>
            </div>

            <div class="welcome-icon">✦</div>
        </section>


        <!-- STATISTICS -->
        <section class="stats">

            <div class="stat-card">
                <span>Staff Members</span>
                <h2 id="staffCount">0</h2>
                <small>Registered team members</small>
            </div>

            <div class="stat-card">
                <span>Active Projects</span>
                <h2 id="projectCount">0</h2>
                <small>Current projects</small>
            </div>

            <div class="stat-card">
                <span>Pending Tasks</span>
                <h2 id="taskCount">0</h2>
                <small>Tasks awaiting completion</small>
            </div>

            <div class="stat-card">
                <span>Messages</span>
                <h2 id="messageCount">0</h2>
                <small>Team messages</small>
            </div>

        </section>


        <!-- QUICK ACTIONS -->
        <section class="section">

            <h2>Quick Actions</h2>

            <div class="quick-actions">

                <a href="staff.html" class="action-card">
                    <span>♙</span>
                    <h3>Manage Staff</h3>
                    <p>View team members</p>
                </a>

                <a href="projects.html" class="action-card">
                    <span>▣</span>
                    <h3>Projects</h3>
                    <p>Manage company projects</p>
                </a>

                <a href="tasks.html" class="action-card">
                    <span>☑</span>
                    <h3>Tasks</h3>
                    <p>Track team activities</p>
                </a>

            </div>

        </section>


        <footer>
            &copy; 2026 Nexawatts Tech Company.
            All Rights Reserved.
        </footer>

    </main>

</div>

<script src="script.js"></script>

</body>
</html>
