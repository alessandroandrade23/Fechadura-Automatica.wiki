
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
