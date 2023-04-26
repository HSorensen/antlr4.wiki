# Fork of antlr4 wiki!

Features added with this particular fork

- Embedding of Source into the lexer stream
- Persistence of parse tree for quickly reuse

## Embedding 

This fork is an attempt to solve inclusion of source into the scanning step using ANTLR natively. Currently Java and C++ are supported runtime targets.

### Embedding Source Support: Background

Analyzing grammars for programming languages like **C**, **PL/I** or **COBOL** requires support for handling inclusion of source into the scanning stream. C uses `#include`, PL/I uses `%INCLUDE` and COBOL uses `COPY`.
ANTLR does not support pulling additional source into its lexer scan directly; but it can be achieved by expanding the source code before invoking ANTLR. This fork is adding new grammar lexer actions to address the inclusion of source code as part of the lexer grammar itself. 

### Include Source Support: How does it work

Two new lexer grammar actions has been defined:

* setEmbedName( name )
  This will store the name of the file to embed into the lexer stream.
* setEmbedReady( )
  This will instruct the lexer to continue scanning for tokens from the filename identified by setEmbedName.


Sample lexer grammar:

```antlr
    lexer grammar L;
    I : 'A'..'Z' ;
    CP: '#' ('0'|'1') { setEmbedName(getText()); setEmbedReady(); skip(); };
    WS: (' '|'\n') -> skip ;
```

Sample source to scan `"A B C D #0 N O P"`, when `#0` is read the grammar action `setEmbedName` is invoked with the parameter `"#0"`. When `setEmbedReady` is invoked it instructs the lexer to scan for the next set of tokens from the `setEmbedName`.

Now imagine two files named `#0` and `#1` with content: `#0:"E F G #1 L M"` and `#1:"H I J K"`. 

Using ANTLR to retrieve all the tokens would give:

- [@0,0:0=`'A'`,<1>,1:0] <== offset zero from original file
- [@1,2:2=`'B'`,<1>,1:2] <== original file
- [@2,4:4=`'C'`,<1>,1:4] <== original file
- [@3,6:6=`'D'`,<1>,1:6] <== original file
- [@4,0:0=`'E'`,<1>,1:0] <== offset zero from file `#0`
- [@5,2:2=`'F'`,<1>,1:2] <== File `#0`
- [@6,4:4=`'G'`,<1>,1:4] <== File `#0`
- [@7,0:0=`'H'`,<1>,1:0] <== offset zero from file `#1`
- [@8,2:2=`'I'`,<1>,1:2] <== File `#1`
- [@9,4:4=`'J'`,<1>,1:4] <== File `#1`
- [@10,6:6=`'K'`,<1>,1:6] <== File `#1`
- [@11,9:9=`'L'`,<1>,1:9] <== File `#0`
- [@12,11:11=`'M'`,<1>,1:11] <== File `#0`
- [@13,11:11=`'N'`,<1>,1:11] <== original file
- [@14,13:13=`'O'`,<1>,1:13] <== original file
- [@15,15:15=`'P'`,<1>,1:15] <== original file
- [@16,16:15=`'<EOF>'`,<-1>,1:16] <== original file `DONE`

Sample program:
```java
    L lex = new L(input);
    CommonTokenStream tokens = new CommonTokenStream(lex);
    tokens.fill();
    for (Token t : tokens.getTokens()) {
        System.out.print(t);
        // Show filename where token originates from
        if (t instanceof CommonToken) { System.out.print(","+((CommonToken)t).getInputStream().getSourceName()); }
        System.out.println("");
    }
```

TODO: Add page with complete Java and C++ examples

### Embed Source Support: Implementation considerations
Looking at the richness of the ANTLR implementation it can be daunting to try to locate a safe spot where the Lexer can be taught to read the next set of tokens from a new file, and once the new file is completely read, continue reading from the original file as if nothing had happened. Examining at how ANTLR reads the whole file into a buffer makes things a bit easier and it should reduce any side effects the IO system might have on a solution. Another consideration is to avoid interference with the decision making part of ANTLR. These considerations led to the `Lexer.nextToken()` method as I figured all the necessary decisions and actions needed on the current token most be completed and the Lexer is ready to receive next token. 

TODO: Page with detailed implementation for Java and C++

## Serializable Parse Tree

When looking into serializing the ParseTree and only 7 classes needed to implement the Serializable interface:
```java
public class RuleContext implements RuleNode, Serializable { }
public class TerminalNodeImpl implements TerminalNode, Serializable { }
public abstract class ATNSimulator implements Serializable { }
public abstract class Lexer extends Recognizer<Integer, LexerATNSimulator> implements TokenSource, Serializable { }
public class CommonTokenFactory implements TokenFactory<CommonToken>, Serializable { }
public interface CharStream extends IntStream, Serializable { }
public class IntegerList implements Serializable { }
```
~~`public class ANTLRInputStream implements CharStream, Serializable { } (Deprecated)`~~

With these changes it becomes straight forward to store the parse tree:
```java
        parser.setBuildParseTree(true);
        ParseTree tree = parser.program();
        OutputStream outputStream = new FileOutputStream("program.parsetree");
        ObjectOutputStream objectOutputStream = new ObjectOutputStream(outputStream);
        objectOutputStream.writeObject(tree);
        objectOutputStream.close();
```

and retrieving the parse tree
```java
        InputStream inputStream = new FileInputStream("program.parsetree");
        ObjectInputStream objectInputStream = new ObjectInputStream(inputStream);
        ParseTree tree=(ParseTree) objectInputStream.readObject();
        objectInputStream.close();
```

Using the [Apache Commons Compression](http://commons.apache.org/proper/commons-compress) routines can yield really good compression ratio of 90%.
Write compressed parse tree
```java
        parser.setBuildParseTree(true);
        ParseTree tree = parser.program();
        OutputStream xzOutputStream = new FileOutputStream("program.parsetree.xz");
        CompressorOutputStream xzOut = new CompressorStreamFactory().createCompressorOutputStream(CompressorStreamFactory.XZ, xzOutputStream);
        ObjectOutputStream xzObjectOutputStream = new ObjectOutputStream(xzOut);
        xzObjectOutputStream.writeObject(tree);
        xzObjectOutputStream.close();
```

and retrieve a compressed parse tree
```java
        InputStream inputStream = new FileInputStream("program.parsetree.xz");
        CompressorInputStream input = new CompressorStreamFactory().createCompressorInputStream(CompressorStreamFactory.XZ, inputStream);
        ObjectInputStream objectInputStream = new ObjectInputStream(input);
        ParseTree tree=(ParseTree) objectInputStream.readObject();
        objectInputStream.close();
```


### Some background:
When running several static source code analysis using many different tree visitors and tree walkers, some of the analysis if done in foreground other in background.
For languages that supports inclusion of source files it is common to have literally 100's of files that all need to be parsed together, with the serialized parse-tree there is just one file to maintain. Alternatively to serializing the parse tree all these files has to be maintained together and recreate the parse tree every time it is needed.

This feature probably make most sense for the use case to support inclusion of source code see [ANTLR fork](https://github.com/HSorensen/antlr4/tree/lexerinclude) or [commit ddf9a331](https://github.com/HSorensen/antlr4/commit/ddf9a3311379870f01122fa1a850c329a5bdca34)

### Sample serialization with large parse tree
When reusing a parse tree it can be significant faster to use the serialized parse tree instead of recreating the parse tree from the source code:
- Creating the parse tree: 31s
- Compressed parse tree (2.3mb) write 21s / read 2s
- Uncompressed parse tree (25.6mb) write 88s / read 22s

### Other features in this fork
TODO: Page with other features of the fork.