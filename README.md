<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kavya Kakkar | Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        /* CSS variables for theme */
        :root {
            --primary-color: #0e75b6;
            --glass-bg: rgba(255, 255, 255, 0.05);
            --glass-border: rgba(255, 255, 255, 0.1);
            --text-main: #ffffff;
            --text-secondary: #b3b3b3;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body, html {
            width: 100%;
            height: 100%;
            overflow-x: hidden;
            background-color: #000;
            color: var(--text-main);
        }

        #vanta-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100vh;
            z-index: -1;
        }

        .container {
            max-width: 1000px;
            margin: 40px auto;
            padding: 40px;
            background: var(--glass-bg);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid var(--glass-border);
            border-radius: 20px;
            box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);
            animation: fadeIn 1s ease-in-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 40px;
            border-bottom: 1px solid var(--glass-border);
            padding-bottom: 30px;
        }

        .header-text {
            flex: 1;
            min-width: 300px;
        }

        .header h1 {
            font-size: 3em;
            margin-bottom: 10px;
            background: linear-gradient(90deg, #fff, #a2d2ff);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
            color: transparent;
        }

        .header h3 {
            font-size: 1.2em;
            font-weight: 400;
            color: var(--text-secondary);
            margin-bottom: 20px;
        }

        .header-img {
            width: 300px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            transition: transform 0.3s ease;
        }

        .header-img:hover {
            transform: scale(1.05) rotate(2deg);
        }

        .badge {
            margin-top: 10px;
        }

        .section {
            margin-bottom: 40px;
        }

        .section h2 {
            font-size: 2em;
            margin-bottom: 20px;
            position: relative;
            display: inline-block;
        }

        .section h2::after {
            content: '';
            position: absolute;
            width: 50%;
            height: 3px;
            background: var(--primary-color);
            bottom: -5px;
            left: 0;
            border-radius: 2px;
        }

        .info-list {
            list-style: none;
            font-size: 1.1em;
            line-height: 1.8;
            color: var(--text-secondary);
        }

        .info-list li {
            margin-bottom: 15px;
            display: flex;
            align-items: flex-start;
        }

        .info-list li span {
            margin-right: 15px;
            font-size: 1.5em;
        }

        .info-list strong {
            color: #fff;
        }

        .info-list a {
            color: #a2d2ff;
            text-decoration: none;
            transition: color 0.3s ease;
        }

        .info-list a:hover {
            color: #fff;
            text-decoration: underline;
        }

        .social-icons, .tech-icons {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin-top: 20px;
        }

        .social-icons a img, .tech-icons a img {
            width: 50px;
            height: 50px;
            padding: 10px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            border: 1px solid rgba(255,255,255,0.1);
            transition: all 0.3s ease;
            filter: grayscale(20%);
        }

        .social-icons a:hover img, .tech-icons a:hover img {
            transform: translateY(-5px);
            background: rgba(255, 255, 255, 0.15);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            filter: grayscale(0%);
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .stats-img {
            width: 100%;
            border-radius: 10px;
            transition: transform 0.3s;
        }

        .stats-img:hover {
            transform: scale(1.02);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .header h1 { font-size: 2.2em; }
            .container { margin: 20px; padding: 20px; }
            .header-text { text-align: center; }
            .header { justify-content: center; }
            .section h2::after { left: 25%; }
            .section h2 { display: block; text-align: center; }
            .social-icons, .tech-icons { justify-content: center; }
            .info-list li { flex-direction: column; align-items: center; text-align: center; }
            .info-list li span { margin-right: 0; margin-bottom: 10px; }
        }
    </style>
</head>
<body>

    <!-- 3D Background Container -->
    <div id="vanta-bg"></div>

    <div class="container">
        <header class="header">
            <div class="header-text">
                <h1>Hi 👋, I'm Kavya Kakkar</h1>
                <h3>A passionate Software Developer from Bhopal Madhya Pradesh India</h3>
                <div class="badge">
                    <img src="https://komarev.com/ghpvc/?username=kavya-kakkar&label=Profile%20views&color=0e75b6&style=flat" alt="Profile Views" />
                </div>
            </div>
            <img class="header-img" src="https://miro.medium.com/v2/0*ygaHmPjQnVmEApdT.gif" alt="Coding Animation">
        </header>

        <section class="section">
            <h2>About Me</h2>
            <ul class="info-list">
                <li><span>🌱</span> <div>I’m currently learning <strong>Django, improving DSA and about Agents & Automation</strong> and looking to contribute in open source</div></li>
                <li><span>📫</span> <div>How to reach me: <strong>kavyakakkar234@gmail.com</strong></div></li>
                <li><span>📄</span> <div>Know about my experiences: <a href="https://drive.google.com/file/d/1kBp8lLsVqyeqjU1CbkOF5sRKGkuuA49w/view?usp=drive_link" target="_blank">View Resume</a></div></li>
                <li><span>⚡</span> <div>Fun fact: <strong>I am unpredictable</strong></div></li>
            </ul>
        </section>

        <section class="section">
            <h2>Connect with me</h2>
            <div class="social-icons">
                <a href="https://dev.to/kavya_kakkar_4768788e320a" target="_blank" title="Dev.to"><img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/devto.svg" alt="Dev.to" /></a>
                <a href="https://www.linkedin.com/in/kavya-kakkar-5a0b7b273/" target="_blank" title="LinkedIn"><img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="LinkedIn" /></a>
                <a href="https://www.kaggle.com/kavyakakkar" target="_blank" title="Kaggle"><img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/kaggle.svg" alt="Kaggle" /></a>
                <a href="https://www.hackerrank.com/profile/kavyakakkar234" target="_blank" title="HackerRank"><img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/hackerrank.svg" alt="HackerRank" /></a>
                <a href="https://leetcode.com/u/kavya_kakkar89/" target="_blank" title="LeetCode"><img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/leet-code.svg" alt="LeetCode" /></a>
                <a href="https://discord.gg/kavya_58475" target="_blank" title="Discord"><img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/discord.svg" alt="Discord" /></a>
            </div>
        </section>

        <section class="section">
            <h2>Languages and Tools</h2>
            <div class="tech-icons">
                <a href="https://www.w3schools.com/cpp/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/cplusplus/cplusplus-original.svg" alt="C++" title="C++"/></a>
                <a href="https://www.w3schools.com/css/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/css3/css3-original-wordmark.svg" alt="CSS3" title="CSS3"/></a>
                <a href="https://www.djangoproject.com/" target="_blank"><img src="https://cdn.worldvectorlogo.com/logos/django.svg" alt="Django" title="Django"/></a>
                <a href="https://www.docker.com/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="Docker" title="Docker"/></a>
                <a href="https://cloud.google.com" target="_blank"><img src="https://www.vectorlogo.zone/logos/google_cloud/google_cloud-icon.svg" alt="GCP" title="Google Cloud"/></a>
                <a href="https://git-scm.com/" target="_blank"><img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" title="Git"/></a>
                <a href="https://www.w3.org/html/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original-wordmark.svg" alt="HTML5" title="HTML5"/></a>
                <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="JavaScript" title="JavaScript"/></a>
                <a href="https://www.linux.org/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="Linux" title="Linux"/></a>
                <a href="https://www.mongodb.com/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="MongoDB" title="MongoDB"/></a>
                <a href="https://www.mysql.com/" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="MySQL" title="MySQL"/></a>
                <a href="https://www.postgresql.org" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" alt="PostgreSQL" title="PostgreSQL"/></a>
                <a href="https://www.python.org" target="_blank"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" title="Python"/></a>
            </div>
        </section>

        <section class="section">
            <h2>GitHub Stats</h2>
            <div class="stats-grid">
                <img class="stats-img" src="https://github-readme-stats.vercel.app/api?username=kavya-kakkar&show_icons=true&theme=radical&hide_border=true&bg_color=0D1117" alt="Kavya's GitHub Stats" />
                <img class="stats-img" src="https://github-readme-streak-stats.herokuapp.com/?user=kavya-kakkar&theme=radical&hide_border=true&background=0D1117" alt="Kavya's GitHub Streak" />
            </div>
        </section>
    </div>

    <!-- Scripts for 3D Background -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r134/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/vanta@latest/dist/vanta.net.min.js"></script>
    <script>
        // Initialize Vanta.js 3D Network background
        VANTA.NET({
            el: "#vanta-bg",
            mouseControls: true,
            touchControls: true,
            gyroControls: false,
            minHeight: 200.00,
            minWidth: 200.00,
            scale: 1.00,
            scaleMobile: 1.00,
            color: 0x0e75b6, // Matches primary color
            backgroundColor: 0x050505,
            points: 15.00,
            maxDistance: 22.00,
            spacing: 18.00
        })
    </script>
</body>
</html>
