# Welcome to the DeOlhoNoENADE wiki!

## Documento de folha de estilo e design:

Técnicas de Programação
Grupo 4
Documento de estilo e design

1) Nomes:
- Todas as variáveis devem ter seus nomes em inglês;
- Todas as branches, commits e issues devem ser escritos em inglês;
- Os nomes de variáveis devem ser escritos na regra “mixedCase”, com nomes significativos:
  1. float thisIsAVariable;
- Os nomes de funções devem ser escritos na regra “mixedCase”, com nomes significativos:
  1. void methodOne;
- Os nomes de classes devem seguir a regra CamelCase:
  1. class MyClass;
- Os nomes de constantes devem ser com letras maiúsculas, separando as palavras por um ‘_’:
  1. const int NUMBER_PEOPLE;


2) Strings:
- It must be used double quotation mark ("") instead of single quotation mark ('') in all possible cases:
  1. str = "My new string with double quotes"


3) Parenthesis:
- It must be used on the following cases:
•	Conditionals:
1.	if (valueTotal == valueMonth && valueMonth == valueDay)
•	Functions:
  2.   void rankingEnade(int value) 


4) Keys:
- It must open the keys on the below line:
  1. Conditionals:
  if (valueTotal == valueMonth and valueMonth == valueDay)
  {
    // Do Something
  }
  2. In Functions:
  type_of_function myFunction(type_of_argument argument)
  {
    // Do Something Else
  }
  3. In Classes:
  class SchoolEnade
  {
    // To Do
  }

5) Spacing:
- It must be put a blank (' ') on the following cases:
  1. Conditionals (after if and between the variables):
if (schoolBase > schoolCompare)
  2. Functions (between the parameters):
cleanFields (allFields, personEnterprise)
  3. When you use the character ‘&’ to indicate parameter passing by reference, it must be put ‘&’ along with the variable name:
void schoolDepartmentRanking (int &referenceVariable)
   4. Comment:
  1. // This method is responsible to calculate ENADE's grades
  2. /* This method is responsible to show ENADE's grades
with University's Name, University's City and University's State*/
   5. Math Operations:
  1. (value * amount) / (quantityPeople + quantityEmployees)
  2. (“The month value is” + valueMonth);
- It shouldn't put a blank character after Parenthesis or double quotation mark:
  strWarning = (“Type Again:”);

6) Quebra de linha:
- Não deve haver uma quebra de linha extra entre a declaração de uma função e o início do código:
  1.  if(quantityProduct == quantityStorage)
      {
        // ToDo
      }

7) Comentários:
- Toda função deve ter um bloco de comentário em inglês explicativo iniciando com ‘/*’ e finalizando com ‘*/’:
  1. /* This function calculates the profit
of the month in the sales department */
- Todo bloco possui um comentário explicativo
  2. // This sum calculates the amount of money
