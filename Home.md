Welcome to the html-css wiki!

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8"/>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Restaurant Website</title>
    <link rel="stylesheet" type="text/css" href="restaurant website.css">
    <link rel="stylesheet"
    href="https://unpkg.com/boxicons@latest/css/boxicons.min.css">

    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/
    css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,600;0,700;0,800;0,900;1,500&display=swap" rel="stylesheet">
 

</head>
<body>
    
    <header>
          <a href="#" class="logo">WONDA'S PLACE</a>
          <div class="bx bx-menu" id="menu-icon"></div>

          <ul class="navbar">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#menu">Menu</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#contact">Contact</a></li>
          </ul>
    </header>
    
<!-------home start------>
    <section class="home" id="home">
        <div class="home-text">
            <h1>WONDA'S PLACE</h1>
            <h2>The Home<br> Of Tasteful Delights</h2>
            <a href="#" class="btn">Today's Menu</a>
        </div>
        <div class="home-img">
        <img src="fried rice.png" alt="">
        </div>
    </section>

    <!-------about start------>
    <section class="about" id="about">
        <div class="about-img">
        <img src="shawarma.png" alt="">
        </div>

        <div class="about-text">
         <span>About Us</span>
         <h2>Taste And Tastify</h2>
         <p> Lorem ipsum, dolor sit amet consectetur adipisicing elit. Recusandae 
            consequatur, officia minus optio minima autem totam ipsam voluptatibus 
            doloribus provident, modi dolores excepturi necessitatibus 
            adipisci numquam et dolor quidem deserunt.</p>
            <a href="#" class="btn">Today's Menu</a>
        </div>
    </section>

        <!-------about start------>
        <section class="menu" id="menu">
            <div class="heading">
        <span>Food menu</span>
        <h2>Fresh Taste And Great Price</h2>
            </div>

            <div class="menu-container">
             <div class="box">
            <div class="box-img">
             <img src="chips.png" alt="" >
            </div>
            <h2>Chips</h2>
            <h3>Tasty Food</h3> 
            <span>N500.00</span>   
            <i class='bx bx-cart'></i>
            </div> 

            <div class="menu-container">
                <div class="box">
               <div class="box-img">
                <img src="fried rice.png" alt="" >
               </div>
               <h2>Fried Rice</h2>
               <h3>Tasty Food</h3> 
               <span>N500.00</span>   
               <i class='bx bx-cart'></i>
               </div>

               <div class="menu-container">
                <div class="box">
               <div class="box-img">
                <img src="shawarma2.png" alt="" ">
               </div>
               <h2>Shawarma</h2>
               <h3>Tasty Food</h3> 
               <span>N500.00</span>   
               <i class='bx bx-cart'></i>
               </div>

            </div>

        </section>

</body>
</html>

*{
    padding: 0;
    margin: 0;
    box-sizing: border-box;
    font-family: 'Poppins', sans-serif;
    scroll-behavior: smooth;
    list-style: none;
    text-decoration: none;
}

:root{
    --main-color:#ff702a;
    --text-color:#fff;
    --bg-color:#1e1c2a;
    --big-fonts:5rem;
    --h2-fonts:2.25rem;
    --p-fonts:0.9rem;
}
*::selection{
background: var(--main-color);
color: #fff;
}
body{
    color: var(--text-color);
    background: var(--bg-color);
}
header{
    position: fixed;
    top: 0;
    right: 0;
    width: 100%;
    z-index: 1000;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 30px 170px;
    background: var(--bg-color);
}
.logo{
    color: var(--main-color);
    font-weight: 400;
    font-size: 2.4rem;
}
.navbar{
    display: flex;
}
.navbar a{
    color: var(--text-color);
    font-size: 1.1rem;
    padding: 10px 20px;
    font-weight: 500;
}
.navbar a:hover{
    color: var(--main-color);
    transition: .4s;
}
#menu-icon{
    font-size: 2rem;
    cursor: pointer;
    display: none;
}
section{
    padding: 70px 17%;
}
.home{
    width: 100%;
    min-height: 90vh;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    grid-gap: 1.5rem;
    align-items: center;
}
.home-img img{
max-width: 100%;
width: 300px;
height: auto;
}
.home-text h1{
font-size: var(--big-fonts);
color: var(--main-color);
}
.home-text h2{
    font-size: var(--h2-fonts);
    margin: 1rem 0 2rem;
}
.btn{
    display: inline-block;
    padding: 10px 20px;
    background: var(--main-color);
    color: #fff;
    border-radius: 0.5rem;
}
.btn:hover{
    transform: scale(1.2) translateY(10px);
    transition: .4s;
} 
.about{
    display: grid;
    grid-template-columns: repeat(2, 2fr);
    grid-gap: 1.5rem;
    align-items: center;
}
.about-img img{
     max-width: 100%;
     width: 400px;
     height: auto;
}
.about-text span{
    color: var(--main-color);
    font-weight: 600;
}
.about-text h2{
    font-size: var(--h2-fonts);
}
.about-text p{
    margin: o.8rem 0 1.8rem;
    line-height: 1.7;
}
.heading{
    text-align: center;
}
.heading span{
    color: var(--main-color);
    font-weight: 600;
}
.heading h2{
    font-size: var(--h2-fonts);
}
.menu-container{
   display: grid;
   grid-template-columns: repeat(auto-fit, minmax(220px, auto));
   grid-gap: 1.5rem;
   align-items: center; 
}
.box{
    position: relative;
    margin-top: 4rem;
    height: auto;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    background: #ffeee7;
    padding: 20px;
    border-radius: 0.5rem;
}
.box-img{
    width: 220px;
    height: 220px;
}
.box-img img{
    width: 100%;
    height: 100%;
}
.box h2{
    font-size: 1.3rem;
    color: var(--bg-color);
}
.box h3{
    color: var(--bg-color);
    font-size: 1rem;
    font-weight: 400;
    margin: 4px 0 10px;
}
.box span{
    font-size: var(--p-fonts);
    color: var(--main-color);
    font-weight: 600;
}