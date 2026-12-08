<img width="4032" height="8098" alt="image" src="https://github.com/user-attachments/assets/b5f3cea9-d540-4718-a50c-9ddd500540a6" /># https-iPatientCareSupport.github.io-support-kb-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>iPatientCare Support Knowledge Base</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Segoe UI, Arial, sans-serif;
}

body{
    background:#f5f7fa;
    color:#333;
}

header{
    background:#0056b3;
    color:white;
    padding:25px;
    text-align:center;
    box-shadow:0 2px 10px rgba(0,0,0,0.1);
}

header h1{
    font-size:32px;
}

header p{
    margin-top:8px;
    opacity:0.9;
}

.search-section{
    padding:25px;
    text-align:center;
}

.search-box{
    width:60%;
    max-width:700px;
    padding:12px;
    border:1px solid #ccc;
    border-radius:6px;
    font-size:16px;
}

.category-container{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
    padding:20px 40px;
}

.category-card{
    background:white;
    padding:25px;
    border-radius:10px;
    text-align:center;
    box-shadow:0 3px 10px rgba(0,0,0,0.1);
    transition:0.3s;
    cursor:pointer;
}

.category-card:hover{
    transform:translateY(-5px);
    background:#eef5ff;
}

.category-card h3{
    color:#0056b3;
}

.section-title{
    padding:20px 40px;
    color:#0056b3;
}

table{
    width:95%;
    margin:auto;
    border-collapse:collapse;
    background:white;
    box-shadow:0 2px 10px rgba(0,0,0,0.1);
}

th{
    background:#0056b3;
    color:white;
    padding:12px;
}

td{
    padding:12px;
    border-bottom:1px solid #ddd;
}

tr:hover{
    background:#f2f8ff;
}

.btn{
    background:#0056b3;
    color:white;
    border:none;
    padding:8px 15px;
    border-radius:5px;
    cursor:pointer;
}

.btn:hover{
    background:#003d80;
}

#guideSection{
    width:95%;
    margin:30px auto;
    background:white;
    padding:25px;
    border-radius:10px;
    box-shadow:0 3px 10px rgba(0,0,0,0.1);
}

.guide-title{
    color:#0056b3;
    margin-bottom:15px;
}

ul{
    margin-left:20px;
    margin-top:10px;
}

li{
    margin-bottom:8px;
}

footer{
    text-align:center;
    padding:15px;
    margin-top:30px;
    background:#003d80;
    color:white;
}
</style>
</head>

<body>

<header>
    <h1>iPatientCare Support Knowledge Base</h1>
    <p>Quick Fix Guide & Frequently Asked Questions</p>
</header>

<div class="search-section">
    <input type="text" id="searchInput" class="search-box"
        placeholder="Search issue, scanner, login, sign note, scheduler...">
</div>

<h2 class="section-title">Knowledge Base Categories</h2>

<div class="category-container">

    <div class="category-card">
        <h3>🔑 User Access</h3>
        <p>Password Reset, Permissions, User Access</p>
    </div>

    <div class="category-card">
        <h3>📅 Scheduling</h3>
        <p>Rooms, Blocks, Transfers, Appointments</p>
    </div>

    <div class="category-card">
        <h3>📝 Clinical Notes</h3>
        <p>Signing, Co-Signing, Amendments</p>
    </div>

    <div class="category-card">
        <h3>🖨️ Scanner Issues</h3>
        <p>Card Scanner, Paper Scanner, TWAIN</p>
    </div>

    <div class="category-card">
        <h3>💰 Billing & ERA</h3>
        <p>Claims, ERA, Payments</p>
    </div>

    <div class="category-card">
        <h3>⚡ Performance</h3>
        <p>Slowness, Freezing, Loading Issues</p>
    </div>

</div>

<h2 class="section-title">Quick Fix Matrix</h2>

<table id="faqTable">

<thead>
<tr>
    <th>Issue</th>
    <th>Symptoms</th>
    <th>Quick Fix</th>
    <th>Guide</th>
</tr>
</thead>

<tbody>

<tr>
    <td>User Cannot Login</td>
    <td>Invalid Credentials</td>
    <td>Reset Password</td>
    <td><button class="btn" onclick="showGuide('login')">View Guide</button></td>
</tr>

<tr>
    <td>Unable to Sign Note</td>
    <td>Sign Button Disabled</td>
    <td>Check Permissions</td>
    <td><button class="btn" onclick="showGuide('sign')">View Guide</button></td>
</tr>

<tr>
    <td>Card Scanner Not Working</td>
    <td>No Scanner Found</td>
    <td>Reinstall Driver</td>
    <td><button class="btn" onclick="showGuide('scanner')">View Guide</button></td>
</tr>

<tr>
    <td>ERA Missing</td>
    <td>No Payments Received</td>
    <td>Restart ERA Service</td>
    <td><button class="btn" onclick="showGuide('era')">View Guide</button></td>
</tr>

<tr>
    <td>Application Slow</td>
    <td>Freezing & Delay</td>
    <td>Review Logs</td>
    <td><button class="btn" onclick="showGuide('slow')">View Guide</button></td>
</tr>

</tbody>

</table>

<div id="guideSection">
    <h2 class="guide-title">Knowledge Base Guide</h2>
    <p>Select any guide from the Quick Fix Matrix above.</p>
</div>

<footer>
    © 2026 iPatientCare Support Knowledge Base
</footer>

<script>

function showGuide(type){

let content = "";

if(type === "login"){
content = `
<h2 class="guide-title">User Cannot Login</h2>
<h3>Symptoms</h3>
<ul>
<li>Invalid Username or Password</li>
<li>User Locked</li>
<li>Unable to Access Dashboard</li>
</ul>

<h3>Resolution</h3>
<ol>
<li>Verify username.</li>
<li>Reset password.</li>
<li>Check account status.</li>
<li>Unlock user if required.</li>
<li>Ask user to login again.</li>
</ol>

<h3>Escalate If</h3>
<ul>
<li>Multiple users affected.</li>
<li>Password reset not working.</li>
</ul>`;
}

if(type === "sign"){
content = `
<h2 class="guide-title">Unable to Sign Clinical Note</h2>

<h3>Symptoms</h3>
<ul>
<li>Sign Button Disabled</li>
<li>Error while signing note</li>
</ul>

<h3>Resolution</h3>
<ol>
<li>Check Sign Permission.</li>
<li>Verify User Role.</li>
<li>Reset Electronic Signature.</li>
<li>Logout and Login.</li>
</ol>

<h3>Verification</h3>
<ul>
<li>User successfully signs note.</li>
</ul>`;
}

if(type === "scanner"){
content = `
<h2 class="guide-title">Card Scanner Not Working</h2>

<h3>Resolution</h3>
<ol>
<li>Check scanner connection.</li>
<li>Verify TWAIN driver.</li>
<li>Reinstall Scanner Utility.</li>
<li>Restart workstation.</li>
</ol>

<h3>Escalate If</h3>
<ul>
<li>Scanner detected in Windows but not in EHR.</li>
</ul>`;
}

if(type === "era"){
content = `
<h2 class="guide-title">ERA Missing</h2>

<h3>Resolution</h3>
<ol>
<li>Check ERA Service Status.</li>
<li>Restart Services.</li>
<li>Review ERA Logs.</li>
<li>Verify Payer File Receipt.</li>
</ol>`;
}

if(type === "slow"){
content = `
<h2 class="guide-title">Application Slowness</h2>

<h3>Resolution</h3>
<ol>
<li>Check CPU & Memory Usage.</li>
<li>Clear Browser Cache.</li>
<li>Review Log Files.</li>
<li>Test Multiple Users.</li>
<li>Escalate with Logs.</li>
</ol>`;
}

document.getElementById('guideSection').innerHTML = content;
}

document.getElementById('searchInput').addEventListener('keyup', function() {

let filter = this.value.toLowerCase();
let rows = document.querySelectorAll('#faqTable tbody tr');

rows.forEach(row => {
let text = row.textContent.toLowerCase();
row.style.display = text.includes(filter) ? '' : 'none';
});

});

</script>

</body>
</html>
