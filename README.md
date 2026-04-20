Questão 1: Aquecimento (Conceitos Básicos)

import java.util.Scanner;

public class Questao1 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        double[] sensores = new double[5];
        double soma = 0;

        // Leitura das temperaturas
        for (int i = 0; i < sensores.length; i++) {
            System.out.print("Digite a temperatura do sensor " + (i + 1) + ": ");
            sensores[i] = scanner.nextDouble();
            soma += sensores[i];
        }

        // Exibição das temperaturas
        System.out.println("\nTemperaturas registradas:");
        for (int i = 0; i < sensores.length; i++) {
            System.out.println("Sensor " + (i + 1) + ": " + sensores[i] + "°C");
        }

        // Cálculo da média
        double media = soma / sensores.length;
        System.out.printf("\nMédia das temperaturas: %.2f°C\n", media);

        scanner.close();
    }
}


Questão 2: Elaborada (Lógica e Manipulação)

import java.util.Scanner;

public class Questao2 {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        double[] tempos = new double[8];
        double soma = 0;

        // Leitura dos tempos
        for (int i = 0; i < tempos.length; i++) {
            System.out.print("Digite o tempo da volta " + (i + 1) + " (em segundos): ");
            tempos[i] = scanner.nextDouble();
            soma += tempos[i];
        }

        double media = soma / tempos.length;

        double melhorTempo = tempos[0];
        double piorTempo = tempos[0];
        int voltasAbaixoMedia = 0;

        // Análise dos tempos
        for (int i = 0; i < tempos.length; i++) {
            if (tempos[i] < melhorTempo) {
                melhorTempo = tempos[i];
            }

            if (tempos[i] > piorTempo) {
                piorTempo = tempos[i];
            }

            if (tempos[i] < media) {
                voltasAbaixoMedia++;
            }
        }

        // Resultados
        System.out.println("\n=== Resultados ===");
        System.out.printf("Melhor tempo: %.2f segundos\n", melhorTempo);
        System.out.printf("Pior tempo: %.2f segundos\n", piorTempo);
        System.out.println("Voltas abaixo da média: " + voltasAbaixoMedia);

        // Verificação de bônus
        for (int i = 0; i < tempos.length; i++) {
            if (tempos[i] < 60) {
                System.out.println("Bônus de Performance alcançado na volta " + (i + 1));
            }
        }

        scanner.close();
    }
}
