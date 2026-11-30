# ATIVIDADE-01-APIS
Feat: atividade realizada 02
# #REALIZADA POR:ANA LUÍZA OLIVEIRA DO NASCIMENTO 2TI D🩷
——————————————————————————————————————————————-
# index.html
<!-- API - Feito por mim, atividade 01 -->
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>API - Application Programming Interface</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <h1>Minha API de Pokémons 💖</h1>
    <p>Atividade 01 - Criando e Consultando nossa Primeira API</p>

    <h2>Cadastrar Pokémon</h2>
    <form id="pokemonForm">
        <input type="text" id="nomeInput" placeholder="Nome" required>
        <input type="text" id="tipoInput" placeholder="Tipo" required>
        <button type="submit">Adicionar</button>
    </form>

    <h2>Lista da Minha API</h2>
    <p id="mensagem">Carregando...</p>
    <ul id="listaPokemons"></ul>

    <script src="api.js"></script>
</body>
</html>

# style.css

/* Estilo API - feito por mim */
body {
    font-family: sans-serif;
    padding: 20px;
    max-width: 600px;
    margin: auto;
    background-color: #ffd6e7;
    text-align: center;
}

h1 {
    color: #d63384;
}

h2 {
    color: #d63384;
}

form {
    display: flex;
    gap: 8px;
    margin-bottom: 20px;
}

input {
    padding: 10px;
    flex: 1;
    border-radius: 10px;
    border: 1px solid pink;
}

button {
    padding: 8px 12px;
    cursor: pointer;
    border: none;
    border-radius: 10px;
    background-color: #ff8fb8;
    color: white;
}

button:hover {
    background-color: #d63384;
}

ul {
    list-style: none;
    padding: 0;
}

li {
    background: white;
    margin: 5px;
    padding: 10px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-radius: 10px;
}

li button {
    background-color: #ff4d6d;
    font-size: 12px;
}
# // server.js - meu backend, sem usar npm, só com o http do node
const http = require("http");
const fs = require("fs");
const path = require("path");

// arquivo onde vai salvar os pokemons pra não sumir quando desligar
const ARQUIVO_DADOS = path.join(__dirname, "pokemons.json");

// lista inicial que o professor pediu
let pokemons = [
    { id: 1, nome: "Pikachu", tipo: "Elétrico" },
    { id: 2, nome: "Charmander", tipo: "Fogo" },
    { id: 3, nome: "Bulbasaur", tipo: "Planta" },
];

// função pra carregar o que já tava salvo no arquivo
function carregarDados() {
    if (fs.existsSync(ARQUIVO_DADOS)) {
        const conteudo = fs.readFileSync(ARQUIVO_DADOS, "utf-8");
        if (conteudo) {
            pokemons = JSON.parse(conteudo);
            return;
        }
    }
    // se não tiver arquivo, cria um com a lista inicial
    fs.writeFileSync(ARQUIVO_DADOS, JSON.stringify(pokemons, null, 2));
}

// função pra salvar toda vez que mudar alguma coisa
function salvarDados() {
    fs.writeFileSync(ARQUIVO_DADOS, JSON.stringify(pokemons, null, 2));
}

carregarDados();

// função pra mandar resposta em json
const enviarJSON = (res, statusCode, dados) => {
    res.writeHead(statusCode, { "Content-Type": "application/json" });
    res.end(JSON.stringify(dados));
};

// função pra ler o corpo da requisição (o que vem no POST)
const receberBody = (req) => {
    return new Promise((resolve, reject) => {
        let corpo = "";
        req.on("data", chunk => {
            corpo = corpo + chunk.toString();
        });
        req.on("end", () => {
            try {
                resolve(corpo ? JSON.parse(corpo) : {});
            } catch (err) {
                reject(err);
            }
        });
    });
};

const server = http.createServer(async (req, res) => {
    // isso é o CORS, senão o navegador bloqueia pq o front tá na porta 5500 e o back na 3000
    res.setHeader("Access-Control-Allow-Origin", "*");
    res.setHeader("Access-Control-Allow-Methods", "GET, POST, DELETE, OPTIONS");
    res.setHeader("Access-Control-Allow-Headers", "Content-Type");

    if (req.method === "OPTIONS") {
        res.writeHead(204);
        return res.end();
    }

    // GET - listar todos
    if (req.url === "/api/pokemons" && req.method === "GET") {
        return enviarJSON(res, 200, pokemons);
    }

    // POST - cadastrar um novo
    if (req.url === "/api/pokemons" && req.method === "POST") {
        try {
            const dados = await receberBody(req);
            const novoId = pokemons.length > 0 ? pokemons[pokemons.length - 1].id + 1 : 1;

            const novoPokemon = {
                id: novoId,
                nome: dados.nome,
                tipo: dados.tipo
            };

            pokemons.push(novoPokemon);
            salvarDados(); // salva no arquivo
            return enviarJSON(res, 201, novoPokemon);
        } catch (err) {
            return enviarJSON(res, 400, { erro: "Dados inválidos" });
        }
    }

    // DELETE - excluir pelo id, ex: /api/pokemons/2
    if (req.url.startsWith("/api/pokemons/") && req.method === "DELETE") {
        const id = parseInt(req.url.split("/")[3]);
        const index = pokemons.findIndex(p => p.id === id);

        if (index === -1) {
            return enviarJSON(res, 404, { mensagem: "Pokémon não encontrado" });
        }

        const removido = pokemons.splice(index, 1);
        salvarDados(); // salva de novo
        return enviarJSON(res, 200, { mensagem: "Pokémon deletado com sucesso", pokemon: removido[0] });
    }

    return enviarJSON(res, 404, { erro: "Rota não encontrada" });
});

server.listen(3000, () => {
    console.log("🚀 Servidor API rodando em: http://localhost:3000");
});


# api.javascript
// api.js - meu frontend
const API_URL = "http://localhost:3000/api/pokemons";

const listaPokemons = document.getElementById("listaPokemons");
const form = document.getElementById("pokemonForm");
const nomeInput = document.getElementById("nomeInput");
const tipoInput = document.getElementById("tipoInput");
const mensagem = document.getElementById("mensagem");

// função pra carregar os pokemons da API e mostrar na tela
async function carregarPokemons() {
    try {
        mensagem.innerText = "Carregando...";
        const res = await fetch(API_URL);
        const dados = await res.json();

        listaPokemons.innerHTML = "";
        mensagem.innerText = "";

        dados.forEach(function(pokemon) {
            const li = document.createElement("li");
            li.innerHTML = `<span><strong>#${pokemon.id}</strong> ${pokemon.nome} - ${pokemon.tipo}</span>`;

            // botão de excluir
            const btnExcluir = document.createElement("button");
            btnExcluir.innerText = "Excluir";
            btnExcluir.onclick = function() {
                deletarPokemon(pokemon.id);
            };

            li.appendChild(btnExcluir);
            listaPokemons.appendChild(li);
        });

    } catch (erro) {
        mensagem.innerText = "Deu erro pra carregar :( vê se o server.js tá rodando";
        console.log(erro);
    }
}

// quando enviar o formulário, faz o POST
form.addEventListener("submit", async function(e) {
    e.preventDefault(); // pra não recarregar a página

    const nome = nomeInput.value;
    const tipo = tipoInput.value;

    try {
        const res = await fetch(API_URL, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ nome: nome, tipo: tipo })
        });

        if (res.ok) {
            nomeInput.value = "";
            tipoInput.value = "";
            carregarPokemons(); // atualiza a lista sem recarregar a página toda
        }

    } catch (erro) {
        alert("Deu erro pra cadastrar");
    }
});

// função pra deletar
async function deletarPokemon(id) {
    try {
        const res = await fetch(API_URL + "/" + id, {
            method: "DELETE"
        });

        if (res.ok) {
            carregarPokemons();
        }
    } catch (erro) {
        alert("Deu erro pra excluir");
    }
}

// quando abrir a página, já carrega
carregarPokemons();

 
 
