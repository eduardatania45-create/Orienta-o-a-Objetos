
package Biblioteca;

import java.util.Scanner;
import java.util.ArrayList;

public class SistemaBiblioteca {

    public static void main(String[] args) {

        Scanner entrada = new Scanner(System.in);
        ArrayList<Livro> livros = CatalogoLivros.carregarLivros();

        int tentativas = 0;
        boolean acessoPermitido = false;

        String usuarioCorreto = "admin";
        String senhaCorreta = "1234";

        while (tentativas < 3 && acessoPermitido == false) {

            System.out.println("================================");
            System.out.println("       SISTEMA DE BIBLIOTECA");
            System.out.println("================================");

            System.out.print("Digite o usuario: ");
            String usuario = entrada.nextLine();

            System.out.print("Digite a senha: ");
            String senha = entrada.nextLine();

            if (usuario.equals(usuarioCorreto) && senha.equals(senhaCorreta)) {

                acessoPermitido = true;

                System.out.println("\nLogin realizado com sucesso!");

            } else {

                tentativas++;

                System.out.println("\nUsuario ou senha incorretos!");
                System.out.println("Tentativas restantes: " + (3 - tentativas));

            }
        }

        if (acessoPermitido == false) {

            System.out.println("\nACESSO BLOQUEADO!");
            System.out.println("Numero maximo de tentativas atingido.");

        } else {

            int opcao = 0;

            while (opcao != 4) {

                System.out.println("\n================================");
                System.out.println("       SISTEMA DE BIBLIOTECA");
                System.out.println("================================");

                System.out.println("1 - Cadastrar Livro");
                System.out.println("2 - Consultar Livro");
                System.out.println("3 - Relatorio de Livros");
                System.out.println("4 - Sair");

                System.out.print("\nEscolha uma opcao: ");
                opcao = entrada.nextInt();
                entrada.nextLine();

                switch (opcao) {


case 1:

    System.out.println("\n=== CADASTRO DE LIVROS ===");

    System.out.print("Digite o codigo do livro: ");
    int codigo = entrada.nextInt();
    entrada.nextLine();

    System.out.print("Digite o titulo do livro: ");
    String titulo = entrada.nextLine();

    System.out.print("Digite o autor do livro: ");
    String autor = entrada.nextLine();

    System.out.print("Digite a categoria do livro: ");
    String categoria = entrada.nextLine();

    Livro novoLivro = new Livro(codigo, titulo, autor, categoria);

    livros.add(novoLivro);

    System.out.println("\nLivro cadastrado com sucesso!");

    break;


case 2:

    System.out.println("\n=== CONSULTAR LIVRO ===");

    System.out.print("Digite o codigo do livro: ");
    int codigoBusca = entrada.nextInt();
    entrada.nextLine();

    boolean encontrado = false;

    for (Livro livro : livros) {

        if (livro.getCodigo() == codigoBusca) {

            System.out.println("\nLivro encontrado!");
            System.out.println("Codigo: " + livro.getCodigo());
            System.out.println("Titulo: " + livro.getTitulo());
            System.out.println("Autor: " + livro.getAutor());
            System.out.println("Categoria: " + livro.getCategoria());

            encontrado = true;
            break;
        }
    }

    if (encontrado == false) {

        System.out.println("\nNenhum livro encontrado!");

    }

    break;



case 3:

    System.out.println("\n=== RELATORIO DE LIVROS ===");

    if (livros.isEmpty()) {

        System.out.println("Nenhum livro cadastrado.");

    } else {

        for (Livro livro : livros) {

            System.out.println("\n------------------------");
            System.out.println("Codigo: " + livro.getCodigo());
            System.out.println("Titulo: " + livro.getTitulo());
            System.out.println("Autor: " + livro.getAutor());
            System.out.println("Categoria: " + livro.getCategoria());

        }

        System.out.println("\n------------------------");
        System.out.println("Total de livros cadastrados: " + livros.size());

    }

    break;


                    case 4:
                        System.out.println("Sistema encerrado. Ate a proxima!");
                        break;

                    default:
                        System.out.println("Opcao invalida! Tente novamente.");
                        break;

                }
            }
        }

        entrada.close();

    }
}
