# Projeto-AV2
-Atividade 1-
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;
import java.util.Scanner;

public class TabuadaArquivo {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite um número: ");
        int num = scanner.nextInt();

        String nomeArquivo = "tabuada_" + num + ".txt";

        try (BufferedWriter writer = new BufferedWriter(new FileWriter(nomeArquivo))) {
            for (int i = 1; i <= 10; i++) {
                String linha = num + " x " + i + " = " + (num * i);
                writer.write(linha);
                writer.newLine();
            }
            System.out.println("Tabuada armazenada em " + nomeArquivo);
        } catch (IOException e) {
            System.out.println("Erro ao escrever no arquivo.");
        }

        scanner.close();
    }
}

-atividade 2-
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.util.Scanner;

public class LerTabuadaArquivo {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite um número: ");
        int num = scanner.nextInt();

        String nomeArquivo = "tabuada_" + num + ".txt";

        try (BufferedReader reader = new BufferedReader(new FileReader(nomeArquivo))) {
            String linha;
            while ((linha = reader.readLine()) != null) {
                System.out.println(linha);
            }
        } catch (IOException e) {
            System.out.println("Arquivo " + nomeArquivo + " não existe.");
        }

        scanner.close();
    }
}
-Atividade 3-
public class Contatinho {
    private String nome;
    private String email;
    private String telefone;
    private String categoria;

    public Contatinho(String nome, String email, String telefone, String categoria) {
        this.nome = nome;
        this.email = email;
        this.telefone = telefone;
        this.categoria = categoria;
    }

    // Getters e setters
    public String getNome() {
        return nome;
    }

    public String getEmail() {
        return email;
    }

    public String getTelefone() {
        return telefone;
    }

    public String getCategoria() {
        return categoria;
    }

    @Override
    public String toString() {
        // Formato para salvar: nome#email#telefone#categoria
        return nome + "#" + email + "#" + telefone + "#" + categoria;
    }
}

import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;

public class Agenda {
    private List<Contatinho> listaContatinhos;

    public Agenda() {
        listaContatinhos = new ArrayList<>();
    }

    public void addContatinho(Contatinho contatinho) {
        listaContatinhos.add(contatinho);
    }

    public void ordenarLista() {
        Collections.sort(listaContatinhos, Comparator.comparing(Contatinho::getNome));
    }

    public void salvarLista(String nomeArquivo) {
        ordenarLista();
        try (BufferedWriter bw = new BufferedWriter(new FileWriter(nomeArquivo))) {
            for (Contatinho c : listaContatinhos) {
                bw.write(c.toString());
                bw.newLine();
            }
            System.out.println("Lista salva no arquivo " + nomeArquivo);
        } catch (IOException e) {
            System.out.println("Erro ao salvar o arquivo: " + e.getMessage());
        }
    }
}

-Atividade 4-
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;

public class AgendaUtils {

    public static Contatinho lerContatinhoPorNome(String nomeArquivo, String nomeContatinho) {
        try (BufferedReader br = new BufferedReader(new FileReader(nomeArquivo))) {
            String linha;
            while ((linha = br.readLine()) != null) {
                String[] dados = linha.split("#");
                if (dados.length == 4) {
                    String nome = dados[0];
                    String email = dados[1];
                    String telefone = dados[2];
                    String categoria = dados[3];
                    if (nome.equalsIgnoreCase(nomeContatinho)) {
                        return new Contatinho(nome, email, telefone, categoria);
                    }
                }
            }
        } catch (IOException e) {
            System.out.println("Erro ao ler o arquivo: " + e.getMessage());
        }
        return null; // Contatinho não encontrado
    }
}
