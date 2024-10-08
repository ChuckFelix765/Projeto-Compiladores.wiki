# Exemplo de Token
```java
//Token.java
public class TokenP{
	public String tipo;
	public String lexema;

	public TokenP(String tipo, String lexema){
		this.lexema = lexema;
		this.tipo = tipo;
	}

	public String getLexema(){
		return lexema;
	}

	public String getTipo(){
		return tipo;
	}

	@Override
	public String toString(){
		return "< " + tipo + ", " + lexema + " >";
	}

}
```
# If else
```java
//Main.java
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class MainParser{
	public static void main(String[] args) throws IOException {
		List<TokenP> tokens = new ArrayList<>();
        tokens.add(new TokenP("reservada_if","if"));
        tokens.add(new TokenP("id","soma"));
        tokens.add(new TokenP("operador_condicional",">"));
        tokens.add(new TokenP("num","5"));
        tokens.add(new TokenP("reservada_then","then"));
        tokens.add(new TokenP("id","soma"));
        tokens.add(new TokenP("operador_atribuicao","="));
        tokens.add(new TokenP("num","3"));
        tokens.add(new TokenP("reservada_else","else"));
        tokens.add(new TokenP("id","soma"));
        tokens.add(new TokenP("operador_atribuicao","="));
        tokens.add(new TokenP("num","2"));
        tokens.add(new TokenP("EOF","$"));
        Parser parser = new Parser(tokens);
        parser.main();
        //List<Token> tokens = null;
		/*String data = "4.0 + 2";
		Lexer lexer = new Lexer(data);
		tokens = lexer.getTokens();
		for(Token token : tokens) {
			System.out.println(token);
		}*/
	}
}
```
```java
//Sintático if else
import java.util.List;

public class Parser {
    List<TokenP> tokens;
    TokenP token;

    public Parser(List<TokenP> tokens){
        this.tokens = tokens;
    }
    public TokenP nextToken(){
        return (tokens.size() > 0) ? tokens.remove(0) : null; //Operador ternário
    }
    private void erro(String regra){
        System.out.println("Regra: " + regra);
        System.out.println("token inválido: " + token.lexema);
        System.exit(0); //encerra o parser
    }
    
    public void main(){
        token = nextToken();
        if(ifelse()){
            if(token.tipo == "EOF"){
                System.out.println("Sintaticamente correto");
            }else{
                erro("EOF");
            }
        }else{
            erro("fim do ifelse");
        }
    }

    public boolean ifelse(){
        if(matchL("if") && condicao() && matchL("then") && expressao() && matchL("else") && expressao()){
            return true;
        }
        erro("ifelse");
        return false;
    }

    public boolean condicao(){
        if(matchT("id") && operador() && matchT("num")){
            return true;
        }
        erro("condicao");
        return false;
    }

    public boolean expressao(){
        if(matchT("id") && matchL("=") && matchT("num")){
            return true;
        }
        erro("expressao");
        return false;
    }

    public boolean operador(){
        if(matchL(">") || matchL("<") || matchL("==")){
            return true;
        }
        erro("operador");
        return false;
    }

    private boolean matchL(String lexema){
        if(token.lexema == lexema){
            token = nextToken();
            return true;
        }
        return false;
    }

    private boolean matchT(String tipo){
        if(token.tipo == tipo){
            token = nextToken();
            return true;
        }
        return false;
    }

}
```
# While
```java
//Main.java
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class MainParser2{
	public static void main(String[] args) throws IOException {
		List<TokenP> tokens = new ArrayList<>();
        tokens.add(new TokenP("reservada_while","while"));
        tokens.add(new TokenP("id","x"));
        tokens.add(new TokenP("operador_condicional",">"));
        tokens.add(new TokenP("num","5"));
        tokens.add(new TokenP("reservada_dp",":"));
        tokens.add(new TokenP("id","x"));
        tokens.add(new TokenP("operador_atribuicao","="));
        tokens.add(new TokenP("num","1"));
        tokens.add(new TokenP("EOF","$"));
        Parser2 parser = new Parser2(tokens);
        parser.main();
        //List<Token> tokens = null;
		/*String data = "4.0 + 2";
		Lexer lexer = new Lexer(data);
		tokens = lexer.getTokens();
		for(Token token : tokens) {
			System.out.println(token);
		}*/
	}
}
```
```java
//Sintático while
import java.util.List;

public class Parser2 {
    List<TokenP> tokens;
    TokenP token;

    public Parser2(List<TokenP> tokens){
        this.tokens = tokens;
    }
    public TokenP nextToken(){
        return (tokens.size() > 0) ? tokens.remove(0) : null; //Operador ternário
    }
    private void erro(String regra){
        System.out.println("Regra: " + regra);
        System.out.println("token inválido: " + token.lexema);
        System.exit(0); //encerra o parser
    }
    
    public void main(){
        token = nextToken();
        if( whilee()){
            if(token.tipo == "EOF"){
                System.out.println("Sintaticamente correto");
            }else{
                erro("EOF");
            }
        }else if(whilee()){
            if(token.tipo == "EOF"){
                System.out.println("Loopitamente correto");
            }
        }else{
            erro("fim do whilee");
        }
    }

    public boolean ifelse(){
        if(matchL("if") && condicao() && matchL("then") && expressao() && matchL("else") && expressao()){
            return true;
        }
        erro("ifelse");
        return false;
    }

    public boolean whilee(){
        if(matchL("while") && condicao() && matchL(":") && expressao()){
            return true;
        }
        erro("whilee");
        return false;
    }

    public boolean condicao(){
        if(matchT("id") && operador() && matchT("num")){
            return true;
        }
        erro("condicao");
        return false;
    }

    public boolean expressao(){
        if(matchT("id") && matchL("=") && matchT("num")){
            return true;
        }
        erro("expressao");
        return false;
    }

    public boolean operador(){
        if(matchL(">") || matchL("<") || matchL("==")){
            return true;
        }
        erro("operador");
        return false;
    }

    private boolean matchL(String lexema){
        if(token.lexema == lexema){
            token = nextToken();
            return true;
        }
        return false;
    }

    private boolean matchT(String tipo){
        if(token.tipo == tipo){
            token = nextToken();
            return true;
        }
        return false;
    }

}
```