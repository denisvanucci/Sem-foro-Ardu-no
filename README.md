# Sem-foro-Ardu-no
Projeto educacional de semáforo utilizando Arduino e Tinkercad.

// C++ code
// IDENTIFICAÇÃO DA PORTAS DE SAÍDAS - Configuração dos LEDs como saída
void setup()
{
  pinMode(10, OUTPUT);
  pinMode(11, OUTPUT);
  pinMode(12, OUTPUT);
}
// 
// INICIA O LOOP (REPETIÇÃO "PARA SEMPRE")
void loop()
{
     // FASE 1: SINAL VERDE - 4 segundos
  digitalWrite(10, HIGH);
  delay(4000); // Wait for 4000 millisecond(s)
  digitalWrite(10, LOW);
     // FASE 2: SINAL AMARELO - 2 segundos
  digitalWrite(11, HIGH);
  delay(2000); // Wait for 2000 millisecond(s)
  digitalWrite(11, LOW);
    // FASE 3: SINAL VERMELHO - 5 segundos
  digitalWrite(12, HIGH);
  delay(5000); // Wait for 5000 millisecond(s)
  digitalWrite(12, LOW);
}
