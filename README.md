<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vasanth LMS | Premium Pro</title>
    <link href="https://cdn.jsdelivr.net/npm/remixicon@3.5.0/fonts/remixicon.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;700&display=swap');

        :root {
            --primary: #4f46e5;
            --primary-gradient: linear-gradient(135deg, #6366f1 0%, #a855f7 100%);
            --accent: #f472b6;
            --bg: #f0f2f5;
            --card: rgba(255, 255, 255, 0.9);
            --text: #1e293b;
            --success: #10b981;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Plus Jakarta Sans', sans-serif; }

        body {
            background: #818cf8; 
            background-image: linear-gradient(135deg, #818cf8 0%, #a78bfa 100%);
            background-attachment: fixed;
            color: var(--text);
            min-height: 100vh;
            overflow: hidden;
        }

        #notification {
            position: fixed; top: 20px; right: 20px; padding: 16px 24px;
            background: white; color: var(--primary); border-radius: 16px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            display: flex; align-items: center; gap: 10px; font-weight: 600;
            transform: translateX(150%); transition: 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            z-index: 1000; border-left: 5px solid var(--success);
        }
        #notification.active { transform: translateX(0); }

        
        #login-screen { height: 100vh; display: flex; justify-content: center; align-items: center; }
        
        .login-glass {
            background: white; 
            padding: 3rem; 
            border-radius: 30px; 
            width: 90%; 
            max-width: 400px; 
            text-align: center; 
            color: var(--text);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }

        .login-icon-box {
            background: var(--primary-gradient);
            width: 70px; height: 70px;
            border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
            margin: 0 auto 20px;
            color: white; font-size: 32px;
        }

        .login-glass h2 { color: #4f46e5; font-size: 24px; margin-bottom: 5px; }
        .login-glass p { color: #64748b; font-size: 14px; margin-bottom: 30px; }

        .input-wrapper { position: relative; margin-bottom: 15px; }
        .input-wrapper i {
            position: absolute; left: 15px; top: 50%;
            transform: translateY(-50%); color: #94a3b8;
        }

        .input-fld {
            width: 100%; 
            padding: 14px 14px 14px 45px; 
            border-radius: 12px;
            border: 1px solid #e2e8f0; 
            background: #fff; 
            outline: none; 
            color: var(--text);
            transition: 0.3s;
        }
        .input-fld:focus { border-color: #6366f1; }

        .btn-grad {
            width: 100%; padding: 14px; border: none; border-radius: 12px;
            background: var(--primary-gradient); color: white; font-weight: 700; 
            cursor: pointer; transition: 0.3s; margin-top: 10px; font-size: 16px;
        }

        
        #app-shell { display: none; grid-template-columns: 260px 1fr; height: 100vh; }
        .side-nav {
            background: rgba(15, 23, 42, 0.8); backdrop-filter: blur(10px);
            padding: 2rem; border-right: 1px solid rgba(255,255,255,0.1); color: white;
        }
        .nav-btn {
            list-style: none; padding: 14px 18px; margin: 8px 0; border-radius: 14px;
            cursor: pointer; display: flex; align-items: center; gap: 12px;
            color: #94a3b8; font-weight: 600; transition: 0.3s;
        }
        .nav-btn.active { background: var(--primary-gradient); color: white; }

        .content { padding: 2.5rem; overflow-y: auto; background: rgba(248, 250, 252, 0.9); }

        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 25px; margin-top: 20px; }
        
        .card {
            background: white; padding: 24px; border-radius: 24px; transition: 0.4s;
            box-shadow: 0 10px 20px rgba(0,0,0,0.05); border: 1px solid #f1f5f9;
        }
        .card:hover { transform: translateY(-10px); box-shadow: 0 20px 30px rgba(0,0,0,0.1); }

        .emoji-icon { font-size: 2rem; margin-bottom: 10px; display: block; }

        .profile-container {
            max-width: 800px; background: white; border-radius: 30px; 
            overflow: hidden; box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        .profile-header {
            background: var(--primary-gradient); height: 150px; position: relative;
        }
        .profile-img-wrapper {
            position: absolute; bottom: -50px; left: 40px;
            padding: 5px; background: white; border-radius: 50%;
        }
        .profile-img-wrapper img { width: 100px; height: 100px; border-radius: 50%; }
        .profile-body { padding: 70px 40px 40px 40px; }
        
        .info-row { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin-top: 20px; }
        
        .submitted-btn { background: var(--success) !important; pointer-events: none; }
        .hidden { display: none; }
    </style>
</head>
<body>

    <div id="notification"><i class="ri-checkbox-circle-fill"></i> <span id="notif-msg"></span></div>

    <section id="login-screen">
        <div class="login-glass">
            <div class="login-icon-box">
                <i class="ri-graduation-cap-fill"></i>
            </div>
            <h2>LMS Student Login</h2>
            <p>Login to access your LMS dashboard</p>
            <form id="login-form">
                <div class="input-wrapper">
                    <i class="ri-user-line"></i>
                    <input type="text" placeholder="1234567" class="input-fld" required>
                </div>
                <div class="input-wrapper">
                    <i class="ri-lock-password-line"></i>
                    <input type="password" placeholder="Password" class="input-fld" required>
                </div>
                <button type="submit" class="btn-grad">Sign In</button>
            </form>
        </div>
    </section>

    <main id="app-shell">
        <aside class="side-nav">
            <h2 style="font-weight: 800; color: white; margin-bottom: 30px;"><i class="ri-shield-flash-line"></i> Vasanth</h2>
            <nav>
                <li class="nav-btn active" data-tab="home"><i class="ri-dashboard-3-line"></i> Dashboard</li>
                <li class="nav-btn" data-tab="courses"><i class="ri-book-open-line"></i> My Courses</li>
                <li class="nav-btn" data-tab="assign"><i class="ri-task-line"></i> Assignments</li>
                <li class="nav-btn" data-tab="profile"><i class="ri-user-settings-line"></i> Profile</li>
            </nav>
            <div style="margin-top: auto; padding-top: 100px;">
                <li class="nav-btn" onclick="location.reload()" style="color: #fb7185;"><i class="ri-log-out-box-line"></i> Logout</li>
            </div>
        </aside>

        <section class="content">
            <div id="view-home" class="page">
                <h1>LMS University</h1>
                <h1>Welcome Back, Vasanth 👋</h1>
                <p style="color: #64748b;">System status: Optimized</p>
                <div class="grid" id="stats-area"></div>
            </div>

            <div id="view-courses" class="page hidden">
                <h1>📚 Enrolled Courses</h1>
                <div class="grid" id="course-area"></div>
            </div>

            <div id="view-assign" class="page hidden">
                <h1>📝 Pending Assignments</h1>
                <div class="grid" id="assign-area"></div>
            </div>

            <div id="view-profile" class="page hidden">
                <div class="profile-container">
                    <div class="profile-header"></div>
                    <div class="profile-img-wrapper">
                        <img src="https://ui-avatars.com/api/?name=Vasant+Kumar&background=4f46e5&color=fff" alt="Profile">
                    </div>
                    <div class="profile-body">
                        <h2>Vasanth Kumar</h2>
                        <p style="color: #64748b;">B.Tech Computer Science | Semester 6</p>
                        
                        <div class="info-row">
                            <div>
                                <label style="font-size: 12px; font-weight: 700; color: #94a3b8; text-transform: uppercase;">Email Address</label>
                                <input type="text" class="input-fld" value="vasant.kumar@university.edu" style="color: black; border: 1px solid #ddd; padding-left: 10px;" disabled>
                            </div>
                            <div>
                                <label style="font-size: 12px; font-weight: 700; color: #94a3b8; text-transform: uppercase;">Student ID</label>
                                <input type="text" class="input-fld" value="7376242AD333" style="color: black; border: 1px solid #ddd; padding-left: 10px;" disabled>
                            </div>
                        </div>
                        <button id="edit-profile" class="btn-grad" style="width: 200px;">Edit Profile Details</button>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <script>
        const pushNotif = (txt) => {
            const n = document.getElementById('notification');
            document.getElementById('notif-msg').innerText = txt;
            n.classList.add('active');
            setTimeout(() => n.classList.remove('active'), 3000);
        };

        document.getElementById('login-form').addEventListener('submit', (e) => {
            e.preventDefault();
            document.getElementById('login-screen').style.display = 'none';
            document.getElementById('app-shell').style.display = 'grid';
            document.body.style.overflow = "auto";
            pushNotif("Access Granted. Welcome Vasant!");
            renderAll();
        });

        const db = {
            stats: [
                { l: "Total Courses", v: "08", c: "#4f46e5", e: "📖" },
                { l: "Current CGPA", v: "8.9", c: "#a855f7", e: "⭐" },
                { l: "Attendance", v: "94%", c: "#10b981", e: "✅" }
            ],
            courses: [
                { n: "Data Structures", e: "💻", m: "24 Modules" },
                { n: "Web Engineering", e: "🌐", m: "18 Modules" },
                { n: "Cloud Computing", e: "☁️", m: "12 Modules" }
            ],
            assigns: [
                { id: 1, n: "UI/UX Case Study", d: "Feb 12", e: "🎨" },
                { id: 2, n: "Backend API Dev", d: "Feb 18", e: "⚙️" }
            ]
        };

        const renderAll = () => {
            const sa = document.getElementById('stats-area');
            sa.innerHTML = '';
            db.stats.forEach(s => {
                sa.innerHTML += `<div class="card">
                    <span class="emoji-icon">${s.e}</span>
                    <h2 style="color:${s.c}; font-size: 2.2rem;">${s.v}</h2>
                    <p style="font-weight:600; color:#64748b;">${s.l}</p>
                </div>`;
            });

            const ca = document.getElementById('course-area');
            ca.innerHTML = '';
            db.courses.forEach(c => {
                ca.innerHTML += `<div class="card">
                    <span style="font-size: 2rem;">${c.e}</span>
                    <h3 style="margin-top:10px;">${c.n}</h3>
                    <p style="font-size:14px; color:#94a3b8; margin-top:5px;">${c.m}</p>
                    <div class="btn-grad" style="text-align:center; padding: 8px; font-size: 13px; margin-top: 15px;">View Content</div>
                </div>`;
            });

            const aa = document.getElementById('assign-area');
            aa.innerHTML = '';
            db.assigns.forEach(a => {
                aa.innerHTML += `<div class="card">
                    <div style="display:flex; justify-content:space-between; align-items:start;">
                        <h3>${a.n}</h3>
                        <span>${a.e}</span>
                    </div>
                    <p style="color:#f43f5e; font-weight:bold; font-size:13px; margin: 10px 0;">Deadline: ${a.d}</p>
                    <button class="btn-grad" id="btn-sub-${a.id}" onclick="handleSubmit(${a.id})">Upload File</button>
                </div>`;
            });
        };

        window.handleSubmit = (id) => {
            const btn = document.getElementById(`btn-sub-${id}`);
            btn.innerHTML = '<i class="ri-checkbox-circle-line"></i> DONE';
            btn.classList.add('submitted-btn');
            pushNotif("Assignment uploaded successfully!");
        };

        document.querySelectorAll('.nav-btn[data-tab]').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                document.querySelectorAll('.page').forEach(p => p.classList.add('hidden'));
                document.getElementById(`view-${btn.dataset.tab}`).classList.remove('hidden');
            });
        });
    </script>
</body>
</html>
