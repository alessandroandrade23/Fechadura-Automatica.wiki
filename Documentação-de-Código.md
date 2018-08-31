
***
##  Introdução

Nesta página serão apresentados os modelos de documentação para os códigos usados no projeto “Fechadura Automática”.
A documentação de código será separada em: 

* Documentação do código Python da placa ESP8266-12e
* Documentação do código Android.

### Código para Python da placa ESP8266-12e

Para a documentação de código Python, será utilizado o docstrings, que são strings que devem ser colocadas como a primeira linha da definição de uma classe, método ou função com o objetivo de fornecer uma explicação sobre o funcionamento das mesmas. Para mais informações sobre docstrings acesse:

* https://www.python.org/dev/peps/pep-0257/
* https://www.pythonforbeginners.com/basics/python-docstrings/

O modelo de documentação seguirá as seguintes regras:

É necessário executar o comando help() para a visualização do Docstring correspondente, como mostrado no exemplo a seguir:

```python
>>> help(dobro)
Help on function dobro in module __main__:

dobro(x)
   Esta função retorna o dobro do número x
```

Também pode ser acessada através do atributo __ doc __ na função:

```python
 >>> print dobro.__doc__
Esta função retorna o dobro do número x
```
### Código para Android
Para documentação de código Android, será utilizado o Javadoc, que é um gerador de documentação integrado ao Android Studio. Para mais informações sobre o Javadoc acesse:

* https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html
* https://www.oracle.com/technetwork/java/javase/documentation/index-137868.html

O modelo de documentação seguirá as seguintes regras:

* A Activity deverá conter um cabeçalho, com comentários javadoc(/** */), informando o autor (@author) e uma descrição da tela, os frameworks ou bibliotecas utilizadas e os links de modelos, conforme exemplo 1;
* Os métodos utilizados deverão seguir comentários javadoc informando uma descrição, todos os parâmetros e retornos explicados. Na descrição, Explicar a lógica do método.

### Exemplo 1:

```java
/**
* @author Alessandro
*
* Esta activity exibe o histórico dos eventos da fechadura
* utiliza Swipe-to-Refresh
*
* @see Swipe-to-Refresh
* @link https://developer.android.com/training/swipe/add-swipe-interface
*/