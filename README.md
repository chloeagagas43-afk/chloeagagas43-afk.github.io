<!DOCTYPE html>
<html>
<head>
<title>Page Title</title>
<style>
body {
       mrgin:0;padding:0;font-size:28px;
       }
h1, h2, p {
        margin:10px;
        }
ul.navbar {
        list-style-type: none;
        margin: 0;
        padding: 0;
        overflow: hidden;
        background-color:lightblue;
        position: sticky;
        top: 0;
        }
ul li.navbar {
         float:left;
        }
ul li a {
        display: block;   
        color: navyblue;
        text-align: centers;
        padding: 14px 16px;
        text-decoration: none;
        }
ul li a:hover {
        background-color: pink;
        }
ul li a:active {
        background-color: light brown;
        }
</style>
</head>
<body>

<h1>My Porfolio</h1>
<h6>About HTML</h6>
<ul class="navbar">
<li class="navbar"><a class="active" href="index.html">Home</a></li>
<li class="navbar"><a href="a1_hpf.html">Activity 1</a></li>
<li class="navbar"><a href="a2_limg.html">Activity 2</a></li>
<li class="navbar"><a href="a3_list.html">Activity 3</a></li>
<li class="navbar"><a href="a4_table.html">Activity 4</a></li>
<li class="navbar"><a href="a5_rform.html">Activity 5</a></li>
<li style="float:right"><a href="summary.html">Summary</a></li>
</ul>
<p>Klowi Aliya.</p>
<a href=https://www.booking.com/"booking.com">Booking</a>
<img src="https://tse4.mm.bing.net/th/id/OIP.XEycAeqBiRMbExrzSgUgPwHaHN?r=0&rs=1&pid=ImgDetMain&o=7&rm=3">
<img src="C:\Users\Student\Desktop\Web Page KLOWII\images\youtube logo.webp"height=35% width=35%>
<p style="color:blue;font-size:20px; style="font-
family:courier;>STITCH.</p>
<p title="I'm a tooltip">FERRARI.</p>
<p>Having <sub> a</sub> peaceful <sup>life</sup></p>
<h2>Unordered kasi wala pa akong pera</h2>
<ul style="list-style-type:circle;">
  <li>Paris</li>
  <li>New York</li>
  <li>London</li>
</ul
<h2>Ordered kasi nagamit ko na</h2>
<ol type="I">
  <li>Pants</li>
  <li>Phone Case</li>
  <li>Lippie</li>
</ol>
<h2>Describe kasi nadescribe</h2>
<dl>
  <dt>Booking</dt>
  <dt>- Availability</dd>
  <dt>Youtube</dt>
  <dt>- Content Variety</dd>
</d1>

<table>
<tr>
<th>LAST NAME</th>
<th>FIRST NAME</th>
<th>LEVEL</th>
<th>SECTION</th>
<th>HEIGHT (CM)</th>
<th>AGE</th>
</tr>
<tr>
<td>AGAGAS</td>
<td>CHLOE ALLEIAH</td>
<td>10</td>
<td>TITANIUM</td>
<td>140</td>
<td>15
</tr>
<table>
<h2>Registration Form</h2>
</form action=">action_klowiya.php" target="_blank" method="post">
<label for="fname">First Name:</label>
<input type="text" id=fname" name="fname"></input><br><br>
<label for="lname">Last Name:</label>
<input type="text" id=lname" name="lname"></input><br><br>
<label for="lrn">LRN:</label>
<input type="number" id="lrn name="lrn maxlength="12"></input><br>
<h3>Gender</h3>
<input type="radio" id="male" name="gender" value="Male"></input>
<label for="male">Male</label>
<input type="radio" id="female" name="gender" value="Female"></input>
<label for="female">Female</label><br>
<label for=bdate">Birth Date:></label>
<input type="date" id="bdate" name="bdate"></input><br>
<labelfpr="level">Level:</label>
<select id="level" name="level">
        <option value="7">7</option>
        <option value="8">8</option>
        <option value="9">9</option>
        <option value="10">10</option>
        <option value="11">11</option>
        <option value="12">12</option>
</select><br>
<label for="section">Section:</label>
<input type="text" id=section" name="section"></input><br><br>
<h3>Available Gadget</h3>
<input type="checkbox" id="smartphone" name="gadget" value="Smartphone">
<label for="smartphone">Smartphone</label><br>
<input type="checkbox" id="laptop" name="gadget" value="Laptop">
<label for="laptop">Laptop</label><br>
<input type="checkbox" id="tablet" name="gadget" value="Tablet">
<label for="tablet">Tablet</label><br>
<input type="checkbox" id="swatch" name="gadget" value="Smart Watch">
<label for="smart watch">Smart Watch</label><br>
<input type="checkbox" id="Vr/ar" name="gadget" value"VR/AR">
<label for="vr/ar">VR/AR</label><br>
<h3>Comments and Suggestions:</h3>
<textarea name="message"rows="10" cols="30"></textarea><br><br>
<input type="submit" value="Submit"></input>
<input type="reset" Value="Reset"></input>
</form>


</body>
</html>
