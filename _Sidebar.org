<!DOCTYPE html>
<html>
<head>
<title>Page Title</title>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
<link href="//netdna.bootstrapcdn.com/twitter-bootstrap/2.3.2/css/bootstrap-combined.min.css" rel="stylesheet">
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.0/js/bootstrap.min.js"></script>
<link rel="stylesheet" type="text/css" href="style.css">

<style>
*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
.wrapper {
    padding: 25px;
    display: flex;
    justify-content: center;
    background: #ebeeef;
    align-items: center;
    height: 100vh;
}
.inner_container {
    border-radius: 2%;
    width: 50%;
    padding: 41px 0;
    background: #fff;
    box-shadow: 3px 3px 25px #8c8c8c;
}
.inpt_blck {
}
.header {
    background-image: url("img.jpg");
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
    border-radius: 2%;
    background-color: #5d5a5a9e;
    width: 100%;
}
.content {
    /* display: flex; */
    /* justify-content: center; */
    padding: 45px 0;
}
.header h2 {
    margin-top: -41px;
    display: flex;
    justify-content: center;
    padding: 40px 0;
    color: #fff;
    font-size: 40px;
}
.user, .pwd {/* display: table; *//* width: 100%; */}
input#userid , #userpwd{
    outline: none;
    /* position: relative; */
    padding: 14px 6px;
    border: none;
    box-shadow: none;
}
label.usr, .pswd {
    /* padding: 0 10px; */
    /* text-align: left; */
    color: #808080;
    display: table-cell;
}
button {
    border: none;
    padding: 11px 41px;
    border-radius: 20px;
    background: #f1e8f9;
    font-weight: 600;
    margin-top: 25px;
    margin-left: 70px;
}
/* span.line {
    position: absolute;
    content: "";
    background: #217b46;
    width: 25%;
    height: 1px;
    border-bottom: 1px solid #cecece;
} */
</style>
</head>
<body>
<div class="wrapper">
  <div class="inner_container">
    <div class="header">
        <h2>SIGN IN</h2>
    </div>
    <div class="content">
         <form class="form_id" action="" method="post">
             <div class="inpt_blck">
                <div class="user">
                    <label class="usr">Username </label>        
                    <input type="text" id="userid" name="username" placeholder="Enter Your Username" data-validate="Username Required">
                    <span class="line"></span>    
                </div> 
                <div class="pwd">
                    <label class="pswd">Password </label>       
                    <input type="password" id="userpwd" name="pwd" placeholder="Enter Your Password" data-validate="Password Required">
                </div> 
            </div>
            
         </form>
         <button class="submit">Submit</button>
      </div>
    
     </div>
</div>


</body>
</html>
