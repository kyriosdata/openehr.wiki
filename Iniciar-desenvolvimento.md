Com o objetivo de serializar todas as classes do modelo de Referência do OpenEHR (v1.02), foi criado uma implementação alternativa para possibilitar essa serialização.

Para criar uma instância da implementação alternativa podemos utilizar a classe ``` MrFactory ```.

```java
Mr mr = new MrFactory().getMr();
```
## Adicionar uma classe
Adicionar uma instância da classe DV_STATE do modelo de referência.
```java
int index = mr.adicionaDvState(19875, false);
...
...
... mr.adicionaDvIdentifier("issuer", "assigner", "id", "type");
... mr.adicionaDvUri("http://www.openehr.org/releases");
... mr.adicionaDvEhrUri("http://inf.ufg.br/");
... mr.adicionaCodePhrase("centc251::nnnnnnn");
```
Observe que em todas as funções ```adicionar``` da classe ```Mr``` retornam um index, que é o identificador do objeto em relação a sua posição armazenada no vetor de bytes.

### Adicionando os atributos de uma classe.
Uma classe pode ser composta por tipos primitivos ou variáveis. Pensando nisso, essa abordagem, define que os tipos variáveis referenciáveis devem ser adicionados antes de inserir a classe que contém os respectivos atributos.
Como podemos ver no exemplo abaixo.
```java
int idDvCodedText = mr.adicionaDvCodedText(
                mr.adicionaDvUri("http://google.com.br"),
                mr.adicionaCodePhrase("centc251::nnnnnnn"),
                mr.adicionaCodePhrase("centc252::nnnnnnn"),
                mr.adicionaCodePhrase("centc253::nnnnnnn"),
                18, "a", "b"
        );

int index = mr.adicionaTermMapping(mr.adicionaCodePhrase("centc251::nnnnnnn"), '>', idDvCodedText);
```

O modelo trata como referência todos os atributos que não são de tipos primitivos. Como String, Objeto e List(Vetor).

Como podemos ver no exemplo anterior a classe ```TERM_MAPPING``` é composta de atribtuos do tipo ```CODE_PHRASE```, ```char``` e um ```DV_CODED_TEXT```.
```java
int index = mr.adicionaTermMapping(mr.adicionaCodePhrase("centc251::nnnnnnn"), '>', idDvCodedText);
```
Portanto devemos primeiro adicionar o ```CODE_PHRASE``` e o ```DV_CODED_TEXT``` antes de adicionar o ```TERM_MAPPING```.

### Vetor / Array
Uma lista de objetos pode ser adicionada da seguinte forma:
```java
int[] items = new int[4];

// iniciar um vetor com a quantidade de itens armazenados
mr.startVector(itemsIds.length);

// adicionar cada item do vetor
items[0] = mr.adicionaTermMapping(mr.adicionaCodePhrase("centc252::nnnnnny"), '>', createDvCodedText(mr));
items[1] = mr.adicionaTermMapping(mr.adicionaCodePhrase("rentc253::nnnngnn"), '<', createDvCodedText(mr));
items[2] = mr.adicionaTermMapping(mr.adicionaCodePhrase("dentc254::nnpnnnn"), '=', createDvCodedText(mr));
items[3] = mr.adicionaTermMapping(mr.adicionaCodePhrase("xentc255::innnnnn"), '>', createDvCodedText(mr));

int index = mr.endVector(items);
```

Indicar a quantidade de itens que devem ser armazenados no vetor.
```java 
mr.startVector(numero_de_itens)
```

Adicionar os itens do vetor.
```java
items[0] = mr.adicionaTermMapping(mr.adicionaCodePhrase("centc252::nnnnnny"), '>', createDvCodedText(mr));
items[1] = ...
...
```

Finalizar o vetor informando a lista com as referências dos items inseridos no vetor.
``` java
int index = mr.endVector(items);
```