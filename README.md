Entrega do Projeto Animal
Visao Geral
Estudo prático de Programação Orientada a Objetos em Java para modelagem da hierarquia de animais.

Implementações
FurColor (Enum)
Gerencia as cores da pelagem com código numérico e nome.

fromCode(int code): busca a cor pelo código ou lança exceção.

Cat (Classe)
Subclasse que estende Animal.

Atributos: lives (inicia em 7), furColor, isIndoor, favoriteFood, purringFrequency e isNeutered.

Regra de Negócio: Construtor define Habitat como DOMESTIC (isIndoor = true) ou URBAN (isIndoor = false), e ajusta isWild de forma inversa.

Conceitos Aplicados
Herança e Encapsulamento: uso de Cat extends Animal e controle de acesso via atributos privados.

Sobrescrita (@Override): customização de makeSound(), sleep() e displayInfo().

Sobrecarga: variações do método move() com diferentes assinaturas.

Métodos Específicos: purr() e loseLife() (com controle para não negativar).

Estrutura e Execução
Estrutura
app/ (Main), enums/ (FurColor, Habitat, TrainingLevel), model/ (Animal, Cat, Dog), util/ (Validations).

Execução
Bash
javac app/Main.java model/*.java enums/*.java util/*.java
java app.Main