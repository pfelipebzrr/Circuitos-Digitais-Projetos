# GUESS THE NUMBER EXTREME VERSION!

## Sobre o projeto

Este projeto consiste em desenvolver um jogo de **Guess the Number (Adivinhe o número)** utilizando o Logisim. O circuito foi desenvolvido com o objetivo de aplicar conceitos de lógica digital vistos durante a disciplina, como registradores, contadores, comparadores, multiplexadores, somadores e circuitos combinacionais. Mesmo utilizando todos esses recursos, buscamos manter a interface do jogo visualmente **limpa e intuitiva**, permitindo que qualquer pessoa consiga jogar sem precisar ter conhecimento prévio sobre o funcionamento do Logisim.

## Observações
- Em alguns casos, o botão INICIAR precisa ser pressionado por um pouco mais de tempo para que as configurações iniciais sejam aplicadas corretamente.
- As dicas apresentadas no painel central correspondem à última jogada confirmada, e não necessariamente ao jogador que está atualmente em seu turno.
- Os botões C.A e C.B são utilizados para confirmar a jogada dos jogadores A e B, respectivamente. Após a confirmação, o turno é passado para o outro jogador.
- A partida só é encerrada quando os cronômetros de ambos os jogadores chegam a zero. Nesse momento, os placares são comparados para determinar o vencedor ou indicar um empate.

## Objetivo do jogo

Dois jogadores, **A e B**, terão como objetivo descobrir duas coordenadas secretas, **X e Y**, geradas aleatoriamente pelo circuito.

No início da partida, o circuito gera aleatoriamente os valores de **X secreto** e **Y secreto**. Durante seu turno, o jogador pode selecionar valores para X e Y e confirmar seu palpite.

Após a confirmação, o circuito fornece algumas informações que auxiliam o jogador a chegar à resposta correta:

- se o valor de X está correto;
- se o valor de Y está correto;
- se a soma X + Y está correta;
- uma indicação de temperatura baseada na distância entre o palpite e os valores secretos.

Quando X e Y são descobertos corretamente, o jogador recebe **1 ponto** e um novo par de valores secretos é gerado.

## Circuitos e lógicas aplicadas:

## Circuito Somador e Diferença

Os circuitos **Somador** e **Diferença** foram desenvolvidos com o objetivo de facilitar a aplicação de operações matemáticas em outras partes do projeto. Por esse motivo, possuem uma estrutura relativamente simples, funcionando principalmente como circuitos auxiliares.

A utilização desses subcircuitos permite **reaproveitar a mesma lógica em diferentes partes do jogo**, evitando montagens muito extensas e contribuindo para uma melhor organização do circuito principal.

## Circuito Cronômetro

O circuito do Cronômetro foi dividido em duas partes funcionais e uma parte lógica. A parte lógica tem apenas o objetivo de facilitar a compreensão do circuito no momento de sua aplicação.

A primeira parte funcional foi desenvolvida para que o cronômetro funcione especificamente como um timer, realizando uma contagem regressiva em vez de contabilizar o tempo decorrido. Essa parte é responsável por toda a lógica de contagem, desde a unidade de segundos até a dezena de minutos.

Nela, podemos observar a utilização de diversos comparadores, multiplexadores e portas lógicas, necessários para garantir o funcionamento correto da contagem regressiva. Os multiplexadores são utilizados principalmente para selecionar entre o valor resultante da contagem e os valores necessários durante as transições entre os dígitos. Já os comparadores e as portas lógicas identificam situações específicas, como o momento em que determinado dígito chega a zero.

Dessa forma, o circuito consegue realizar corretamente transições como de 01:00 para 00:59, ajustando os diferentes dígitos de maneira coordenada.

Além da contagem, o circuito possui um sinal de fim, que é ativado quando todos os dígitos chegam a zero. Esse sinal é utilizado posteriormente pelo circuito principal para identificar quando o tempo de um jogador terminou.

Já o circuito Cronômetro_Final foi desenvolvido com o objetivo de organizar a lógica construída anteriormente e apresentá-la de maneira mais limpa e simples de utilizar, facilitando principalmente sua aplicação no circuito main. Dessa forma, grande parte da complexidade interna do cronômetro fica concentrada em um único subcircuito, deixando apenas as entradas e saídas necessárias para sua utilização.

Além da organização do layout, foram adicionados controles responsáveis por iniciar e pausar a contagem de acordo com o turno de cada jogador. Assim, quando um jogador conclui sua jogada e ocorre a troca de turno, seu cronômetro é pausado enquanto o cronômetro do próximo jogador passa a realizar a contagem regressiva. Isso permite que cada jogador utilize apenas o seu próprio tempo durante a partida.

Outro ponto importante desse circuito foi a implementação do modo de configuração, utilizado antes do início do jogo. Durante essa etapa, é possível definir individualmente o tempo disponível para cada jogador. Após o início da partida, a configuração é encerrada e os valores definidos passam a ser utilizados pelos respectivos cronômetros.

O circuito também mantém o sinal de fim desenvolvido anteriormente, permitindo informar ao circuito principal quando o tempo disponível chegou a zero. Com isso, o Cronômetro_Final funciona como uma camada de integração entre a lógica interna do timer e o restante do jogo, reunindo em um único módulo a configuração inicial, controle da contagem, pausa por turno e identificação do fim do tempo.

## Circuitos Palpites e Chute

O circuito Palpite, desenvolvido de forma independente para os jogadores A e B, foi separado dessa maneira para facilitar sua organização e, posteriormente, sua aplicação no circuito principal.

Esse circuito é responsável principalmente pela interação do jogador com os valores utilizados em seu palpite. Sua lógica interna não é tão complexa quanto a de outros módulos do projeto, pois o principal objetivo foi oferecer uma maneira mais simples e visualmente intuitiva de realizar as tentativas, evitando que o jogador precise interagir diretamente com a parte interna do circuito.

Por meio dos controles disponíveis na interface, cada jogador consegue alterar e visualizar os valores de seu palpite antes de confirmá-lo. Dessa forma, toda a manipulação necessária ocorre através de botões e displays, deixando a parte mais complexa da lógica escondida do usuário.

A separação entre Palpite_A e Palpite_B também permite que cada jogador possua seus próprios valores e controles, evitando que as alterações realizadas por um interfiram diretamente no palpite do outro.

Por fim, o circuito funciona como uma ponte entre a interface e a lógica interna do jogo: ele recebe as ações realizadas pelo jogador, controla os valores escolhidos e os encaminha para os demais circuitos responsáveis por processar e verificar a tentativa.

Já o circuito Chute é responsável por reunir e selecionar os valores escolhidos pelos jogadores. Como o jogo possui dois participantes, o circuito precisa identificar qual jogador está em seu turno e, consequentemente, qual palpite deverá ser considerado pela lógica principal naquele momento.

Para realizar essa seleção, o circuito utiliza dois multiplexadores, um responsável pela coordenada X e outro pela coordenada Y. A partir do sinal que representa o turno atual, os multiplexadores selecionam os valores correspondentes ao jogador ativo e os encaminham para as saídas do circuito.

Dessa forma, os palpites dos jogadores A e B podem permanecer armazenados separadamente, enquanto o restante do projeto recebe apenas um par de valores, X e Y, correspondente ao jogador da vez. Isso simplifica as conexões com os demais circuitos e evita a necessidade de repetir a lógica de seleção em diferentes partes do projeto.

Além disso, o circuito também contribui para a pré-visualização do palpite na interface principal, permitindo que os valores selecionados sejam exibidos antes da confirmação da jogada.

Por fim, o circuito Chute funciona como um intermediador entre os circuitos de Palpite A/B e a lógica responsável por verificar a tentativa, garantindo que apenas as coordenadas do jogador correspondente ao turno atual sejam utilizadas pelo jogo.

## Circuito GTN_X

O circuito GTN_X é um dos principais sistemas do projeto, pois concentra grande parte da lógica responsável pelo objetivo central do jogo. É nele que são geradas as coordenadas secretas que os jogadores deverão descobrir e onde os palpites realizados são processados para fornecer as informações necessárias durante a partida.

Além de verificar se o jogador encontrou as coordenadas corretas, o circuito também é responsável por gerar grande parte do feedback visual do jogo, indicando o quanto o palpite realizado está próximo da resposta. Dessa forma, o GTN_X funciona como uma ligação entre os valores escolhidos pelo jogador e os elementos visuais apresentados na interface principal.

Entre as principais funções desenvolvidas nesse circuito estão:

- Geração das coordenadas aleatórias: gera os valores secretos de X e Y que deverão ser descobertos durante a partida;
- Comparação do palpite: compara as coordenadas escolhidas pelo jogador com os valores secretos gerados;
- Identificação individual das coordenadas: verifica separadamente se X ou Y estão corretos, permitindo fornecer dicas mais específicas ao jogador;
- Verificação da soma: compara a soma das coordenadas do palpite com a soma das coordenadas secretas, oferecendo mais uma informação para auxiliar na descoberta;
- Cálculo da diferença: calcula a diferença absoluta entre o valor escolhido e o valor secreto de cada coordenada;
- Cálculo da distância: utiliza as diferenças de X e Y para determinar o quanto o palpite está distante das coordenadas corretas;
- Sistema de temperatura: classifica a distância encontrada em níveis como Muito Quente, Quente, Morno e Frio, que posteriormente são representados visualmente por LEDs;
- Registro das informações: registra os resultados a cada confirmação de chute, permitindo que as dicas permaneçam disponíveis para orientar as próximas tentativas;
- Sistema de pontuação: identifica quando as duas coordenadas foram descobertas corretamente e gera o sinal utilizado para adicionar um ponto ao jogador;
- Geração de um novo objetivo: após um acerto, novas coordenadas secretas são geradas, permitindo que os jogadores continuem pontuando durante a partida.

Por concentrar essas diferentes funções, o GTN_X pode ser considerado o núcleo da lógica do "Guess the Number". Enquanto outros circuitos são responsáveis pelo tempo, turnos, entrada dos palpites e organização da interface, este circuito é responsável por processar a tentativa e determinar o resultado apresentado ao jogador.

## Circuito Main

O circuito Main é responsável por integrar todos os subcircuitos desenvolvidos durante o projeto e apresentar a interface final do jogo. Nele estão reunidos os controles dos jogadores, cronômetros, displays, placares e LEDs responsáveis por apresentar as informações da partida.

A maior parte das operações mais complexas foi mantida dentro dos respectivos subcircuitos, permitindo que o Main tivesse uma estrutura mais organizada e voltada principalmente para a integração entre os diferentes sistemas.

É também no Main que são realizadas algumas das verificações finais da partida, como o controle da pontuação, identificação do fim do tempo e comparação dos placares. Quando os cronômetros dos dois jogadores chegam a zero, os pontos são comparados para determinar a vitória do Jogador A, do Jogador B ou um empate.

Dessa forma, o Main funciona como o ponto de encontro de toda a lógica desenvolvida anteriormente e, ao mesmo tempo, como a interface utilizada pelos jogadores durante a partida.
