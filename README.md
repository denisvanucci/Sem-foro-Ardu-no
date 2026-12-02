Projeto: Semáforo com Arduino

1. Descrição do projeto

Este projeto consiste na construção de um semáforo utilizando uma placa Arduino Uno, uma protoboard e três LEDs (vermelho, amarelo e verde).

O objetivo é simular o funcionamento de um semáforo de trânsito, controlando automaticamente a iluminação dos LEDs por meio de programação.

2. Componentes utilizados

1 Arduino Uno;

1 protoboard;

1 LED vermelho;

1 LED amarelo;

1 LED verde;

3 resistores de 220 Ω;

Fios de conexão.

3. Ligações e funcionamento

Os LEDs foram conectados às seguintes portas digitais do Arduino:

LED

Pino digital

Vermelho

12

Amarelo

11

Verde

10

Cada LED possui um resistor de 220 Ω ligado em série, com retorno ao GND do Arduino.

A sequência de funcionamento é:

Verde: 4 segundos;

Amarelo: 2 segundos;

Vermelho: 5 segundos.

O ciclo é repetido continuamente.

4. Circuito no Tinkercad

Link do projeto: (https://www.tinkercad.com/things/4zHLy9zLnEG-semaforo/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard%2Fdesigns%2Fall&sharecode=PqJXZb79bQCQuiIR_4ZM9Z4kCNhFZnAz5SBMhdeyKeI)

Captura do circuito
<img width="1698" height="837" alt="image" src="https://github.com/user-attachments/assets/bd11c60b-9a9f-4f6c-a218-fbfcce5d0106" />


5. Uso na escola

O projeto pode ser utilizado como atividade prática de introdução à robótica, programação e eletrônica.

Por meio da montagem e programação do semáforo, os estudantes podem compreender o funcionamento de saídas digitais, a utilização de LEDs e resistores, a sequência lógica de comandos e o controle de tempo na programação.

A atividade também possibilita trabalhar o raciocínio lógico, a resolução de problemas, a criatividade e o trabalho colaborativo.

A atividade também proporciona uma atuação em conjunto com os alunos e professores da educação especial, para avançar no projeto e introduzir botões de acionamento do semáforo para pessoas com necessidades especiais e outro não.

6. Versionamento

O desenvolvimento do projeto foi registrado no GitHub por meio de commits, permitindo acompanhar as alterações realizadas no código e comparar diferentes versões.

Versão 1: implementação do semáforo básico.

Versão 2: inclusão de comentários explicativos e melhoria da organização do código.

link GITHUB: https://github.com/denisvanucci/Sem-foro-Ardu-no/edit/main/README.md

7. Licença

Este projeto está disponibilizado sob a licença MIT.
