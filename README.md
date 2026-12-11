# Serious-Game-Criptografia---Opera-o-Enigma
Documento de Design de Jogo

Diego Viana Pereira de Araújo e
Bernado Penelva de Albuquerque

1. Identidade do Jogo
Título: Operação Enigma — Defesa Aérea 1941
Conceito Geral:
Ambientação: Segunda Guerra Mundial (1941), inspirado no filme O Jogo
da Imitação (Alan Turing), adaptado para uma experiência rápida e
acessível.
Premissa: Interceptar e decifrar mensagens inimigas antes que o tempo
acabe para assumir o controle de bombas voadoras e redirecioná-las para
zonas seguras.
2. Definições Gerais
Gênero: Serious Game de Puzzle Lógico e Decodificação com elementos de
Narrativa Histórica.
Plataforma: Computador (Navegador Web — HTML5, CSS3 e JavaScript).
Quantidade de níveis: 9 missões progressivas.
Quantidade de inimigos: 5 países atacantes com níveis tecnológicos
crescentes (Hungria, Itália, União Soviética, Alemanha e Japão).
Público-alvo: Jovens adultos.
Puzzles: Descobrir a chave de deslocamento k (0-25) e aplicar a decifragem
da Cifra de César (D(y) = (y - k) mod 26).
3. Narrativa e Protagonista

Documento de Design de Jogo (GDD) — Operação Enigma 1

Personagem: Criptoanalista recrutado para a unidade de defesa eletrônica e
sala de rádio aliada.
Motivação Pessoal: Além do dever militar de proteger estações estratégicas
de radar, sua família vive em Coventry, na zona de alcance dos bombardeios
— culminando em um dilema moral na missão final entre salvar o radar aliado
ou a cidade da família.
4. Descrição da Mecânica
Mecânica Principal (Gameplay):

O Desafio: O jogador intercepta uma transmissão de rádio com palavras-
chave criptografadas cercadas por texto em claro (que serve de âncora

contextual).
Método de Resolução: Utilizar a Mesa de Decodificação para testar
deslocamentos k na Cifra de César, analisar o cálculo modular e digitar as
palavras originais antes do impacto.
Pressão de Tempo: Cada missão conta com um cronômetro curto (de 2 a
3 minutos) representando o tempo até a bomba atingir o alvo.
Reprogramação no Ar: Ao quebrar a chave inicial, o jogador assume o
controle do artefato; porém, nações com maior tecnologia detectam a
invasão, recuperam o sinal em pleno voo e trocam a chave k, exigindo
uma nova quebra de cifra no tempo restante.
Os 5 Países (Progressão de Inimigos):
1. Hungria (Missões 1 a 3): Tecnologia básica — não reprograma a bomba
no ar (foco no aprendizado da Cifra de César).
2. Itália (Missões 4 a 6): Tecnologia média — realiza 1 reprogramação no
meio do trajeto, trocando a chave k uma vez.
3. União Soviética (Missão 7): Tecnologia alta — realiza 1 reprogramação
relâmpago com pouco tempo adicional.
4. Alemanha (Missão 8): Tecnologia muito alta — combina reprogramação
com interferência eletromagnética (?) que oculta caracteres.

Documento de Design de Jogo (GDD) — Operação Enigma 2

5. Japão (Missão 9 — Chefe Final): Tecnologia máxima — apresenta
dilema moral (escolher entre defender o radar aliado ou Coventry) e
executa 2 reprogramações seguidas no mesmo voo.
Sistema de Dicas: Ao solicitar uma dica, o jogador perde 15 segundos do
cronômetro e elimina 4 chaves incorretas do mapa de possibilidades (0 a 25),
reduzindo o espaço de busca sem entregar a resposta direta.
Curva de Dificuldade:
Chave explicita
Chave oculta
Mudança de chave durante a mesma fase
Menos tempo para achar as chaves conforme o país.
As proprias frases tem partes omitidas
5. Características, Arte, Áudio e Controles
Características Visuais: Painel militar 2D, radar animado indicando a
aproximação do missel em tempo real e tabela com rotações na cifra de César
Arte: 2D estilizada em interface de console militar da Segunda Guerra
Mundial.
Música / Trilha Sonora:
Tensão (em loop nas missões): Tensions Run High.
Feedback sonoro: Faixas específicas de vitória e derrota feitos
sintetizados com o próprio código.
Interface / Controles: Mouse (ajuste do deslocamento k, clique nas
chaves/letras para inspeção e botões de comando) + Teclado alfabético
(digitação das palavras decifradas e envio via “enter”).

Feedbacks:
Benicio (irmão de Bernardo): O jogo é pouco interativo, poderia ter um manual ou algo assim, qualquer coisa pra explicar antes o'que é pra fazer antes de começar ele, além disso poderia haver mais artes para deixar o jogo mais bonito. mas fora a isso em quesitos de mecânica é um jogo que pode ser bastante divertido para ensinar alguém sobre a criptografia só precisa parecer mais amigável. 

