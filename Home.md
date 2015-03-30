# Welcome to the DeOlhoNoENADE wiki!

## Documento de folha de estilo e design:

Técnicas de Programação
Grupo 4
Documento de estilo e design

1) Names:
- All variables must have their names in english;
- All branches, commits and issues must be written in english;
- The variable names must be written on “mixedCase” rule, with significant names:
  1. float thisIsAVariable;
- The function names must be written on “mixedCase” rule, with significant names:
  1. void methodOne;
- The class names must follow the CamelCase rule:
  1. class MyClass;
- The constant names must be written with capital letters, separating the words with ‘_’:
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

6) Line break

    There should not be an extra line break between a function declaration and the begining of the code:
    if(quantityProduct == quantityStorage) { // ToDo }

    There should be an extra line break between programming blocks: for(estado = 0; estado < numeroEstadosPais; estado = estado + 1)
    {
    // ToDo
    }

    for(escola = 0; escola < numeroEscolaEstado; escola = escola + 1)
    {
    // ToDo
    }
    There should be a line break between the parameters of the builders:
    public Client(String name,
    String cpf,
    String telephone,
    String age,
    Address address)
    {
    // Constructor
    }

7) Comments:

    All function must have an explanatory comment block in english starting with ‘/’ and ending with ‘/’:
        /* This function calculates the profit of the month in the sales department */

    All block has an explanatory comment
        // This sum calculates the amount of money

