//js
function notificar(mensagem, callback) {
    console.log("Enviando notificação...");

    // Simula tempo de entrega (3 segundos)
    setTimeout(() => {
        console.log(mensagem);  
        callback("Notificação entregue");
    }, 3000);
}

// Exemplo de uso:
notificar("Você recebeu uma nova mensagem!", function(resposta) {
    console.log(resposta);
});
