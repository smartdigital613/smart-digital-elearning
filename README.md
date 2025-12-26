<!-- USER / STUDENT / STAFF PANEL (FINAL UPDATED) -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Digital E-Learning Platform</title>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root { --primary: #4285F4; --bg: #F0F2F5; --text: #333; --white: #ffffff; --subadmin: #00897b; }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Poppins', sans-serif; }
        body { background-color: var(--bg); color: var(--text); height: 100vh; overflow-x: hidden; }
        .screen { display: none; padding-bottom: 80px; min-height: 100vh; }
        .active-screen { display: block; animation: fadeIn 0.3s ease-in-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        .auth-container { max-width: 400px; margin: 40px auto; background: var(--white); padding: 30px; border-radius: 12px; text-align: center; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
        .logo { font-size: 18px; font-weight: bold; color: var(--primary); margin-bottom: 20px; }
        .login-tabs { display: flex; justify-content: center; margin-bottom: 20px; background: #eee; border-radius: 25px; padding: 5px; }
        .tab { flex: 1; padding: 10px; cursor: pointer; border-radius: 20px; font-size: 14px; font-weight: 600; text-align: center; transition: 0.3s; }
        .tab.active-std { background: var(--primary); color: white; box-shadow: 0 2px 5px rgba(0,0,0,0.2); }
        .tab.active-sub { background: var(--subadmin); color: white; box-shadow: 0 2px 5px rgba(0,0,0,0.2); }
        input, select { width: 100%; padding: 12px; margin: 8px 0; border: 1px solid #ddd; border-radius: 8px; background: #fafafa; }
        button { width: 100%; padding: 12px; background: var(--primary); color: white; border: none; border-radius: 8px; font-weight: 600; cursor: pointer; margin-top: 15px; }
        .link { margin-top: 15px; font-size: 13px; color: var(--primary); cursor: pointer; text-decoration: underline; }
        .header { display: flex; justify-content: space-between; align-items: center; padding: 15px 20px; background: var(--white); position: sticky; top: 0; z-index: 100; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }
        .menu-btn { font-size: 24px; cursor: pointer; }
        .sidebar { position: fixed; top: 0; left: -280px; width: 280px; height: 100%; background: var(--white); transition: 0.3s; z-index: 200; padding: 20px; box-shadow: 2px 0 10px rgba(0,0,0,0.1); }
        .sidebar.open { left: 0; }
        .menu-item { padding: 15px; border-bottom: 1px solid #f9f9f9; cursor: pointer; }
        .overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); display: none; z-index: 150; }
        .history-card { background: white; padding: 12px; border-radius: 8px; margin-bottom: 10px; box-shadow: 0 2px 4px rgba(0,0,0,0.05); font-size: 13px; border-left: 4px solid #ddd; }
        .sa-card { background: white; padding: 15px; margin-bottom: 15px; border-radius: 10px; border-left: 5px solid var(--subadmin); box-shadow: 0 2px 5px rgba(0,0,0,0.05); }
        .sa-bal { background: linear-gradient(135deg, #00897b 0%, #004d40 100%); color: white; padding: 25px; border-radius: 15px; text-align: center; margin-bottom: 20px; }
        .status-badge { float: right; padding: 2px 8px; border-radius: 4px; color: white; font-size: 10px; font-weight: bold; }
        .pay-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; margin: 15px 0; }
        .pay-option { border: 1px solid #ddd; border-radius: 12px; padding: 15px 5px; text-align: center; cursor: pointer; transition: 0.2s; background: white; display: flex; flex-direction: column; align-items: center; justify-content: center; }
        .pay-option:hover { background: #f9f9f9; transform: translateY(-2px); }
        .pay-option.selected { border: 2px solid var(--primary); background: #e8f0fe; }
        .pay-logo { width: 60px; height: 60px; object-fit: contain; margin-bottom: 8px; }
        .pay-name { font-size: 12px; font-weight: bold; color: #555; }
        .h-section h4 { margin-top: 15px; color: var(--primary); border-bottom: 1px solid #eee; padding-bottom: 5px; }
        .notice-img { width: 100%; max-height: 200px; object-fit: cover; margin-bottom: 10px; border-radius: 8px; }
    </style>
</head>
<body>

    <!-- LOGIN SCREEN -->
    <div id="loginScreen" class="screen active-screen">
        <div class="auth-container">
            <h3>Smart Digital E-Learning</h3>
            <div class="login-tabs">
                <div id="tabStd" class="tab active-std" onclick="switchLogin('student')">👨‍🎓 Student</div>
                <div id="tabSub" class="tab" onclick="switchLogin('staff')">💼 Official</div>
            </div>
            
            <!-- STUDENT FORM -->
            <div id="studentForm">
                <input type="number" id="stdPhone" placeholder="Student Phone Number">
                <input type="password" id="stdPass" placeholder="Password">
                <button onclick="handleStudentLogin()">Login as Student</button>
                <div class="link" onclick="showScreen('registerScreen')">Create New Student Account</div>
            </div>

            <!-- STAFF FORM (Updated: Removed Sub-Admin) -->
            <div id="subAdminForm" style="display:none;">
                <label>Select Your Rank:</label>
                <select id="staffRole">
                    <option value="staff_trainers">Trainer</option>
                    <option value="staff_leaders">Team Leader</option>
                    <option value="staff_seniors">Senior Team Leader</option>
                    <option value="staff_teachers">Teacher</option>
                </select>
                <input type="number" id="saPhone" placeholder="Phone Number">
                <input type="password" id="saPass" placeholder="Password">
                <button onclick="handleStaffLogin()" style="background:var(--subadmin);">Login</button>
            </div>
            
            <div style="margin-top:20px;"><button onclick="window.open('https://wa.me/8801992539017')" style="background:#25D366;">WhatsApp Help</button></div>
        </div>
    </div>

    <!-- REGISTER SCREEN -->
    <div id="registerScreen" class="screen">
        <div class="auth-container">
            <div class="logo">📝 Student Registration</div>
            <input type="text" id="regName" placeholder="Full Name">
            <input type="email" id="regEmail" placeholder="Gmail">
            <input type="number" id="regPhone" placeholder="WhatsApp Number">
            <input type="password" id="regPass" placeholder="Password">
            <input type="text" id="regRef" placeholder="Referral Code (Optional)">
            <button onclick="handleRegister()">Register Now</button>
            <div class="link" onclick="showScreen('loginScreen')">Back to Login</div>
        </div>
    </div>

    <!-- VERIFICATION SCREEN -->
    <div id="verifyScreen" class="screen">
        <div class="header"><div class="logo" style="margin:0 auto; color: orange;">⚠️ Verification</div></div>
        <div class="auth-container">
            <h3>Pay <span id="verFee" style="color:red;">৳50</span></h3>
            <div style="background:#eee; padding:10px; border-radius:5px; margin:10px 0; font-weight:bold;">01402014519</div>
            <label>Select Payment Method:</label>
            <div class="pay-grid">
                <div class="pay-option" onclick="selectVerifyMethod('Bkash', this)"><img src="https://i.ibb.co/M7yj5y1/bkash.png" class="pay-logo logo-bkash"><span class="pay-name">Bkash</span></div>
                <div class="pay-option" onclick="selectVerifyMethod('Nagad', this)"><img src="https://i.ibb.co/2N5qg93/nagad.png" class="pay-logo logo-nagad"><span class="pay-name">Nagad</span></div>
                <div class="pay-option" onclick="selectVerifyMethod('Rocket', this)"><img src="https://i.ibb.co/Wc6152x/rocket.png" class="pay-logo logo-rocket"><span class="pay-name">Rocket</span></div>
            </div>
            <input type="hidden" id="verifyMethod">
            <input type="text" id="verifyTrx" placeholder="Enter TrxID here...">
            <button onclick="submitVerification()">Submit Verification</button>
            <div style="margin-top: 10px; text-align:center;"><span onclick="logout()" style="color:red; cursor:pointer;">Logout</span></div>
        </div>
    </div>

    <!-- STUDENT DASHBOARD -->
    <div id="dashboardScreen" class="screen">
        <div class="header">
            <div class="menu-btn" onclick="toggleMenu()">☰</div>
            <div class="logo" style="font-size: 14px;">Smart E-Learning</div>
            <div onclick="showProfile()">👤</div>
        </div>
        <img id="dashNoticeImg" class="notice-img" src="" style="display:none; padding:10px;">
        <div style="background: #fff3cd; padding: 10px;"><marquee id="noticeText">Loading...</marquee></div>
        <div style="padding:15px;">
            <button onclick="showScreen('gmailScreen')" style="background:#db4437; margin-bottom:10px;">📧 Sell Gmail (Income)</button>
            <button onclick="joinLive()" style="background:red;">🔴 Join Live Class</button>
        </div>
        <div style="padding:0 20px;"><h3 style="color:#444;">Courses</h3><div id="classList">Loading...</div></div>
        <div style="position:fixed; bottom:20px; right:20px; background:#25D366; width:50px; height:50px; border-radius:50%; display:flex; align-items:center; justify-content:center; color:white; font-size:24px; cursor:pointer; z-index:999;" onclick="window.open('https://wa.me/8801992539017')">📞</div>
    </div>

    <!-- SIDEBAR -->
    <div class="overlay" id="overlay" onclick="toggleMenu()"></div>
    <div class="sidebar" id="sidebar">
        <div style="text-align:right; font-size:20px; cursor:pointer;" onclick="toggleMenu()">✖</div>
        <h3>Menu</h3><hr>
        <div id="menuItems"></div>
        <div class="menu-item" onclick="logout()" style="color:red;">🚪 Logout</div>
    </div>

    <!-- ALL HISTORY SCREEN -->
    <div id="allHistoryScreen" class="screen">
        <div class="header"><button class="menu-btn" onclick="showScreen('dashboardScreen')">⬅</button> All History</div>
        <div style="padding:15px;">
            <div class="h-section"><h4>💰 Withdrawals</h4><div id="hWithdraw">No history found.</div></div>
            <div class="h-section"><h4>📧 Gmail Tasks</h4><div id="hGmail">No history found.</div></div>
            <div class="h-section"><h4>📝 Job Proofs</h4><div id="hTask">No history found.</div></div>
        </div>
    </div>

    <!-- GMAIL SCREEN -->
    <div id="gmailScreen" class="screen">
        <div class="header"><button class="menu-btn" onclick="showScreen('dashboardScreen')">⬅</button> Sell Gmail</div>
        <div class="auth-container">
            <h3>📧 Submit Gmail</h3>
            <input type="email" id="jobGmail" placeholder="New Gmail Address">
            <input type="text" id="jobGPass" placeholder="Password">
            <button onclick="submitGmailJob()">Submit Account</button>
        </div>
    </div>

    <!-- PROFILE SCREEN -->
    <div id="profileScreen" class="screen">
        <div class="header"><button class="menu-btn" onclick="showScreen('dashboardScreen')">⬅</button> Profile</div>
        <div class="auth-container">
            <h2 id="pName">Name</h2>
            <p id="pID" style="color:blue; font-weight:bold;">ID: ...</p>
            <p id="pPhone">Phone</p>
            <button onclick="copyRef()">🔗 Copy Referral Link</button>
        </div>
    </div>

    <!-- WITHDRAW SCREEN (Student) -->
    <div id="withdrawScreen" class="screen">
        <div class="header"><button class="menu-btn" onclick="showScreen('dashboardScreen')">⬅</button> Wallet</div>
        <div class="auth-container" style="background:#4285F4; color:white;"><h1>৳ <span id="bal">0</span></h1></div>
        <div style="padding:20px;">
            <label style="font-weight:bold;">Select Withdraw Method:</label>
            <div class="pay-grid">
                <div class="pay-option" onclick="selectWithdrawMethod('Bkash', this)"><img src="https://i.ibb.co/M7yj5y1/bkash.png" class="pay-logo logo-bkash"><span class="pay-name">Bkash</span></div>
                <div class="pay-option" onclick="selectWithdrawMethod('Nagad', this)"><img src="https://i.ibb.co/2N5qg93/nagad.png" class="pay-logo logo-nagad"><span class="pay-name">Nagad</span></div>
                <div class="pay-option" onclick="selectWithdrawMethod('Rocket', this)"><img src="https://i.ibb.co/Wc6152x/rocket.png" class="pay-logo logo-rocket"><span class="pay-name">Rocket</span></div>
            </div>
            <input type="hidden" id="wMethod">
            <input id="wAmount" type="number" placeholder="Amount">
            <input id="wNumber" type="number" placeholder="Wallet Number">
            <button onclick="handleWithdraw()">Withdraw</button>
        </div>
    </div>

    <!-- TASK SCREEN -->
    <div id="taskScreen" class="screen">
        <div class="header"><button class="menu-btn" onclick="showScreen('dashboardScreen')">⬅</button> Jobs</div>
        <div style="padding:20px;">
            <h3>Available Jobs</h3><div id="jobList">Loading...</div><hr>
            <h3>Submit Proof</h3><input id="taskProof" placeholder="Proof Link / Screenshot Link"><button onclick="submitTask()">Submit Proof</button>
        </div>
    </div>

    <!-- STAFF DASHBOARD (Unified for all roles) -->
    <div id="staffDash" class="screen">
        <div class="header">
            <div class="menu-btn" onclick="toggleMenu()">☰</div>
            <div class="logo" style="font-size: 14px; color:#00897b;">Official Panel</div>
            <div onclick="logout()">🚪</div>
        </div>
        <div style="padding:20px;">
            <div class="sa-bal"><small>Income Balance</small><h1 id="saBal">৳ 0</h1></div>
            <div id="roleBadge" style="text-align:center; padding:5px; background:#e0f2f1; border-radius:5px; margin-bottom:15px; color:#00897b; font-weight:bold;">...</div>
            
            <h4>👥 Assigned Students</h4>
            <input id="saSearch" placeholder="Search ID/Phone..." onkeyup="filterMyStudents()">
            <div id="myStudentList">Loading...</div>
        </div>
    </div>

    <!-- STAFF PROFILE -->
    <div id="staffProfile" class="screen">
        <div class="header"><button class="menu-btn" onclick="showScreen('staffDash')">⬅</button><div>My Profile</div></div>
        <div class="auth-container">
            <div style="font-size:50px;">👔</div>
            <h2 id="saPName">Name</h2>
            <p id="saPPhone" style="color:gray;">Phone</p>
        </div>
    </div>

    <!-- STAFF WALLET -->
    <div id="staffWallet" class="screen">
        <div class="header"><button class="menu-btn" onclick="showScreen('staffDash')">⬅</button><div>Withdraw Income</div></div>
        <div class="auth-container">
            <div class="sa-bal" style="margin-bottom:10px;"><h1 id="saWBal">৳ 0</h1></div>
            <label style="font-weight:bold;">Select Withdraw Method:</label>
            <div class="pay-grid">
                <div class="pay-option" onclick="selectSaWithdrawMethod('Bkash', this)"><img src="https://i.ibb.co/M7yj5y1/bkash.png" class="pay-logo logo-bkash"><span class="pay-name">Bkash</span></div>
                <div class="pay-option" onclick="selectSaWithdrawMethod('Nagad', this)"><img src="https://i.ibb.co/2N5qg93/nagad.png" class="pay-logo logo-nagad"><span class="pay-name">Nagad</span></div>
                <div class="pay-option" onclick="selectSaWithdrawMethod('Rocket', this)"><img src="https://i.ibb.co/Wc6152x/rocket.png" class="pay-logo logo-rocket"><span class="pay-name">Rocket</span></div>
            </div>
            <input type="hidden" id="saWMethod">
            <input id="saWAmount" type="number" placeholder="Amount (Min 50)">
            <input id="saWNumber" type="number" placeholder="Wallet Number">
            <button onclick="staffWithdrawRequest()" style="background:#00897b;">Withdraw Request</button>
        </div>
    </div>

    <!-- STAFF HISTORY -->
    <div id="staffHistory" class="screen">
        <div class="header"><button class="menu-btn" onclick="showScreen('staffDash')">⬅</button><div>My History</div></div>
        <div style="padding:15px;">
            <h4>Withdrawal History</h4>
            <div id="saWHistory">Loading...</div>
        </div>
    </div>

    <script>
        const firebaseConfig = { apiKey: "AIzaSyBNquB4k0OCS0eFWJKuo6GlW4fAcfWhHaI", authDomain: "smart-learning-platform-e3f0b.firebaseapp.com", projectId: "smart-learning-platform-e3f0b", databaseURL: "https://smart-learning-platform-e3f0b-default-rtdb.firebaseio.com" };
        firebase.initializeApp(firebaseConfig);
        const db = firebase.database();
        
        let currentUser = null;
        let currentRoleTable = "";
        let currentRoleName = "";
        let myAssignedIDs = [];
        let allMyStudents = [];
        const urlParams = new URLSearchParams(window.location.search);
        if(urlParams.get('ref')) { document.getElementById('regRef').value = urlParams.get('ref'); showScreen('registerScreen'); }

        function selectPay(method, el, inputId) {
            document.querySelectorAll('.pay-option').forEach(e => e.classList.remove('selected'));
            el.classList.add('selected'); document.getElementById(inputId).value = method;
        }
        window.selectVerifyMethod = function(m, el) { selectPay(m, el, 'verifyMethod'); }
        window.selectWithdrawMethod = function(m, el) { selectPay(m, el, 'wMethod'); }
        window.selectSaWithdrawMethod = function(m, el) { selectPay(m, el, 'saWMethod'); }

        window.switchLogin = function(type) {
            if(type === 'student') {
                document.getElementById('studentForm').style.display = 'block'; document.getElementById('subAdminForm').style.display = 'none'; document.getElementById('tabStd').classList.add('active-std'); document.getElementById('tabSub').classList.remove('active-sub');
            } else {
                document.getElementById('studentForm').style.display = 'none'; document.getElementById('subAdminForm').style.display = 'block'; document.getElementById('tabStd').classList.remove('active-std'); document.getElementById('tabSub').classList.add('active-sub');
            }
        }

        window.handleStudentLogin = function() {
            const phone = document.getElementById('stdPhone').value;
            const pass = document.getElementById('stdPass').value;
            db.ref('users').orderByChild('phone').equalTo(phone).once('value', snap => {
                let found = false;
                if(snap.exists()) {
                    snap.forEach(c => {
                        if(c.val().password == pass) {
                            found = true;
                            if(c.val().isBlocked) return alert("Account Blocked!");
                            currentUser = {...c.val(), key: c.key};
                            initStudent();
                        }
                    });
                }
                if(!found) alert("Invalid Student Credentials");
            });
        }

        window.handleStaffLogin = function() {
            const roleTable = document.getElementById('staffRole').value;
            const phone = document.getElementById('saPhone').value;
            const pass = document.getElementById('saPass').value;
            
            db.ref(roleTable).orderByChild('phone').equalTo(phone).once('value', snap => {
                let found = false;
                if(snap.exists()) {
                    snap.forEach(c => {
                        if(c.val().password == pass) {
                            found = true;
                            if(c.val().isBlocked) return alert("Account Blocked!");
                            currentUser = {...c.val(), key: c.key};
                            currentRoleTable = roleTable;
                            currentRoleName = document.getElementById('staffRole').options[document.getElementById('staffRole').selectedIndex].text;
                            initStaff();
                        }
                    });
                }
                if(!found) alert("Invalid Credentials or Wrong Role Selected");
            });
        }

        function initStudent() {
            setupMenu('student');
            db.ref('settings').once('value', settingSnap => {
                const settings = settingSnap.val();
                const isVerifyOn = (settings && settings.verificationActive === false) ? false : true;
                if (currentUser.isVerified) showScreen('dashboardScreen');
                else {
                    if (isVerifyOn === false) {
                        db.ref('users/' + currentUser.key).update({ isVerified: true });
                        currentUser.isVerified = true; alert("Verification is OFF. Auto Verified! 🎉"); showScreen('dashboardScreen');
                    } else showScreen('verifyScreen');
                }
            });

            db.ref('users/'+currentUser.key).on('value', s => { if(!s.exists()) return; currentUser = {...s.val(), key: currentUser.key}; document.getElementById('bal').innerText = currentUser.balance; document.getElementById('pName').innerText = currentUser.name; document.getElementById('pID').innerText = "ID: " + currentUser.id; document.getElementById('pPhone').innerText = currentUser.phone; });
            db.ref('gmail_tasks').orderByChild('studentId').equalTo(currentUser.id).on('value', s => { const d = document.getElementById('hGmail'); d.innerHTML=""; let arr = []; s.forEach(c => arr.push(c.val())); if(arr.length === 0) d.innerHTML = "No Gmail history."; arr.reverse().forEach(g => { let color = g.status=='Approved'?'green':(g.status=='Rejected'?'red':'orange'); d.innerHTML += `<div class="history-card" style="border-left-color:${color}"><b>${g.gmail}</b><br><span class="status-badge" style="background:${color}">${g.status}</span></div>`; }); });
            db.ref('withdrawals').orderByChild('studentId').equalTo(currentUser.id).on('value', s => { const d = document.getElementById('hWithdraw'); d.innerHTML=""; let arr=[]; s.forEach(c=>arr.push(c.val())); if(arr.length === 0) d.innerHTML = "No Withdrawal history."; arr.reverse().forEach(w => { let color = w.status=='Approved'?'green':(w.status=='Rejected'?'red':'orange'); d.innerHTML += `<div class="history-card" style="border-left-color:${color}">৳${w.amount} (${w.method||'Bkash'}) - <span class="status-badge" style="background:${color}">${w.status}</span></div>`; }); });
            db.ref('tasks').orderByChild('studentId').equalTo(currentUser.id).on('value', s => { const d = document.getElementById('hTask'); d.innerHTML=""; let arr=[]; s.forEach(c=>arr.push(c.val())); if(arr.length === 0) d.innerHTML = "No Job history."; arr.reverse().forEach(t => { let color = t.status=='Approved'?'green':(t.status=='Rejected'?'red':'orange'); d.innerHTML += `<div class="history-card" style="border-left-color:${color}">Job Proof - <span class="status-badge" style="background:${color}">${t.status}</span></div>`; }); });
            db.ref('admin_classes').on('value', snap => { const list = document.getElementById('classList'); list.innerHTML = ""; if(snap.exists()) snap.forEach(c => { const val = c.val(); list.innerHTML += `<div class="history-card"><div style="display:flex; gap:10px;"><img src="${val.img}" style="width:60px; height:60px; object-fit:cover; border-radius:5px;"><div><b>${val.title}</b><br><small>${val.desc}</small></div></div></div>`; }); else list.innerHTML = "<p>No classes available.</p>"; });
            db.ref('admin_jobs').on('value', snap => { document.getElementById('jobList').innerHTML = ""; snap.forEach(c => document.getElementById('jobList').innerHTML += `<div class="history-card" style="border-left-color:blue;"><b>${c.val().title}</b> (৳${c.val().reward})<br><a href="${c.val().link}" target="_blank">Start Work</a></div>`); });
            db.ref('settings').on('value', snap => {
                if(snap.val()) {
                    const s = snap.val(); document.getElementById('noticeText').innerText = s.notice; document.getElementById('verFee').innerText = "৳" + (s.fee||50);
                    if(s.noticeImg) { document.getElementById('dashNoticeImg').src = s.noticeImg; document.getElementById('dashNoticeImg').style.display='block'; } else document.getElementById('dashNoticeImg').style.display='none';
                    if(s.paymentLogos) { if(s.paymentLogos.bkash) document.querySelectorAll('.logo-bkash').forEach(i => i.src = s.paymentLogos.bkash); if(s.paymentLogos.nagad) document.querySelectorAll('.logo-nagad').forEach(i => i.src = s.paymentLogos.nagad); if(s.paymentLogos.rocket) document.querySelectorAll('.logo-rocket').forEach(i => i.src = s.paymentLogos.rocket); }
                }
            });
        }

        function initStaff() {
            setupMenu('staff'); showScreen('staffDash');
            db.ref(`${currentRoleTable}/${currentUser.key}`).on('value', s => {
                if(!s.exists()) return;
                currentUser = {...s.val(), key: currentUser.key};
                document.getElementById('saBal').innerText = "৳ " + (currentUser.balance || 0);
                document.getElementById('saWBal').innerText = "৳ " + (currentUser.balance || 0);
                document.getElementById('saPName').innerText = currentUser.name;
                document.getElementById('saPPhone').innerText = currentUser.phone;
                document.getElementById('roleBadge').innerText = "Role: " + currentRoleName;
                if(currentUser.assigned) myAssignedIDs = Object.values(currentUser.assigned);
                loadMyStudents();
            });
            db.ref('staff_withdrawals').orderByChild('userKey').equalTo(currentUser.key).on('value', s => {
                const d = document.getElementById('saWHistory'); d.innerHTML=""; let arr=[]; s.forEach(c=>arr.push(c.val()));
                if(arr.length === 0) d.innerHTML = "No History.";
                arr.reverse().forEach(w => {
                    let color = w.status=='Approved'?'green':(w.status=='Rejected'?'red':'orange');
                    d.innerHTML += `<div class="history-card" style="border-left-color:${color}">৳${w.amount} (${w.method}) <span class="status-badge" style="background:${color}">${w.status}</span><br>To: ${w.number}</div>`;
                });
            });
        }

        function loadMyStudents() {
            db.ref('users').on('value', snap => {
                allMyStudents = [];
                snap.forEach(child => { if(myAssignedIDs.includes(child.val().id)) allMyStudents.push(child.val()); });
                filterMyStudents();
            });
        }
        window.filterMyStudents = function() {
            const q = document.getElementById('saSearch').value.toLowerCase();
            const div = document.getElementById('myStudentList'); div.innerHTML = "";
            const arr = allMyStudents.filter(u => u.id.toLowerCase().includes(q) || u.phone.includes(q));
            if(arr.length === 0) div.innerHTML = "<p>No members found.</p>";
            else arr.forEach(u => div.innerHTML += `<div class="sa-card"><b>${u.name}</b> (${u.id})<br>Phone: ${u.phone} | Bal: ৳${u.balance}</div>`);
        }

        window.staffWithdrawRequest = function() {
            const am = parseInt(document.getElementById('saWAmount').value), met = document.getElementById('saWMethod').value, num = document.getElementById('saWNumber').value;
            if(!met) return alert("Select Payment Method");
            if(currentUser.balance >= am && am >= 50 && num) {
                db.ref(`${currentRoleTable}/${currentUser.key}`).update({balance: currentUser.balance-am});
                db.ref('staff_withdrawals').push({userKey: currentUser.key, roleTable: currentRoleTable, roleTag: currentRoleName, name: currentUser.name, phone: currentUser.phone, amount: am, method: met, number: num, status: 'Pending'});
                alert("Request Sent! Check History.");
            } else alert("Invalid Amount or Balance");
        }

        window.submitGmailJob = function() {
            const mail = document.getElementById('jobGmail').value, pass = document.getElementById('jobGPass').value;
            if(!mail || !pass) return alert("Enter Mail and Password");
            db.ref('gmail_tasks').push({ studentId: currentUser.id, studentName: currentUser.name, gmail: mail, password: pass, status: 'Pending', date: new Date().toLocaleDateString() });
            alert("Submitted!"); document.getElementById('jobGmail').value = ""; document.getElementById('jobGPass').value = "";
        }
        window.handleWithdraw = function() {
            const am = parseInt(document.getElementById('wAmount').value), num = document.getElementById('wNumber').value, met = document.getElementById('wMethod').value;
            if(!met) return alert("Select Payment Method");
            if(currentUser.balance >= am && am >= 100 && num) {
                db.ref('users/'+currentUser.key).update({balance: currentUser.balance-am});
                db.ref('withdrawals').push({studentId:currentUser.id, amount:am, number:num, method:met, status:'Pending'});
                alert("Request Sent!");
            } else alert("Insufficient Balance or Min 100");
        }
        window.submitTask = function() {
            const proof = document.getElementById('taskProof').value;
            if(!proof) return alert("Enter proof link");
            db.ref('tasks').push({ studentId: currentUser.id, studentName: currentUser.name, proof: proof, status: 'Pending', date: new Date().toLocaleDateString() });
            alert("Proof Submitted!"); document.getElementById('taskProof').value = "";
        }
        window.handleRegister = function() {
            const name = document.getElementById('regName').value, phone = document.getElementById('regPhone').value, pass = document.getElementById('regPass').value, ref = document.getElementById('regRef').value;
            const id = "STD-" + Math.floor(10000 + Math.random() * 90000);
            if(!name || !phone || !pass) return alert("Fill All Fields");
            db.ref('users').orderByChild('phone').equalTo(phone).once('value', s => {
                if(s.exists()) alert("Phone Exists!");
                else {
                    if(ref) db.ref('users').orderByChild('id').equalTo(ref).once('value', r => { if(r.exists()) { let rKey = Object.keys(r.val())[0]; db.ref('users/'+rKey).update({balance: (r.val()[rKey].balance||0)+10}); } });
                    db.ref('users').push({id, name, phone, password:pass, balance:0, isVerified:false, isBlocked:false}).then(() => { alert("Success! ID: "+id); showScreen('loginScreen'); });
                }
            });
        }
        window.submitVerification = function() {
            const met = document.getElementById('verifyMethod').value; if(!met) return alert("Select Payment Method");
            db.ref('verifications').push({studentId:currentUser.id, studentName:currentUser.name, phone:currentUser.phone, trx:document.getElementById('verifyTrx').value, method:met, userKey: currentUser.key});
            alert("Sent! Wait for Admin."); logout();
        }

        function setupMenu(role) {
            const m = document.getElementById('menuItems');
            if(role === 'student') m.innerHTML = `<div class="menu-item" onclick="showScreen('dashboardScreen')">🏠 Dashboard</div><div class="menu-item" onclick="showProfile()">👤 Profile</div><div class="menu-item" onclick="showScreen('gmailScreen')">📧 Sell Gmail</div><div class="menu-item" onclick="showScreen('taskScreen')">📝 Jobs</div><div class="menu-item" onclick="showScreen('withdrawScreen')">💰 Wallet</div><div class="menu-item" onclick="showScreen('allHistoryScreen')">📜 History</div>`;
            else m.innerHTML = `<div class="menu-item" onclick="showScreen('staffDash')">🏠 Dashboard</div><div class="menu-item" onclick="showScreen('staffProfile')">👤 Profile</div><div class="menu-item" onclick="showScreen('staffWallet')">💰 Wallet</div><div class="menu-item" onclick="showScreen('staffHistory')">📜 History</div>`;
        }
        window.joinLive = function() { db.ref('settings/liveLink').once('value', s=>window.open(s.val())); }
        window.copyRef = function() { navigator.clipboard.writeText(location.href.split('?')[0]+"?ref="+currentUser.id); alert("Referral Link Copied!"); }
        window.logout = function() { currentUser=null; currentRoleTable=""; currentRoleName=""; showScreen('loginScreen'); switchLogin('student'); }
        window.showScreen = function(id) { document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active-screen')); document.getElementById(id).classList.add('active-screen'); toggleMenuIfOpen(); }
        window.toggleMenu = function() { document.getElementById('sidebar').classList.toggle('open'); document.getElementById('overlay').style.display = document.getElementById('sidebar').classList.contains('open') ? 'block' : 'none'; }
        function toggleMenuIfOpen() { if(document.getElementById('sidebar').classList.contains('open')) toggleMenu(); }
        window.showProfile = function() { showScreen('profileScreen'); }
    </script>
</body>
</html>
