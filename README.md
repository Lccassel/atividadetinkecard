Eu fiz um sistema usando um Arduino, um LED RGB e três potenciômetros. Cada potenciômetro controla uma cor do LED: vermelho, verde e azul.
No programa em blocos, usei o “para sempre” para que o Arduino fique lendo os valores o tempo todo. Depois, eu li os pinos A0, A1 e A2, onde estão ligados os potenciômetros, e guardei esses valores nas variáveis R, G e B.
Como o Arduino lê de 0 a 1023 e o LED funciona de 0 a 255, eu usei o bloco de mapear para converter os valores.
Por fim, enviei esses valores para os pinos 9, 10 e 11, que controlam o LED RGB. Assim, ao girar os potenciômetros, as cores mudam e se misturam.
