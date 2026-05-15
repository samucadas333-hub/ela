export default function SitePessoaEstranha() {
  const coisasEstranhas = [
    "Responde 'kkkk' depois de 3 dias",
    "Some do nada e volta como se nada tivesse acontecido",
    "Manda áudio de 0,5 segundos",
    "Fala 'tenho que te contar uma coisa' e nunca conta",
    "Fica online e não responde",
    "Manda figurinha em momentos totalmente aleatórios",
    "Consegue mudar de assunto em 0,2 segundos",
  ];

  return (
    <div className="min-h-screen bg-black text-white flex flex-col items-center justify-center p-6">
      <div className="max-w-4xl w-full bg-zinc-900 rounded-3xl shadow-2xl p-8 border border-zinc-700">
        <h1 className="text-5xl font-bold text-center mb-4">
          O QUÃO ESTRANHA É ESSA PESSOA?
        </h1>

        <p className="text-center text-zinc-300 text-lg mb-8">
          Uma análise extremamente científica da pessoa com quem eu converso.
        </p>

        <div className="grid md:grid-cols-2 gap-6">
          <div className="bg-zinc-800 p-6 rounded-2xl">
            <h2 className="text-2xl font-semibold mb-4">
              Nível de Estranheza
            </h2>

            <div className="w-full bg-zinc-700 rounded-full h-8 overflow-hidden">
              <div className="bg-red-500 h-8 w-[97%] flex items-center justify-center font-bold">
                97%
              </div>
            </div>

            <p className="mt-4 text-zinc-300">
              Resultado preocupante. Estudos mostram que essa pessoa provavelmente
              escuta música triste olhando pela janela.
            </p>
          </div>

          <div className="bg-zinc-800 p-6 rounded-2xl">
            <h2 className="text-2xl font-semibold mb-4">
              Características Detectadas
            </h2>

            <ul className="space-y-3">
              {coisasEstranhas.map((item, index) => (
                <li
                  key={index}
                  className="bg-zinc-700 rounded-xl p-3 text-zinc-200"
                >
                  {item}
                </li>
              ))}
            </ul>
          </div>
        </div>

        <div className="mt-8 bg-gradient-to-r from-red-500 to-pink-500 rounded-2xl p-6 text-center">
          <h2 className="text-3xl font-bold mb-2">
            Diagnóstico Final
          </h2>

          <p className="text-lg">
            Essa pessoa definitivamente não é nor
