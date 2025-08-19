# Victoria-meu-projeto-
Trabalho do professor Marcel de pensamento computacional 
nav ul li a:hover {
    color: #00bcd4;
}

.banner {
    background: linear-gradient(to right, #23272a, #485563);
    padding: 60px 20px 40px 20px;
    text-align: center;
}

.banner h1 {
    font-size: 2.5rem;
    margin-bottom: 16px;
    color: #00bcd4;
    text-shadow: 2px 2px 8px #000;
}

.banner p {
    font-size: 1.3rem;
    color: #ddd;
}

main {
    max-width: 1000px;
    margin: 30px auto 70px auto;
    padding: 20px;
    background: #23272a;
    border-radius: 12px;
    box-shadow: 0 0 18px rgba(0,0,0,0.15);
}

h2 {
    color: #00bcd4;
    margin-bottom: 12px;
}

section {
    margin-bottom: 35px;
}

.cards {
    display: flex;
    gap: 28px;
    flex-wrap: wrap;
    justify-content: center;
}

.card {
    background: #2e3236;
    border-radius: 8px;
    box-shadow: 0 2px 10px #0004;
    padding: 18px;
    width: 200px;
    text-align: center;
    transition: transform 0.2s;
}

.card:hover {
    transform: translateY(-6px) scale(1.04);
}

.card img {
    width: 100px;
    height: 120px;
    object-fit: cover;
    border-radius: 7px;
    margin-bottom: 12px;
    border: 2px solid #00bcd4;
}

.card h3 {
    font-size: 1.2rem;
    color: #00bcd4;
    margin-bottom: 8px;
}

.albuns-lista {
    margin-left: 25px;
    color: #ececec;
}

form {
    display: flex;
    flex-direction: column;
    gap: 13px;
    max-width: 340px;
    margin: 0 auto;
}

form input, form textarea {
    padding: 9px;
    border-radius: 6px;
    border: none;
    background: #282c34;
    color: #fff;
    font-size: 1rem;
}

form textarea {
    resize: vertical;
    min-height: 60px;
}

form button {
    background: #00bcd4;
    color: #222;
    border: none;
    padding: 10px;
    border-radius: 6px;
    cursor: pointer;
    font-weight: bold;
    transition: background 0.2s;
}

form button:hover {
    background: #19d1e8;
}

footer {
    background: #111217;
    color: #00bcd4;
    text-align: center;
    padding: 18px 0;
    position: fixed;
    width: 100%;
    bottom: 0;
    left: 0;
}

/* Responsivo */
@media (max-width: 800px) {
    .cards {
        flex-direction: column;
        align-items: center;
    }
    main {
        margin: 15px;
    }
    header {
        flex-direction: column;
        gap: 15px;
    }
}
