# lodresch.github.io
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>NÃO ACREDITE NELE</title>

<style>
body{
    background:#000;
    color:#fff;
    font-family:Arial, sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    text-align:center;
    margin:0;
}

.container{
    width:500px;
}

input{
    width:250px;
    padding:10px;
    margin-top:20px;
    background:#111;
    color:white;
    border:1px solid #444;
}

button{
    padding:10px 20px;
    margin-left:5px;
    cursor:pointer;
}

#msg{
    margin-top:30px;
    color:#999;
}
</style>
</head>
<body>

<div class="container">

    <h1>NÃO ACREDITE NELE</h1>

    <p id="texto">
        Se você encontrou esta página, ele já mentiu para você.
        <br><br>
        O oposto da escuridão revela o caminho.
    </p>

    <input id="resposta" placeholder="Digite a resposta">
    <button onclick="verificar()">Enviar</button>

    <div id="msg"></div>

</div>

<script>

let fase = 1;

function verificar(){

    let resposta = document
        .getElementById("resposta")
        .value
        .toLowerCase()
        .trim();

    let texto = document.getElementById("texto");
    let msg = document.getElementById("msg");

    // FASE 1
    if(fase === 1){

        if(resposta === "luz"){

            fase = 2;

            texto.innerHTML = `
            BOA ESCOLHA.
            <br><br>
            A próxima verdade está escondida:
            <br><br>
            3-19-16-5-12-8-15
            `;

            msg.innerHTML = "Dica: A=1, B=2...";
        }
        else{
            msg.innerHTML = "Resposta incorreta.";
        }

    }

    // FASE 2
    else if(fase === 2){

        if(resposta === "espelho"){

            fase = 3;

            texto.innerHTML = `
            MUITO BEM.
            <br><br>
            Leia ao contrário:
            <br><br>
            EDADREV
            `;

            msg.innerHTML = "";
        }
        else{
            msg.innerHTML = "Resposta incorreta.";
        }

    }

    // FASE 3
    else if(fase === 3){

        if(resposta === "verdade"){

            texto.innerHTML = `
            PARABÉNS.
            <br><br>
            Você chegou ao fim do teste.
            <br><br>
            Mas ele sabia que você chegaria.
            `;

            document.getElementById("resposta").style.display = "none";

            document.querySelector("button").style.display = "none";

            msg.innerHTML = "FIM";
        }
        else{
            msg.innerHTML = "Resposta incorreta.";
        }

    }

}

</script>

</body>
</html>
