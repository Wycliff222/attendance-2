<!DOCTYPE html>
<html lang="en"
<meta charset="UTF-8">
<title>QR ATTENDANCE MANAGMENT SYSTEM</title>
<STYle>
    body {font-family:arial,sans-serif;margin:20px}
    .portal{border:1px solid#ccc;padding:20px; margin-bottom: 20px;}
    h2{color:#2c3e50;}
button{padding:10px; margin-top: 10px;}
</style>
</head>
</body>
<h1>QR ATTENDANCE MANAGEMENT SYSTEM</h1>
<!--trainee portal-->
<div class="portal">
    <h2>trainee portal</h2>
    <p>create a class section and generate a QR code for student to scan.</p>
    <form>
        <label>session name:<input type="text"
            name="section"></label><br><br>
            <button type="button"
            onclick="generateQR()">generate QR code</button>
            </form>
            <div id="qrcode"></div>
            <div class="portal"
            <h2>trainee registration</h2>
            <form>
                <lable>trainee ID:<input type="text" ID="trainee id"></lable><br><br>
                <lable>name:<input type="text" id="trainee name"></lable><br><br>
                <lable>admin code:<input type="text" id="trainee code"></lable><br><br>
                <lable>password:<input type="password" id="trainee pass"></lable><br><br>
                <button type="button" oncclick="regestertrainee()">register</button>
            </form>
            <div id="traineeresult"</div>
                </div>
                
<!--student portal-->
<div class="portal">
    <h2>studentportal</h2>
    <p>scan the qr code when you arrive in class to mark attendance </p>
    <button type="button" onclick="scanQR()">scan QR code</button>
    <div id="scanresult"</div>
    <div class="porta"
    <h2>student registration</h2>
    <form>
        <lable>name:<input type="text" id="student name"></lable><br><br>
    <lable>admission number:<input type="text" id="studentadm"></lable><br><br>
    <label>department:<input type="text" id="student department"></label><br><br>
    <label>password:<input type="password" id="studentpass"></label><br><br>
    <button type="button" onclick="registerstudent()">register</button>
    </form>
    <div id="studentresult"></div>
</div>

<!--administrator portal-->
<div class="portal">
    <h2>--administrator portal</h2>
    <p>view attendance records submited by students.</p>
    <button type="button" onclick="viewrecords()">view attendance record</button>
    <div class="portal">
        <h2>--administrator portal</h2>
        <p>provide a regestation code for trainee.</p>
        <form>
            <lable>admin name:<input type="text" id="admin name"></lable><br><br>
            <lable>password:<input type="password" id="adminpass"></lable><br><br>
            <button type="button" onclick="generateadmincode()">generatecode</button>
        </form>
    </div>
</div>
<!--placeholder javascript-->
<script>
    function generateQR() {
        Document.getElementbyid('QRcode').innerHTML=
        "<p>[qrcodewouldappearhere]</P>";
        }
        FUCTIONscanQR(){
            document.getElementbyid("scanresult").innerHTML=generateQR
            "<p> attendance marked successfuly!</p>";
        }
        fuctionviewrecords(){
            Document.getElementbyid("records").innerHTML=
            "<ul><li>student A- present</li><li>student B- present</li></ul>";
            </script>
            </body>
            </html>
        }
