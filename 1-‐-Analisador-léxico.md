# Main.java  
É o que executa o código principal, quem lê a expressão e transforma em tokens.
```java
//Main.java
import java.io.IOException;
import java.util.List;
import java.io.File;  // Import the File class
import java.io.FileNotFoundException;  // Import this class to handle errors
import java.util.Scanner; // Import the Scanner class to read text files

public class Main{
	public static void main(String[] args) throws IOException {
		try{
			File arq = new File("teste.txt");
			Scanner ler = new Scanner(arq);
			List<Token> tokens = null;
			String data = ler.nextLine();
			while (ler.hasNextLine()) {
				data += ler.nextLine();
				data += '\n';
			}
			ler.close();
			Lexer lexer = new Lexer(data);
			tokens = lexer.getTokens();
			for(Token token : tokens){
				System.out.println(token);
			}
			Parser parser = new Parser(tokens);
        	parser.main();
		}catch(FileNotFoundException e){
			System.out.println("Arquivo nao encontrado");
      		e.printStackTrace();
		}
	}
}
```
# Lexer.java  
O Analisador léxico.
```java
//Lexer.java
import java.text.CharacterIterator;
import java.text.StringCharacterIterator;
import java.util.ArrayList;
import java.util.List;

public class Lexer{
	
	private List<Token> tokens;
	private List<AFD> afds;
	private CharacterIterator code;

	public Lexer(String code) {
		tokens = new ArrayList<>();
		this.code = new StringCharacterIterator(code);
		afds = new ArrayList<>();
		afds.add(new MathOperator());
		afds.add(new Number());
		afds.add(new Letter());
	}	

	public void skipWhiteSpace(){
		while(code.current() == ' ' || code.current() == '\n'){
			code.next();
		}
	}

	public List<Token> getTokens(){
		boolean accepted;
		while(code.current() != CharacterIterator.DONE){
			accepted = false;
			skipWhiteSpace();
			if (code.current() == CharacterIterator.DONE) break;

			for (AFD afd : afds) {
				int pos = code.getIndex();
				Token t = afd.evaluate(code);
				if (t != null) {
					accepted = true;
					tokens.add(t);
					break;
				}else{
					code.setIndex(pos);
				}
			}
			if (accepted) continue;
			throw new RuntimeException("Error: Token not recognized: " + code.current());
		}
		tokens.add(new Token("EOF","$"));
		return tokens;
	}

}
```
# AFD.java  
Avança para o próximo caractere.  
```java
//AFD.java
import java.text.CharacterIterator;

public abstract class AFD {
	public abstract Token evaluate(CharacterIterator code);
}
```
# Token.java  
Define como o Token vai ser mostrado  
```java
//Token.java
public class Token{
	private String tipo;
	private String lexema;

	public Token(String tipo, String lexema){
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
# MathOperator.java  
Responsável pela analise dos operadores matemáticos. 
```java
//MathOperator.java
import java.text.CharacterIterator;

public class MathOperator extends AFD {
	
	@Override
	public Token evaluate (CharacterIterator code){
		switch (code.current()) {
			case '+':
				code.next();
				return new Token("PLUS","+");
			case '-':
				code.next();
				return new Token("MINUS","-");
			case '*':
				code.next();
				return new Token("MULT","*");
			case '/':
				code.next();
				return new Token("DIVI","/");
			case '%':
				code.next();
				return new Token("REST","%");
			case '(':
				code.next();
				return new Token("APAR","(");
			case ')':
				code.next();
				return new Token("FPAR",")");
			case '=':
				code.next();
				return new Token("IGL","=");

		default:
			return null;
		}
	}
}
```
# Number.java  
Responsável pela analise dos números inteiros e floats.  
```java
//Number.java
import java.text.CharacterIterator;

public class Number extends AFD {
	//Váriavel para verificar se possui algum ponto para se tornar do tipo float.
	boolean ponto = false;
	@Override

	//Verifica se o número é do tipo int ou float chamando a classe Token.
	public Token evaluate(CharacterIterator code) {
		if(Character.isDigit(code.current())) {
			String number = readNumber(code);
			if (endNumber(code) && ponto == false) {
				return new Token("INT", number);
			}else if(endNumber(code) && ponto == true){
				ponto = false;
				return new Token("FLT", number);
			}
		}
		return null;
	}

	//Verifica os digitos do número.
	private String readNumber(CharacterIterator code) {
		String number="";
		while (Character.isDigit(code.current())){
			number += code.current();
			code.next();
		}

		//Para caso haja algum ponto, ele insere o ponto no número e continua a ler os digitos do número.
		if(code.current()=='.'){
			ponto = true;
			number += ".";
			code.next();

			//Verifica os números do digito
			while (Character.isDigit(code.current())){
				number += code.current();
				code.next();
			}
		}
		return number;
	}

	//Para caso finalize com algum destes caracteres, ele aceita como uma finalização também.
	private boolean endNumber(CharacterIterator code){
		return code.current() == ' ' ||
		code.current() == '+' ||
		code.current() == '-' ||
		code.current() == '*' ||
		code.current() == '/' ||
		code.current() == '%' ||
		code.current() == '\n' ||
		code.current() == '(' ||
		code.current() == ')' ||
		code.current() == CharacterIterator.DONE;
	}
}
```
# Letter.java
Responsável pelas letras e pelas palavras reservadas(string também?).
```java
//Letter.java
import java.text.CharacterIterator;
import java.util.ArrayList;


public class Letter extends AFD {
	@Override
	public Token evaluate(CharacterIterator code) {
		//palavras reservadas
		ArrayList<String> reservadas = new ArrayList<>();
		reservadas.add("if");
		reservadas.add("else");
		//reservadas.add("else if");
		reservadas.add("for");
		reservadas.add("while");
		reservadas.add("int");
		reservadas.add("float");
		reservadas.add("String");
		reservadas.add("char");
		reservadas.add("return");
		reservadas.add("break");
		reservadas.add("continue");
		reservadas.add("boolean");
		reservadas.add("System.out.println");

		if(Character.isLetter(code.current())) {
			String letter = readLetter(code);

			if (reservadas.contains(letter)){
				return new Token("RES", letter);
			}

			else if (endLetter(code)) {
				return new Token("VAR", letter);
			}
		}
		return null;
	}
	private String readLetter(CharacterIterator code) {
		String letter="";
		while (Character.isLetter(code.current())){
			letter += code.current();
			code.next();
		}
		return letter;
	}

	private boolean endLetter(CharacterIterator code){
		return code.current() == ' ' ||
		code.current() == '+' ||
		code.current() == '-' ||
		code.current() == '*' ||
		code.current() == '/' ||
		code.current() == '%' ||
		code.current() == '\n' ||
		code.current() == '(' ||
		code.current() == ')' ||
		code.current() == CharacterIterator.DONE;
	}
}
```