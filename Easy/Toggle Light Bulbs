/**
 * @param {number[]} bulbs
 * @return {number[]}
 */
// Problema do dia 26/12/2026
// Ideia: Verificar se um numero aparece uma quantidade pares ou impares em um array
var toggleLightBulbs = function (bulbs) {
    let lista = []
    for (i = 0; i < bulbs.length; i++) {
        const element = bulbs[i];
        lista[element] = lista[element] == element ? 0 : element
    }
    return lista.filter((i) => i !== 0).sort((a, b) => a - b)
};

function main() {
    const casos = [
        {
            bulbs[10, 30, 20, 10]
            esperado: [20, 30]
        },
       {
            bulbs[100, 100]
            esperado: []
        }
    ];

    casos.forEach(({ bulbs, esperado }, indice) => {
        const resultado = toggleLightBulbs(bulbs);

        console.log(`Caso ${indice + 1}:`);
        console.log("Entrada:", { bulbs });
        console.log("Resultado:", resultado);
        console.log("Esperado:", esperado);
    });
}

main();
