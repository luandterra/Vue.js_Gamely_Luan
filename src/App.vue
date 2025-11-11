<script setup></script>

<template>
  <head>
    <link href='https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css' rel='stylesheet'>
  </head>
  <div class="minha-pagina"> 

    <header>
      <div class="menu">
        <h1>GAME<span>LY</span></h1>
        <a class="minu" href="#"> <i id="i" class='bx bx-menu'></i> menu <i class='bx bx-chevron-down'></i></a>
        <div class="pesquisa">
          <input type="text" placeholder="Pesquisar">
          <i style="color: #fff;" class='bx bx-search'></i>
        </div>
        <p class="zero" style="color: #fff;">0</p>
        <img src="./images/sacola.png" alt="">
      </div>
    </header>

    <main>
      <div class="page">
        <p><span><a href="#">Página Inicial</a> > </span> Loja</p>
      </div>
      <div class="products">
        <div class="main">
          <h1>Categorias</h1>
          <div class="color">
            <div class="color1"></div>
            <div class="color2"></div>
          </div>
          <div class="categorias">
            <h2><i class='bx bx-chevron-down'></i> Jogos (3)</h2>
            <div class="contas">
              <ul>
                <li><i class='bx bx-chevron-right'></i> <img src="./images/ps.png" alt=""> PlayStation (12)</li>
                <li><i class='bx bx-chevron-right'></i> <img src="./images/xbox.png" alt=""> Xbox (12)</li>
                <li><i class='bx bx-chevron-right'></i> <img src="./images/steam.png" alt=""> Steam (12)</li>
              </ul>
            </div>
          </div>
        </div>
      
        <div class="main2">
          <h1>Loja</h1>
          <div class="color">
            <div class="color3"></div>
            <div class="color4"></div>
          </div>
          <div class="menu_cima">
            <div class="list">
              <div class="listar">
                <div class="quadrado"></div>
                <div class="linhas">
                  <div class="linha1"></div>
                  <div class="linha2"></div>
                </div>
              </div>
              <div class="listar">
                <div class="quadrado"></div>
                <div class="linhas">
                  <div class="linha1"></div>
                  <div class="linha2"></div>
                </div>
              </div>
            </div>

            <div class="list2">
              <div class="listar2">
                <div class="quadrado2"></div>
                <div class="quadrado2"></div>
              </div>
              <div class="listar2">
                <div class="quadrado2"></div>
                <div class="quadrado2"></div>
              </div>
            </div>

            <p>Exibindo 1-20 de 36 resultados</p>
            <p style="border: 2px solid #717171; padding: 0.5%; border-radius: 30px; display: flex; align-items: center;">Ordenação Padrão <i class='bx bx-chevron-down'></i></p>
            <p style="border: 2px solid #717171; padding: 0.5%; border-radius: 30px; display: flex; align-items: center;">Show 20 <i class='bx bx-chevron-down'></i></p>
          </div>
          
          <div class="jogos">
          <div class="blocks">
            <img src="./images/Forza Horizon.png" alt="">
            <div class="descricao">
              <p>Xbox</p>
              <h3>Forza Horizon 5</h3>
              <h3>R$249,00</h3>
              <div class="estrelas">
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
              </div>
            </div>
          </div>
          <div class="blocks">
            <img src="./images/Spider man 2.png" alt="">
            <div class="descricao">
              <p>PlayStation</p>
              <h3>Marvel’s Spider-Man 2</h3>
              <h3>R$299,90</h3>
              <div class="estrelas">
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
              </div>
            </div>
          </div>
          <div class="blocks">
            <img src="./images/God of War Ragnarok.png" alt="">
            <div class="descricao">
              <p>PlayStation</p>
              <h3>God of War: Ragnarök</h3>
              <h3>R$349,90</h3>
              <div class="estrelas">
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
              </div>
            </div>
          </div>
          <div class="blocks">
            <img src="./images/The Last Of Us Part II.png" alt="">
            <div class="descricao">
              <p>PlayStation</p>
              <h3>The Last Of Us Part II</h3>
              <h3>R$249,00</h3>
              <div class="estrelas">
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
                <i class='bx bxs-star' ></i>
              </div>
            </div>
          </div>
        </div>
        </div>
      </div>
    </main>

    <div class="redes">
      <img src="./images/instagram.png" alt="">
    </div>
    <div class="redes2">
      <img src="./images/whatsapp.png" alt=""></img>
    </div>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Poppins", sans-serif; 
}
</style>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap');
.minha-pagina {
  background-image: url(./images/fundo.png);
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
  min-height: 100vh;
  background-attachment: fixed;
}

.menu{
  padding: 0.6%;
  display: flex;
  align-items: center;
  flex-direction: row;
  justify-content: space-between;
  background-color: rgba(0, 0, 0, 0.5);
}

.zero{
  position: absolute;
  left: 96.5%;
  top: 3%;
  background-color: #B710FF;
  padding: 0px 6px 0px 6px;
  border-radius: 50%;
}

.menu h1{
  color: #fff;
  font-weight: bold;
  font-size: 50px;
}

.menu h1 span{
  color: #B710FF;
}

.pesquisa{
  display: flex;
  align-items: center;
  justify-content: center;
}

.minu{
  font-size: 20px;
  text-decoration: none;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 5%;
  font-weight: bold;
}

.minu #i{
  font-size: 30px;
}

.minu:hover{
  color: #B710FF;
  transition: 0.5s;
}


.pesquisa input{
  border: 1px solid #717171;
  background-color: transparent;
  border-radius: 25px 0 0 25px;
  padding-left: 5%;
  padding-top: 3%;
  padding-bottom: 3%;
  padding-right: 100%;
  font-size: 18px;
  font-weight: bold;
  color: #fff;
}

.pesquisa i{
  background-color: #B710FF;
  padding: 3.8%;
  font-size: 25px;
  border-radius: 0 25px 25px 0;
  font-weight: bold;
  text-align: center;
}

.menu img{
  width: 40px;
}

.menu img:hover{
  cursor: pointer;
}

.page{
  padding: 2%;
  background-color: rgba(57, 57, 57, 0.5);
  font-size: 20px;
  color: #717171;
}

.page p span{
  color: #fff;
}

.page p span a{
  text-decoration: none;
  color: #fff;
}

.page p span a:hover{
  color: #B710FF;
  transition: 0.5s;
}

.products{
  display: flex;
  background-color: rgba(0, 0, 0, 0.5);
  padding: 1%;
}

.main h1{
  color: #fff;
}

.color1{
  border: 3px solid #fff;
  position: absolute;
  width: 14%;
  top: 33%;
}

.color2{
  border: 3px solid #717171;
  position: absolute;
  width: 10%;
  top: 33%;
  left: 13.5%;
}

.color3{
  border: 3px solid #B710FF;
  position: absolute;
  width: 4.5%;
  top: 33%;
}

.color4{
  border: 3px solid #717171;
  position: absolute;
  width: 67.1%;
  top: 33%;
  left: 31.5%;
}

.categorias{
  margin-top: 10%;
  color: #fff;
  background-color: rgba(57, 57, 57, 0.5);
  padding-bottom: 72%;
  padding-top: 5%;
  padding-left: 4%;
  border-radius: 8px;
}

.categorias img{
  width: 30px;
}

.contas{
  margin-right: 62px;
  margin-left: 10px;
}

.categorias ul{
  list-style: none;
  margin-top: 20px;
  margin-left: 20px;
  font-size: 23px;
  font-weight: bold;
  text-wrap: nowrap;
}

.categorias ul li{
  display: flex;
  align-items: center;
  margin-bottom: 5%;
  gap: 2%;
}

.main2{
  display: flex;
  flex-direction: column;
  color: #fff;
  margin-left: 4%;
}

.menu_cima{
  display: flex;
  align-items: center;
  justify-content: space-between;
  background-color: rgba(57, 57, 57, 0.5);
  width: 105.7%;
  margin-top: 3.5%;
  margin-bottom: 2%;
  padding: 2%;
  border-radius: 8px;
  font-size: 20px;
  
}

.list{
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.listar{
  display: flex;
  gap: 2px;
}

.quadrado{
  border: 4px solid #717171;
  padding: 6px;
  border-radius: 2px;
}

.list2{
  display: flex;
  flex-direction: column;
  gap: 2px;
}


.listar2{
  display: flex;
  gap: 2px;
}

.quadrado2{
  border: 4px solid #fff;
  padding: 6px;
  border-radius: 2px;
}

.linha1{
  border: 3px solid #717171;
  border-radius: 2px;
  width: 30px;
  margin-top: 1px;
}

.linha2{
  border: 3px solid #717171;
  border-radius: 2px;
  width: 15px;
  margin-top: 5px;
}

.jogos{
  display: flex;
  gap: 2%;
}

.jogos img{
  width: 249px;
  border-radius: 8px 8px 0 0;
}

.blocks{
  display: flex;
  flex-direction: column;
}

.descricao{
  background-color: #1e1e1e;
  text-align: center;
  padding-top: 2%;
  padding-bottom: 2%;
  border-radius: 0 0 8px 8px;
}

.redes{
  position: absolute;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  top: 86%;
  left: 97%;
}

.redes img{
  width: 55px;
  position: fixed;
}

.redes2{
  position: absolute;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  top: 94%;
  left: 97%;
}

.redes2 img{
  width: 55px;
  position: fixed;
}
</style>